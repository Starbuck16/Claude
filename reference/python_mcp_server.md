# Python MCP Server Implementation Guide

Complete guide for building MCP servers using Python and FastMCP (or the official Python SDK).

---

## Table of Contents

1. [Setup and Dependencies](#setup-and-dependencies)
2. [Project Structure](#project-structure)
3. [Server Initialization](#server-initialization)
4. [Defining Tools](#defining-tools)
5. [Input Validation with Pydantic](#input-validation-with-pydantic)
6. [Error Handling](#error-handling)
7. [Complete Examples](#complete-examples)
8. [Testing](#testing)
9. [Quality Checklist](#quality-checklist)

---

## Setup and Dependencies

### Installation

**Using FastMCP** (Recommended for simplicity):
```bash
pip install fastmcp
```

**Using Official Python SDK**:
```bash
pip install mcp
```

### Additional Dependencies

```bash
pip install httpx  # For API calls
pip install pydantic  # For data validation
pip install python-dotenv  # For environment variables
```

### Requirements File

Create `requirements.txt`:
```txt
fastmcp>=0.1.0
httpx>=0.27.0
pydantic>=2.0.0
python-dotenv>=1.0.0
```

---

## Project Structure

### Basic Structure

```
mcp-server-myservice/
├── src/
│   └── mcp_server_myservice/
│       ├── __init__.py
│       ├── server.py          # Main server code
│       ├── client.py          # API client
│       ├── models.py          # Pydantic models
│       └── utils.py           # Helper functions
├── tests/
│   ├── __init__.py
│   └── test_server.py
├── .env.example
├── requirements.txt
├── setup.py
└── README.md
```

### Setup.py

```python
from setuptools import setup, find_packages

setup(
    name="mcp-server-myservice",
    version="0.1.0",
    packages=find_packages(where="src"),
    package_dir={"": "src"},
    install_requires=[
        "fastmcp>=0.1.0",
        "httpx>=0.27.0",
        "pydantic>=2.0.0",
        "python-dotenv>=1.0.0",
    ],
    entry_points={
        "console_scripts": [
            "mcp-server-myservice=mcp_server_myservice.server:main",
        ],
    },
)
```

---

## Server Initialization

### FastMCP Server

```python
from fastmcp import FastMCP
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Initialize server
mcp = FastMCP("myservice")

# Configuration
API_KEY = os.getenv("MYSERVICE_API_KEY")
if not API_KEY:
    raise ValueError("MYSERVICE_API_KEY environment variable is required")

# Main entry point
def main():
    mcp.run()

if __name__ == "__main__":
    main()
```

### Official Python SDK Server

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Initialize server
server = Server("myservice")

# Configuration
API_KEY = os.getenv("MYSERVICE_API_KEY")
if not API_KEY:
    raise ValueError("MYSERVICE_API_KEY environment variable is required")

# Main entry point
async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(
            read_stream,
            write_stream,
            server.create_initialization_options()
        )

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

---

## Defining Tools

### Basic Tool (FastMCP)

```python
from fastmcp import FastMCP

mcp = FastMCP("myservice")

@mcp.tool()
def get_item(item_id: str) -> str:
    """
    Retrieve an item by ID.

    Args:
        item_id: The unique identifier of the item

    Returns:
        Item details in JSON format
    """
    # Implementation
    item = fetch_item(item_id)
    return f"# Item {item_id}\n\n{item.to_markdown()}"
```

### Tool with Multiple Parameters

```python
@mcp.tool()
def search_items(
    query: str,
    category: str | None = None,
    page: int = 1,
    per_page: int = 30
) -> str:
    """
    Search for items matching query.

    Args:
        query: Search query string
        category: Optional category filter
        page: Page number (1-based, default: 1)
        per_page: Results per page (1-100, default: 30)

    Returns:
        List of matching items with pagination info
    """
    # Validate per_page
    if not 1 <= per_page <= 100:
        raise ValueError(f"per_page must be between 1 and 100, got {per_page}")

    # Implementation
    results = search_api(query, category, page, per_page)

    return format_search_results(results, page, per_page)
```

### Async Tool

```python
import httpx

@mcp.tool()
async def create_item(title: str, description: str) -> str:
    """
    Create a new item.

    Args:
        title: Item title (max 200 characters)
        description: Item description

    Returns:
        Created item details
    """
    # Validate title length
    if len(title) > 200:
        raise ValueError(
            f"Title exceeds maximum length. "
            f"Title is {len(title)} characters, but maximum is 200. "
            f"Please shorten the title."
        )

    # Make API call
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.myservice.com/items",
            json={"title": title, "description": description},
            headers={"Authorization": f"Bearer {API_KEY}"}
        )
        response.raise_for_status()
        item = response.json()

    return f"# Created Item #{item['id']}\n\n**Title:** {item['title']}\n\n{item['description']}"
```

---

## Input Validation with Pydantic

### Define Models

```python
from pydantic import BaseModel, Field, field_validator
from typing import Optional

class SearchParams(BaseModel):
    """Parameters for searching items."""
    query: str = Field(..., description="Search query string", min_length=1)
    category: Optional[str] = Field(None, description="Optional category filter")
    page: int = Field(1, description="Page number (1-based)", ge=1)
    per_page: int = Field(30, description="Results per page (1-100)", ge=1, le=100)

    @field_validator('query')
    @classmethod
    def query_not_empty(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("Query cannot be empty or whitespace only")
        return v.strip()

class CreateItemParams(BaseModel):
    """Parameters for creating an item."""
    title: str = Field(..., description="Item title (max 200 characters)", max_length=200)
    description: str = Field(..., description="Item description")
    tags: list[str] = Field(
        default_factory=list,
        description="Optional tags. Example: ['important', 'urgent']"
    )

    @field_validator('tags')
    @classmethod
    def validate_tags(cls, v: list[str]) -> list[str]:
        # Validate tag format
        for tag in v:
            if ' ' in tag:
                raise ValueError(
                    f"Invalid tag '{tag}'. Tags cannot contain spaces. "
                    f"Use hyphens instead (e.g., 'high-priority')."
                )
        return v
```

### Use Models in Tools

```python
@mcp.tool()
async def search_items(params: SearchParams) -> str:
    """
    Search for items matching query.

    Args:
        params: Search parameters including query, filters, and pagination

    Returns:
        List of matching items with pagination info
    """
    results = await search_api(
        params.query,
        params.category,
        params.page,
        params.per_page
    )

    return format_search_results(results, params.page, params.per_page)

@mcp.tool()
async def create_item(params: CreateItemParams) -> str:
    """
    Create a new item.

    Args:
        params: Item creation parameters including title, description, and tags

    Returns:
        Created item details
    """
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.myservice.com/items",
            json=params.model_dump(),
            headers={"Authorization": f"Bearer {API_KEY}"}
        )
        response.raise_for_status()
        item = response.json()

    return format_item(item)
```

---

## Error Handling

### Actionable Error Messages

```python
@mcp.tool()
async def get_item(item_id: str) -> str:
    """Retrieve an item by ID."""
    try:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"https://api.myservice.com/items/{item_id}",
                headers={"Authorization": f"Bearer {API_KEY}"}
            )

            if response.status_code == 404:
                raise ValueError(
                    f"Item '{item_id}' not found. "
                    f"Verify the item ID is correct and the item exists."
                )

            if response.status_code == 401:
                raise ValueError(
                    f"Authentication failed: Invalid API key. "
                    f"Verify MYSERVICE_API_KEY environment variable contains a valid API key."
                )

            if response.status_code == 429:
                reset_time = response.headers.get('X-RateLimit-Reset', 'unknown')
                raise ValueError(
                    f"Rate limit exceeded. "
                    f"Limit resets at {reset_time}. "
                    f"Consider using pagination to reduce request count."
                )

            response.raise_for_status()
            item = response.json()

    except httpx.HTTPError as e:
        raise ValueError(
            f"API request failed: {str(e)}. "
            f"This may be a temporary issue. Please try again."
        )

    return format_item(item)
```

### Validation Error Handling

```python
@mcp.tool()
async def create_item(title: str, description: str, tags: list[str] | None = None) -> str:
    """Create a new item."""
    tags = tags or []

    # Validate title length
    if len(title) > 200:
        raise ValueError(
            f"Title exceeds maximum length. "
            f"The title is {len(title)} characters, but maximum is 200. "
            f"Please shorten the title to 200 characters or less."
        )

    # Validate tags
    for tag in tags:
        if ' ' in tag:
            raise ValueError(
                f"Invalid tag name '{tag}'. Tag names cannot contain spaces. "
                f"Use '{tag.replace(' ', '-')}' instead."
            )

    # Create item
    # ...
```

---

## Complete Examples

### Example 1: GitHub Issues MCP Server

```python
from fastmcp import FastMCP
from pydantic import BaseModel, Field
import httpx
import os
from dotenv import load_dotenv

load_dotenv()

mcp = FastMCP("github-issues")

GITHUB_TOKEN = os.getenv("GITHUB_TOKEN")
if not GITHUB_TOKEN:
    raise ValueError("GITHUB_TOKEN environment variable is required")

GITHUB_API = "https://api.github.com"

# Models
class CreateIssueParams(BaseModel):
    owner: str = Field(..., description="Repository owner (username or organization)")
    repo: str = Field(..., description="Repository name")
    title: str = Field(..., description="Issue title", max_length=256)
    body: str = Field("", description="Issue body (supports Markdown)")
    labels: list[str] = Field(default_factory=list, description="Label names to add")

class ListIssuesParams(BaseModel):
    owner: str = Field(..., description="Repository owner")
    repo: str = Field(..., description="Repository name")
    state: str = Field("open", description="Issue state: 'open', 'closed', or 'all'")
    page: int = Field(1, description="Page number (1-based)", ge=1)
    per_page: int = Field(30, description="Results per page (1-100)", ge=1, le=100)

# Tools
@mcp.tool()
async def github_create_issue(params: CreateIssueParams) -> str:
    """
    Create a new issue in a GitHub repository.

    Args:
        params: Issue creation parameters

    Returns:
        Created issue details including number, URL, and content
    """
    if len(params.title) > 256:
        raise ValueError(
            f"Title exceeds maximum length. "
            f"Title is {len(params.title)} characters, maximum is 256. "
            f"Please shorten the title."
        )

    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{GITHUB_API}/repos/{params.owner}/{params.repo}/issues",
            json={
                "title": params.title,
                "body": params.body,
                "labels": params.labels
            },
            headers={
                "Authorization": f"Bearer {GITHUB_TOKEN}",
                "Accept": "application/vnd.github+json"
            }
        )

        if response.status_code == 404:
            raise ValueError(
                f"Repository '{params.owner}/{params.repo}' not found. "
                f"Verify the owner and repo names are correct."
            )

        if response.status_code == 401:
            raise ValueError(
                "Authentication failed. Verify GITHUB_TOKEN is valid and has 'repo' scope."
            )

        response.raise_for_status()
        issue = response.json()

    return f"""# Created Issue #{issue['number']}

**Title:** {issue['title']}
**State:** {issue['state']}
**URL:** {issue['html_url']}

## Body
{issue['body'] or '*No description provided*'}

## Labels
{', '.join(label['name'] for label in issue['labels']) or '*No labels*'}
"""

@mcp.tool()
async def github_list_issues(params: ListIssuesParams) -> str:
    """
    List issues in a GitHub repository.

    Args:
        params: List parameters including filters and pagination

    Returns:
        List of issues with pagination info
    """
    async with httpx.AsyncClient() as client:
        response = await client.get(
            f"{GITHUB_API}/repos/{params.owner}/{params.repo}/issues",
            params={
                "state": params.state,
                "page": params.page,
                "per_page": params.per_page
            },
            headers={
                "Authorization": f"Bearer {GITHUB_TOKEN}",
                "Accept": "application/vnd.github+json"
            }
        )

        if response.status_code == 404:
            raise ValueError(
                f"Repository '{params.owner}/{params.repo}' not found. "
                f"Verify the owner and repo names are correct."
            )

        response.raise_for_status()
        issues = response.json()

    # Format response
    result = f"# Issues for {params.owner}/{params.repo}\n\n"
    result += f"**State:** {params.state}\n"
    result += f"**Page:** {params.page}\n"
    result += f"**Results:** {len(issues)}\n\n"

    if not issues:
        result += "*No issues found*\n"
    else:
        for issue in issues:
            labels = ', '.join(label['name'] for label in issue['labels'])
            result += f"## #{issue['number']}: {issue['title']}\n"
            result += f"**State:** {issue['state']} | **Labels:** {labels or 'none'}\n"
            result += f"**URL:** {issue['html_url']}\n\n"

    if len(issues) == params.per_page:
        result += f"---\nMore results may be available. Use page={params.page + 1} to see next page.\n"

    return result

def main():
    mcp.run()

if __name__ == "__main__":
    main()
```

### Example 2: Weather API MCP Server

```python
from fastmcp import FastMCP
from pydantic import BaseModel, Field
import httpx
import os
from dotenv import load_dotenv

load_dotenv()

mcp = FastMCP("weather")

API_KEY = os.getenv("WEATHER_API_KEY")
if not API_KEY:
    raise ValueError("WEATHER_API_KEY environment variable is required")

class WeatherParams(BaseModel):
    city: str = Field(..., description="City name (e.g., 'London', 'New York')")
    units: str = Field("metric", description="Units: 'metric' (Celsius) or 'imperial' (Fahrenheit)")

class ForecastParams(BaseModel):
    city: str = Field(..., description="City name")
    days: int = Field(5, description="Number of days (1-7)", ge=1, le=7)
    units: str = Field("metric", description="Units: 'metric' or 'imperial'")

@mcp.tool()
async def weather_get_current(params: WeatherParams) -> str:
    """
    Get current weather for a city.

    Args:
        params: Weather query parameters

    Returns:
        Current weather conditions including temperature, humidity, and description
    """
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.openweathermap.org/data/2.5/weather",
            params={
                "q": params.city,
                "units": params.units,
                "appid": API_KEY
            }
        )

        if response.status_code == 404:
            raise ValueError(
                f"City '{params.city}' not found. "
                f"Verify the city name is spelled correctly."
            )

        if response.status_code == 401:
            raise ValueError(
                "Authentication failed. Verify WEATHER_API_KEY is valid."
            )

        response.raise_for_status()
        data = response.json()

    temp_unit = "°C" if params.units == "metric" else "°F"

    return f"""# Current Weather: {data['name']}, {data['sys']['country']}

**Temperature:** {data['main']['temp']}{temp_unit}
**Feels Like:** {data['main']['feels_like']}{temp_unit}
**Conditions:** {data['weather'][0]['description'].capitalize()}
**Humidity:** {data['main']['humidity']}%
**Wind Speed:** {data['wind']['speed']} {'m/s' if params.units == 'metric' else 'mph'}
"""

@mcp.tool()
async def weather_get_forecast(params: ForecastParams) -> str:
    """
    Get weather forecast for a city.

    Args:
        params: Forecast query parameters

    Returns:
        Weather forecast for specified number of days
    """
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.openweathermap.org/data/2.5/forecast",
            params={
                "q": params.city,
                "units": params.units,
                "appid": API_KEY,
                "cnt": params.days * 8  # API returns 3-hour intervals
            }
        )

        if response.status_code == 404:
            raise ValueError(
                f"City '{params.city}' not found. "
                f"Verify the city name is spelled correctly."
            )

        response.raise_for_status()
        data = response.json()

    temp_unit = "°C" if params.units == "metric" else "°F"

    result = f"# {params.days}-Day Forecast: {data['city']['name']}, {data['city']['country']}\n\n"

    current_date = None
    for item in data['list'][:params.days * 8]:
        date = item['dt_txt'].split()[0]
        time = item['dt_txt'].split()[1]

        if date != current_date:
            current_date = date
            result += f"\n## {date}\n"

        temp = item['main']['temp']
        desc = item['weather'][0]['description']
        result += f"- **{time}**: {temp}{temp_unit}, {desc}\n"

    return result

def main():
    mcp.run()

if __name__ == "__main__":
    main()
```

---

## Testing

### Manual Testing with MCP Inspector

```bash
# Install MCP Inspector
npm install -g @modelcontextprotocol/inspector

# Run your server
python -m mcp_server_myservice.server

# In another terminal, run inspector
npx @modelcontextprotocol/inspector
```

### Unit Testing

```python
import pytest
from mcp_server_myservice.server import mcp, CreateItemParams

@pytest.mark.asyncio
async def test_create_item():
    """Test item creation with valid parameters."""
    params = CreateItemParams(
        title="Test Item",
        description="Test description",
        tags=["test", "example"]
    )

    result = await create_item(params)

    assert "Test Item" in result
    assert "test" in result

@pytest.mark.asyncio
async def test_create_item_invalid_title():
    """Test item creation with invalid title."""
    params = CreateItemParams(
        title="x" * 300,  # Exceeds max length
        description="Test"
    )

    with pytest.raises(ValueError) as exc_info:
        await create_item(params)

    assert "exceeds maximum length" in str(exc_info.value)

@pytest.mark.asyncio
async def test_create_item_invalid_tag():
    """Test item creation with invalid tag."""
    params = CreateItemParams(
        title="Test",
        description="Test",
        tags=["invalid tag"]  # Contains space
    )

    with pytest.raises(ValueError) as exc_info:
        await create_item(params)

    assert "cannot contain spaces" in str(exc_info.value)
```

### Integration Testing

```python
import pytest
import httpx
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_api_integration():
    """Test actual API integration."""
    with patch('httpx.AsyncClient') as mock_client:
        mock_response = AsyncMock()
        mock_response.status_code = 200
        mock_response.json.return_value = {
            "id": "123",
            "title": "Test Item",
            "description": "Test description"
        }

        mock_client.return_value.__aenter__.return_value.post.return_value = mock_response

        params = CreateItemParams(title="Test", description="Test")
        result = await create_item(params)

        assert "Test Item" in result
```

---

## Quality Checklist

### Code Quality

- [ ] No duplicated code (DRY principle)
- [ ] All functions have type hints
- [ ] All tools have clear docstrings
- [ ] Pydantic models for complex parameters
- [ ] Consistent error handling
- [ ] Async/await for I/O operations
- [ ] No hardcoded credentials

### Tool Quality

- [ ] Clear, descriptive tool names with service prefix
- [ ] Concise tool descriptions
- [ ] Complete parameter descriptions with examples
- [ ] Validation for all inputs
- [ ] Actionable error messages
- [ ] Pagination for list/search operations
- [ ] Appropriate response formatting (JSON/Markdown)

### Testing

- [ ] All tools tested with MCP Inspector
- [ ] Unit tests for core functionality
- [ ] Integration tests for API calls
- [ ] Error handling tested
- [ ] Edge cases covered

### Documentation

- [ ] README with installation instructions
- [ ] Configuration examples
- [ ] List of available tools
- [ ] Usage examples
- [ ] Authentication setup guide
- [ ] `.env.example` file

### Deployment

- [ ] Environment variable configuration
- [ ] Proper logging
- [ ] Error handling for missing config
- [ ] Entry point in setup.py
- [ ] Requirements.txt with pinned versions

---

## Additional Resources

### FastMCP Documentation

Load from: `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`

### MCP Protocol Specification

Start with sitemap: `https://modelcontextprotocol.io/sitemap.xml`

### Best Practices

See: [MCP Best Practices](./mcp_best_practices.md)

### Evaluation Guide

See: [Evaluation Guide](./evaluation.md)

---

## Common Patterns

### Rate Limit Handling

```python
async def make_api_request(url: str, **kwargs) -> httpx.Response:
    """Make API request with rate limit handling."""
    async with httpx.AsyncClient() as client:
        response = await client.get(url, **kwargs)

        if response.status_code == 429:
            reset_time = response.headers.get('X-RateLimit-Reset')
            remaining = response.headers.get('X-RateLimit-Remaining', '0')

            raise ValueError(
                f"Rate limit exceeded ({remaining} requests remaining). "
                f"Limit resets at {reset_time}. "
                f"Consider using pagination to reduce request count."
            )

        return response
```

### Pagination Helper

```python
def format_pagination_info(
    items: list,
    page: int,
    per_page: int,
    total_count: int | None = None
) -> str:
    """Format pagination information."""
    info = f"\n---\n**Page:** {page}\n"
    info += f"**Results:** {len(items)}\n"

    if total_count:
        total_pages = (total_count + per_page - 1) // per_page
        info += f"**Total:** {total_count} ({total_pages} pages)\n"

    if len(items) == per_page:
        info += f"\nMore results may be available. Use page={page + 1} to see next page.\n"

    return info
```

### Response Formatting

```python
def format_item_list(items: list[dict], title: str = "Items") -> str:
    """Format list of items as Markdown."""
    if not items:
        return f"# {title}\n\n*No items found*"

    result = f"# {title}\n\n"
    result += f"Found {len(items)} items:\n\n"

    for item in items:
        result += f"## {item['title']}\n"
        result += f"**ID:** {item['id']}\n"
        result += f"**Status:** {item['status']}\n"
        result += f"\n{item.get('description', '')}\n\n"

    return result
```

---

## Troubleshooting

### Common Issues

**Import errors**:
```bash
pip install --upgrade fastmcp
```

**Environment variables not loading**:
```python
from dotenv import load_dotenv
load_dotenv()  # Add this before accessing os.getenv()
```

**Async errors**:
- Use `async def` for tools that make I/O calls
- Use `await` for async functions
- Use `async with` for async context managers

**Type errors**:
- Add type hints to all function parameters
- Use `Optional[T]` or `T | None` for optional parameters
- Use Pydantic models for complex types

### Debug Logging

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

@mcp.tool()
async def my_tool(param: str) -> str:
    logger.debug(f"Tool called with param: {param}")
    # ... implementation ...
    logger.debug(f"Tool returning result")
    return result
```
