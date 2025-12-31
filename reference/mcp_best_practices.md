# MCP Best Practices

Universal guidelines for building high-quality MCP servers that enable LLMs to effectively accomplish real-world tasks.

---

## Server and Tool Naming Conventions

### Server Naming

**Format**: `mcp-server-[service-name]`

**Examples**:
- `mcp-server-github`
- `mcp-server-slack`
- `mcp-server-postgresql`

**Guidelines**:
- Use lowercase with hyphens
- Keep names concise and descriptive
- Avoid redundant prefixes (e.g., use `github` not `github-api`)
- Match the official service name when possible

### Tool Naming

**Format**: `[service]_[action]_[resource]`

**Examples**:
- `github_create_issue`
- `github_list_repos`
- `github_get_pull_request`
- `slack_send_message`
- `slack_list_channels`

**Guidelines**:
- Use consistent prefixes matching your service name
- Start with action verbs: `create`, `list`, `get`, `update`, `delete`, `search`
- Use singular nouns for resources (e.g., `issue` not `issues`)
- Be specific and descriptive
- Avoid abbreviations unless widely known

**Action Verb Standards**:
- `create` - Create a new resource
- `get` - Retrieve a single resource
- `list` - Retrieve multiple resources
- `update` - Modify an existing resource
- `delete` - Remove a resource
- `search` - Find resources matching criteria
- `add` - Add to a collection
- `remove` - Remove from a collection

---

## Tool Descriptions

### Description Structure

**Format**: Start with a clear verb, describe what the tool does, and mention key capabilities.

**Good Examples**:
```
"Create a new issue in a GitHub repository with title, body, labels, and assignees"

"List all repositories for a user or organization with optional filtering by type and sorting"

"Search for issues and pull requests across repositories using GitHub's search syntax"
```

**Bad Examples**:
```
"Issues" (too vague)
"This tool creates issues" (unnecessary filler)
"Create issue" (missing important details)
```

### Parameter Descriptions

**Guidelines**:
- Describe what the parameter is, not just its type
- Include constraints and format requirements
- Provide examples for complex parameters
- Mention optional vs required clearly

**Good Examples**:
```typescript
owner: {
  type: z.string(),
  description: "Repository owner (username or organization name)"
}

labels: {
  type: z.array(z.string()),
  description: "Array of label names to add to the issue. Example: ['bug', 'high-priority']"
}

per_page: {
  type: z.number().optional(),
  description: "Number of results per page (1-100, default: 30)"
}
```

---

## Response Format Guidelines

### JSON vs Markdown

**When to use JSON**:
- Structured data that may be processed programmatically
- Tabular data
- Lists of objects with multiple fields
- Data that may be filtered or transformed

**When to use Markdown**:
- Human-readable content (issue bodies, comments, descriptions)
- Rich formatting (headers, lists, code blocks, links)
- Documentation or long-form text
- Mixed content types

**Best Practice**: Use both when appropriate
- Return JSON in `structuredContent` (TypeScript SDK feature)
- Format human-readable text in Markdown within the text content
- This gives agents flexibility to choose the most appropriate format

### Structured Content (TypeScript SDK)

The TypeScript SDK supports `structuredContent` in tool responses:

```typescript
return {
  content: [
    {
      type: "text",
      text: `# Issue #${issue.number}: ${issue.title}\n\n${issue.body}`
    }
  ],
  structuredContent: {
    issue: {
      number: issue.number,
      title: issue.title,
      state: issue.state,
      labels: issue.labels,
      assignees: issue.assignees
    }
  }
};
```

**Benefits**:
- Clients can choose the most appropriate format
- Easier for agents to extract specific fields
- Better for programmatic processing
- Maintains human readability

### Formatting Best Practices

**Markdown Formatting**:
```markdown
# Primary heading for main content
## Subheadings for sections
- Bullet points for lists
**Bold** for emphasis
`code` for technical terms
[Links](url) for references
```

**JSON Formatting**:
- Use clear, descriptive keys
- Include all relevant fields
- Use ISO 8601 for dates (`2024-01-15T10:30:00Z`)
- Include null for missing optional fields
- Use arrays for collections

**Truncation**:
- Truncate long content with clear indicators
- Show character/line count in truncation notice
- Provide guidance on how to access full content

**Example**:
```
Content truncated (showing 500 of 2,341 characters).
Use github_get_issue_comment with full=true to retrieve complete content.
```

---

## Pagination Best Practices

### Why Pagination Matters

Without pagination:
- Large result sets consume excessive context
- Slow response times
- Poor agent experience
- Wasted tokens on irrelevant data

With pagination:
- Agents can explore data incrementally
- Faster initial responses
- Better token efficiency
- Allows agents to focus on relevant results

### Pagination Parameters

**Standard Parameters**:
```typescript
{
  page: z.number().optional().describe("Page number (1-based, default: 1)"),
  per_page: z.number().optional().describe("Results per page (1-100, default: 30)")
}
```

**Alternative (Offset-based)**:
```typescript
{
  offset: z.number().optional().describe("Number of results to skip (default: 0)"),
  limit: z.number().optional().describe("Maximum results to return (1-100, default: 30)")
}
```

**Alternative (Cursor-based)**:
```typescript
{
  cursor: z.string().optional().describe("Pagination cursor from previous response"),
  limit: z.number().optional().describe("Maximum results to return (1-100, default: 30)")
}
```

### Pagination Response Format

**Include metadata**:
```json
{
  "results": [...],
  "pagination": {
    "page": 1,
    "per_page": 30,
    "total_count": 156,
    "total_pages": 6,
    "has_next": true,
    "has_previous": false
  }
}
```

**In text content**:
```markdown
## Results (Page 1 of 6)

Showing 30 of 156 total results

[... results ...]

---
Use page=2 to see the next 30 results
```

### Implementation Guidelines

1. **Always provide pagination** for list/search operations
2. **Set reasonable defaults** (typically 30 items per page)
3. **Enforce maximum limits** (typically 100 items per page)
4. **Include clear metadata** about pagination state
5. **Guide agents** on how to fetch more results

---

## Transport Selection

### Streamable HTTP vs stdio

**Streamable HTTP** (Recommended for remote servers):
- **Use when**: Server runs remotely or needs to be accessed over network
- **Benefits**: Stateless, scalable, simple to deploy
- **Format**: Stateless JSON requests/responses
- **Authentication**: Bearer tokens, API keys
- **Deployment**: Easy to containerize and scale horizontally

**stdio** (Recommended for local servers):
- **Use when**: Server runs locally alongside client
- **Benefits**: Lower latency, no network configuration
- **Format**: JSON-RPC over stdin/stdout
- **Security**: Process isolation
- **Deployment**: Single executable or script

### Streamable HTTP Best Practices

**Use stateless JSON**:
- Each request is independent
- No session state on server
- Easier to scale and maintain
- Simpler error recovery

**Avoid streaming responses**:
- Use complete JSON responses
- More predictable behavior
- Easier to debug and monitor
- Better compatibility

**Example Request**:
```json
POST /tools/call
{
  "name": "github_list_repos",
  "arguments": {
    "username": "octocat",
    "page": 1
  }
}
```

**Example Response**:
```json
{
  "content": [
    {
      "type": "text",
      "text": "# Repositories for octocat\n\n..."
    }
  ]
}
```

### Security Considerations

**Authentication**:
- Use environment variables for credentials
- Never hardcode API keys or tokens
- Support multiple auth methods when possible
- Provide clear error messages for auth failures

**Rate Limiting**:
- Respect API rate limits
- Include rate limit info in responses
- Implement exponential backoff
- Guide agents when rate limited

**Input Validation**:
- Validate all parameters
- Sanitize user input
- Use schema validation (Zod, Pydantic)
- Return specific validation errors

---

## Error Handling Standards

### Actionable Error Messages

Error messages should guide agents toward solutions.

**Bad Error Messages**:
```
"Error: Request failed"
"Invalid input"
"Not found"
```

**Good Error Messages**:
```
"Repository not found: 'octocat/hello-world'. Verify the owner and repo names are correct."

"Rate limit exceeded (5000/5000 requests used). Limit resets at 2024-01-15T12:00:00Z (in 45 minutes)."

"Invalid label name 'bug fix'. Label names cannot contain spaces. Use 'bug-fix' or 'bugfix' instead."
```

### Error Message Structure

**Include**:
1. **What went wrong**: Clear description of the error
2. **Why it happened**: Root cause when known
3. **How to fix it**: Specific next steps
4. **Context**: Relevant details (limits, formats, examples)

**Example**:
```
Unable to create issue: Title exceeds maximum length.

The title "An extremely long title that goes on and on..." is 156 characters,
but GitHub issue titles have a maximum length of 256 characters.

Please shorten the title to 256 characters or less.
```

### Error Types

**Validation Errors**:
```
"Invalid value for 'per_page': 150. Must be between 1 and 100."
```

**Authentication Errors**:
```
"Authentication failed: Invalid GitHub token. Verify GITHUB_TOKEN environment
variable contains a valid personal access token with 'repo' scope."
```

**Not Found Errors**:
```
"Repository 'octocat/nonexistent' not found. This may be because:
- The repository doesn't exist
- The repository is private and token lacks access
- The owner or repo name is misspelled"
```

**Rate Limit Errors**:
```
"GitHub API rate limit exceeded (5000/5000 requests).
Limit resets at 2024-01-15T12:00:00Z (in 45 minutes).
Consider using pagination to reduce request count."
```

**Server Errors**:
```
"GitHub API returned 500 Internal Server Error. This is a temporary issue
with GitHub's servers. Please try again in a few moments."
```

### Error Response Format

**TypeScript Example**:
```typescript
throw new Error(
  `Repository '${owner}/${repo}' not found. Verify the owner and repo names are correct.`
);
```

**Python Example**:
```python
raise ValueError(
    f"Invalid value for 'per_page': {per_page}. Must be between 1 and 100."
)
```

---

## Tool Annotations

Use tool annotations to help agents understand tool behavior.

### Available Annotations

**readOnlyHint**:
- `true`: Tool only reads data, makes no changes
- `false`: Tool may modify data

**destructiveHint**:
- `true`: Tool makes destructive changes (delete, close, etc.)
- `false`: Tool makes non-destructive changes or no changes

**idempotentHint**:
- `true`: Multiple identical calls produce same result
- `false`: Each call may produce different results

**openWorldHint**:
- `true`: Tool interacts with external world (APIs, files, etc.)
- `false`: Tool operates only on provided data

### Annotation Examples

**Read-only tool**:
```typescript
{
  readOnlyHint: true,
  destructiveHint: false,
  idempotentHint: true,
  openWorldHint: true
}
// Examples: get_issue, list_repos, search_code
```

**Create tool**:
```typescript
{
  readOnlyHint: false,
  destructiveHint: false,
  idempotentHint: false,
  openWorldHint: true
}
// Examples: create_issue, create_repo, add_label
```

**Update tool**:
```typescript
{
  readOnlyHint: false,
  destructiveHint: false,
  idempotentHint: false,
  openWorldHint: true
}
// Examples: update_issue, edit_comment, rename_repo
```

**Delete tool**:
```typescript
{
  readOnlyHint: false,
  destructiveHint: true,
  idempotentHint: false,
  openWorldHint: true
}
// Examples: delete_repo, delete_comment, remove_label
```

---

## Testing and Quality Assurance

### Manual Testing Checklist

**Functionality**:
- [ ] All tools execute without errors
- [ ] Parameters are validated correctly
- [ ] Responses match expected format
- [ ] Error messages are clear and actionable
- [ ] Pagination works correctly

**Code Quality**:
- [ ] No duplicated code
- [ ] Consistent error handling
- [ ] Full type coverage
- [ ] Clear tool descriptions
- [ ] Proper parameter descriptions

**Integration**:
- [ ] MCP Inspector connects successfully
- [ ] Tools appear in inspector with correct metadata
- [ ] Can execute tools through inspector
- [ ] Responses display correctly

### MCP Inspector Testing

**Install and run**:
```bash
npx @modelcontextprotocol/inspector
```

**Test each tool**:
1. Verify tool appears in list
2. Check description clarity
3. Review parameter descriptions
4. Execute with valid inputs
5. Test error handling with invalid inputs
6. Verify response format

### Automated Testing

**Unit Tests**:
- Test individual functions
- Mock external API calls
- Verify error handling
- Test edge cases

**Integration Tests**:
- Test tool registration
- Verify MCP protocol compliance
- Test actual API integration (with test credentials)
- Verify response formats

---

## Documentation Standards

### README Requirements

Every MCP server should include:

**Installation**:
```bash
npm install mcp-server-github
# or
pip install mcp-server-github
```

**Configuration**:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "your-token-here"
      }
    }
  }
}
```

**Available Tools**:
List all tools with brief descriptions

**Examples**:
Show common usage patterns

**Authentication**:
Explain how to obtain and configure credentials

**Rate Limits**:
Document any rate limiting considerations

### Inline Documentation

**Tool descriptions**: Clear, concise, action-oriented

**Parameter descriptions**: Explain purpose, constraints, examples

**Code comments**: Explain complex logic, not obvious operations

---

## Performance Optimization

### Response Size

**Keep responses focused**:
- Return only relevant fields
- Truncate long content with clear indicators
- Use pagination for large result sets
- Provide options for full vs summary data

### Request Efficiency

**Batch operations when possible**:
- Single call to get multiple resources
- Bulk create/update operations
- Combined filters to reduce calls

**Cache when appropriate**:
- Static or slow-changing data
- User/organization metadata
- Configuration data

**Be mindful of rate limits**:
- Document rate limit info
- Include limits in error messages
- Suggest ways to reduce calls

---

## Deployment Best Practices

### Environment Configuration

**Use environment variables**:
```bash
GITHUB_TOKEN=ghp_xxxx
GITHUB_API_URL=https://api.github.com (optional)
LOG_LEVEL=info
```

**Configuration validation**:
- Check required variables on startup
- Provide clear error messages for missing config
- Support default values where sensible

### Logging

**Log important events**:
- Server startup/shutdown
- Tool calls (without sensitive data)
- Errors and warnings
- Rate limit warnings

**Log levels**:
- ERROR: Failures requiring attention
- WARN: Issues that don't prevent operation
- INFO: Normal operations
- DEBUG: Detailed troubleshooting info

**Security**:
- Never log sensitive data (tokens, passwords)
- Sanitize user input in logs
- Use structured logging for easier parsing

### Monitoring

**Track metrics**:
- Request count by tool
- Error rates
- Response times
- Rate limit usage

**Health checks**:
- Endpoint for service health
- Verify API connectivity
- Check authentication status

---

## Summary Checklist

### Essential Best Practices

- [ ] Clear, consistent tool naming with prefixes
- [ ] Descriptive tool and parameter descriptions
- [ ] Proper response formatting (JSON and/or Markdown)
- [ ] Pagination for all list/search operations
- [ ] Actionable error messages with guidance
- [ ] Proper tool annotations (readOnly, destructive, etc.)
- [ ] Environment-based configuration
- [ ] MCP Inspector testing
- [ ] Comprehensive README documentation
- [ ] Security best practices (no hardcoded credentials)

### Quality Indicators

**Excellent MCP Server**:
- Tools are discoverable and well-named
- Descriptions are clear and complete
- Errors guide agents toward solutions
- Responses are appropriately sized and formatted
- Pagination works smoothly
- Testing is thorough
- Documentation is comprehensive
- Security is properly handled

**Needs Improvement**:
- Vague or inconsistent tool names
- Missing or unclear descriptions
- Generic error messages
- No pagination on large result sets
- Untested functionality
- Incomplete documentation
- Hardcoded credentials
