# TypeScript MCP Server Implementation Guide

Complete guide for building MCP servers using TypeScript and the official MCP SDK.

---

## Table of Contents

1. [Setup and Dependencies](#setup-and-dependencies)
2. [Project Structure](#project-structure)
3. [Server Initialization](#server-initialization)
4. [Defining Tools](#defining-tools)
5. [Input Validation with Zod](#input-validation-with-zod)
6. [Structured Content](#structured-content)
7. [Error Handling](#error-handling)
8. [Complete Examples](#complete-examples)
9. [Testing](#testing)
10. [Quality Checklist](#quality-checklist)

---

## Setup and Dependencies

### Installation

```bash
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install --save-dev typescript @types/node tsx
```

### Additional Dependencies

```bash
npm install dotenv  # For environment variables
npm install axios   # For API calls (or use fetch)
```

### Package.json

```json
{
  "name": "mcp-server-myservice",
  "version": "0.1.0",
  "description": "MCP server for MyService API",
  "type": "module",
  "bin": {
    "mcp-server-myservice": "./build/index.js"
  },
  "scripts": {
    "build": "tsc",
    "watch": "tsc --watch",
    "prepare": "npm run build",
    "inspector": "npx @modelcontextprotocol/inspector"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.22.0",
    "dotenv": "^16.0.0",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.0.0",
    "tsx": "^4.0.0"
  }
}
```

### TypeScript Configuration

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./build",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "build"]
}
```

---

## Project Structure

### Recommended Structure

```
mcp-server-myservice/
├── src/
│   ├── index.ts              # Entry point
│   ├── server.ts             # Server setup
│   ├── tools/
│   │   ├── create.ts         # Create tools
│   │   ├── list.ts           # List tools
│   │   └── get.ts            # Get tools
│   ├── client.ts             # API client
│   ├── types.ts              # Type definitions
│   └── utils.ts              # Helper functions
├── build/                    # Compiled output
├── tests/
│   └── server.test.ts
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

---

## Server Initialization

### Basic Server (stdio transport)

```typescript
// src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  ListToolsRequestSchema,
  CallToolRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import dotenv from "dotenv";

dotenv.config();

// Validate configuration
const API_KEY = process.env.MYSERVICE_API_KEY;
if (!API_KEY) {
  throw new Error("MYSERVICE_API_KEY environment variable is required");
}

// Create server instance
const server = new Server(
  {
    name: "mcp-server-myservice",
    version: "0.1.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Register handlers
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "myservice_get_item",
        description: "Retrieve an item by ID",
        inputSchema: {
          type: "object",
          properties: {
            item_id: {
              type: "string",
              description: "The unique identifier of the item",
            },
          },
          required: ["item_id"],
        },
      },
      // ... more tools
    ],
  };
});

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  switch (name) {
    case "myservice_get_item":
      return await handleGetItem(args);
    // ... more tool handlers
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

### Server with Streamable HTTP transport

```typescript
// src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamable-http.js";
import express from "express";

const app = express();
const server = new Server(
  {
    name: "mcp-server-myservice",
    version: "0.1.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Register handlers (same as stdio example)
// ...

// Setup HTTP transport
const transport = new StreamableHTTPServerTransport({
  path: "/mcp",
});

app.use("/mcp", transport.handler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, async () => {
  console.log(`MCP Server listening on port ${PORT}`);
  await server.connect(transport);
});
```

---

## Defining Tools

### Simple Tool Registration

```typescript
import { z } from "zod";
import { zodToJsonSchema } from "zod-to-json-schema";

// Define input schema
const GetItemSchema = z.object({
  item_id: z.string().describe("The unique identifier of the item"),
});

// Register tool
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "myservice_get_item",
        description: "Retrieve an item by ID",
        inputSchema: zodToJsonSchema(GetItemSchema),
      },
    ],
  };
});

// Handle tool call
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  if (name === "myservice_get_item") {
    const parsed = GetItemSchema.parse(args);
    const item = await fetchItem(parsed.item_id);

    return {
      content: [
        {
          type: "text",
          text: `# Item ${item.id}\n\n**Title:** ${item.title}\n\n${item.description}`,
        },
      ],
    };
  }

  throw new Error(`Unknown tool: ${name}`);
});
```

### Tool with Multiple Parameters

```typescript
const SearchItemsSchema = z.object({
  query: z.string().min(1).describe("Search query string"),
  category: z.string().optional().describe("Optional category filter"),
  page: z.number().int().min(1).default(1).describe("Page number (1-based, default: 1)"),
  per_page: z
    .number()
    .int()
    .min(1)
    .max(100)
    .default(30)
    .describe("Results per page (1-100, default: 30)"),
});

type SearchItemsArgs = z.infer<typeof SearchItemsSchema>;

async function handleSearchItems(args: unknown) {
  const params = SearchItemsSchema.parse(args);

  const results = await searchAPI({
    query: params.query,
    category: params.category,
    page: params.page,
    per_page: params.per_page,
  });

  return {
    content: [
      {
        type: "text",
        text: formatSearchResults(results, params.page, params.per_page),
      },
    ],
  };
}
```

### Tool with Structured Output Schema

```typescript
import { z } from "zod";

const GetItemSchema = z.object({
  item_id: z.string().describe("The unique identifier of the item"),
});

// Define output schema
const ItemOutputSchema = z.object({
  id: z.string(),
  title: z.string(),
  description: z.string(),
  status: z.enum(["active", "pending", "closed"]),
  created_at: z.string(),
  tags: z.array(z.string()),
});

// Register tool with output schema
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "myservice_get_item",
        description: "Retrieve an item by ID",
        inputSchema: zodToJsonSchema(GetItemSchema),
        outputSchema: zodToJsonSchema(ItemOutputSchema), // Add output schema
      },
    ],
  };
});

// Return structured data
async function handleGetItem(args: unknown) {
  const params = GetItemSchema.parse(args);
  const item = await fetchItem(params.item_id);

  // Validate output matches schema
  const validatedItem = ItemOutputSchema.parse(item);

  return {
    content: [
      {
        type: "text",
        text: `# Item ${item.id}\n\n**Title:** ${item.title}\n\n${item.description}`,
      },
    ],
    structuredContent: validatedItem, // Include structured data
  };
}
```

---

## Input Validation with Zod

### Complex Schema Validation

```typescript
import { z } from "zod";

// Custom validation
const TagSchema = z
  .string()
  .refine((tag) => !tag.includes(" "), {
    message: "Tag names cannot contain spaces. Use hyphens instead (e.g., 'high-priority')",
  });

const CreateItemSchema = z.object({
  title: z
    .string()
    .min(1, "Title cannot be empty")
    .max(200, "Title must be 200 characters or less")
    .describe("Item title (max 200 characters)"),

  description: z.string().describe("Item description (supports Markdown)"),

  tags: z
    .array(TagSchema)
    .optional()
    .default([])
    .describe("Optional tags. Example: ['important', 'urgent']"),

  assignee: z
    .string()
    .email("Assignee must be a valid email address")
    .optional()
    .describe("Optional assignee email address"),

  priority: z
    .enum(["low", "medium", "high", "urgent"])
    .default("medium")
    .describe("Priority level (default: medium)"),
});

type CreateItemArgs = z.infer<typeof CreateItemSchema>;

async function handleCreateItem(args: unknown) {
  try {
    const params = CreateItemSchema.parse(args);
    // Use validated params
    const item = await createItem(params);
    return formatItemResponse(item);
  } catch (error) {
    if (error instanceof z.ZodError) {
      // Format validation errors
      const messages = error.errors.map((e) => `${e.path.join(".")}: ${e.message}`);
      throw new Error(`Validation failed:\n${messages.join("\n")}`);
    }
    throw error;
  }
}
```

### Nested Schema Validation

```typescript
const AddressSchema = z.object({
  street: z.string(),
  city: z.string(),
  state: z.string().length(2, "State must be 2-letter code"),
  zip: z.string().regex(/^\d{5}(-\d{4})?$/, "Invalid ZIP code format"),
});

const ContactSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  phone: z.string().regex(/^\+?[\d\s\-()]+$/, "Invalid phone number format"),
  address: AddressSchema.optional(),
});

const CreateAccountSchema = z.object({
  username: z
    .string()
    .min(3)
    .max(20)
    .regex(/^[a-zA-Z0-9_-]+$/, "Username can only contain letters, numbers, hyphens, and underscores"),

  primary_contact: ContactSchema,
  billing_contact: ContactSchema.optional(),
});
```

---

## Structured Content

The TypeScript SDK supports returning structured content alongside text content, allowing clients to choose the most appropriate format.

### Basic Structured Content

```typescript
async function handleGetItem(args: unknown) {
  const params = GetItemSchema.parse(args);
  const item = await fetchItem(params.item_id);

  return {
    content: [
      {
        type: "text",
        text: `# Item ${item.id}: ${item.title}\n\n${item.description}`,
      },
    ],
    structuredContent: {
      id: item.id,
      title: item.title,
      description: item.description,
      status: item.status,
      tags: item.tags,
      created_at: item.created_at,
    },
  };
}
```

### List Results with Structured Content

```typescript
async function handleListItems(args: unknown) {
  const params = ListItemsSchema.parse(args);
  const results = await listItems(params);

  // Format text content
  const textContent = formatItemList(results.items);

  // Include structured content
  return {
    content: [
      {
        type: "text",
        text: textContent,
      },
    ],
    structuredContent: {
      items: results.items.map((item) => ({
        id: item.id,
        title: item.title,
        status: item.status,
        created_at: item.created_at,
      })),
      pagination: {
        page: params.page,
        per_page: params.per_page,
        total_count: results.total_count,
        total_pages: Math.ceil(results.total_count / params.per_page),
        has_next: params.page * params.per_page < results.total_count,
        has_previous: params.page > 1,
      },
    },
  };
}
```

---

## Error Handling

### Actionable Error Messages

```typescript
import axios, { AxiosError } from "axios";

async function handleGetItem(args: unknown) {
  const params = GetItemSchema.parse(args);

  try {
    const response = await axios.get(
      `https://api.myservice.com/items/${params.item_id}`,
      {
        headers: {
          Authorization: `Bearer ${API_KEY}`,
        },
      }
    );

    return formatItemResponse(response.data);
  } catch (error) {
    if (axios.isAxiosError(error)) {
      const axiosError = error as AxiosError;

      if (axiosError.response?.status === 404) {
        throw new Error(
          `Item '${params.item_id}' not found. ` +
            `Verify the item ID is correct and the item exists.`
        );
      }

      if (axiosError.response?.status === 401) {
        throw new Error(
          `Authentication failed: Invalid API key. ` +
            `Verify MYSERVICE_API_KEY environment variable contains a valid API key.`
        );
      }

      if (axiosError.response?.status === 429) {
        const resetTime = axiosError.response.headers["x-ratelimit-reset"];
        throw new Error(
          `Rate limit exceeded. ` +
            `Limit resets at ${resetTime}. ` +
            `Consider using pagination to reduce request count.`
        );
      }

      if (axiosError.response?.status === 403) {
        throw new Error(
          `Access forbidden: Your API key lacks permission to access this resource. ` +
            `Verify your API key has the required scopes.`
        );
      }

      if (axiosError.response?.status && axiosError.response.status >= 500) {
        throw new Error(
          `Server error (${axiosError.response.status}): The API is experiencing issues. ` +
            `This is temporary. Please try again in a few moments.`
        );
      }
    }

    throw new Error(
      `Failed to fetch item: ${error instanceof Error ? error.message : "Unknown error"}. ` +
        `This may be a temporary issue. Please try again.`
    );
  }
}
```

### Validation Error Handling

```typescript
async function handleCreateItem(args: unknown) {
  try {
    const params = CreateItemSchema.parse(args);

    // Additional business logic validation
    if (params.title.length > 200) {
      throw new Error(
        `Title exceeds maximum length. ` +
          `The title is ${params.title.length} characters, but maximum is 200. ` +
          `Please shorten the title to 200 characters or less.`
      );
    }

    // Validate tags
    for (const tag of params.tags || []) {
      if (tag.includes(" ")) {
        throw new Error(
          `Invalid tag name '${tag}'. Tag names cannot contain spaces. ` +
            `Use '${tag.replace(/ /g, "-")}' instead.`
        );
      }
    }

    const item = await createItem(params);
    return formatItemResponse(item);
  } catch (error) {
    if (error instanceof z.ZodError) {
      const messages = error.errors.map(
        (e) => `  - ${e.path.join(".")}: ${e.message}`
      );
      throw new Error(`Validation failed:\n${messages.join("\n")}`);
    }
    throw error;
  }
}
```

---

## Complete Examples

### Example 1: GitHub Issues MCP Server

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  ListToolsRequestSchema,
  CallToolRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import { z } from "zod";
import { zodToJsonSchema } from "zod-to-json-schema";
import axios from "axios";
import dotenv from "dotenv";

dotenv.config();

const GITHUB_TOKEN = process.env.GITHUB_TOKEN;
if (!GITHUB_TOKEN) {
  throw new Error("GITHUB_TOKEN environment variable is required");
}

const GITHUB_API = "https://api.github.com";

// Schemas
const CreateIssueSchema = z.object({
  owner: z.string().describe("Repository owner (username or organization)"),
  repo: z.string().describe("Repository name"),
  title: z.string().max(256).describe("Issue title (max 256 characters)"),
  body: z.string().default("").describe("Issue body (supports Markdown)"),
  labels: z.array(z.string()).default([]).describe("Label names to add"),
});

const ListIssuesSchema = z.object({
  owner: z.string().describe("Repository owner"),
  repo: z.string().describe("Repository name"),
  state: z.enum(["open", "closed", "all"]).default("open").describe("Issue state"),
  page: z.number().int().min(1).default(1).describe("Page number (1-based)"),
  per_page: z.number().int().min(1).max(100).default(30).describe("Results per page (1-100)"),
});

// Server setup
const server = new Server(
  {
    name: "mcp-server-github",
    version: "0.1.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Tool handlers
async function handleCreateIssue(args: unknown) {
  const params = CreateIssueSchema.parse(args);

  if (params.title.length > 256) {
    throw new Error(
      `Title exceeds maximum length. ` +
        `Title is ${params.title.length} characters, maximum is 256. ` +
        `Please shorten the title.`
    );
  }

  try {
    const response = await axios.post(
      `${GITHUB_API}/repos/${params.owner}/${params.repo}/issues`,
      {
        title: params.title,
        body: params.body,
        labels: params.labels,
      },
      {
        headers: {
          Authorization: `Bearer ${GITHUB_TOKEN}`,
          Accept: "application/vnd.github+json",
        },
      }
    );

    const issue = response.data;

    return {
      content: [
        {
          type: "text",
          text:
            `# Created Issue #${issue.number}\n\n` +
            `**Title:** ${issue.title}\n` +
            `**State:** ${issue.state}\n` +
            `**URL:** ${issue.html_url}\n\n` +
            `## Body\n${issue.body || "*No description provided*"}\n\n` +
            `## Labels\n${issue.labels.map((l: any) => l.name).join(", ") || "*No labels*"}`,
        },
      ],
      structuredContent: {
        number: issue.number,
        title: issue.title,
        state: issue.state,
        url: issue.html_url,
        body: issue.body,
        labels: issue.labels.map((l: any) => l.name),
      },
    };
  } catch (error) {
    if (axios.isAxiosError(error) && error.response?.status === 404) {
      throw new Error(
        `Repository '${params.owner}/${params.repo}' not found. ` +
          `Verify the owner and repo names are correct.`
      );
    }
    throw error;
  }
}

async function handleListIssues(args: unknown) {
  const params = ListIssuesSchema.parse(args);

  try {
    const response = await axios.get(
      `${GITHUB_API}/repos/${params.owner}/${params.repo}/issues`,
      {
        params: {
          state: params.state,
          page: params.page,
          per_page: params.per_page,
        },
        headers: {
          Authorization: `Bearer ${GITHUB_TOKEN}`,
          Accept: "application/vnd.github+json",
        },
      }
    );

    const issues = response.data;

    let text = `# Issues for ${params.owner}/${params.repo}\n\n`;
    text += `**State:** ${params.state}\n`;
    text += `**Page:** ${params.page}\n`;
    text += `**Results:** ${issues.length}\n\n`;

    if (issues.length === 0) {
      text += "*No issues found*\n";
    } else {
      for (const issue of issues) {
        const labels = issue.labels.map((l: any) => l.name).join(", ");
        text += `## #${issue.number}: ${issue.title}\n`;
        text += `**State:** ${issue.state} | **Labels:** ${labels || "none"}\n`;
        text += `**URL:** ${issue.html_url}\n\n`;
      }
    }

    if (issues.length === params.per_page) {
      text += `---\nMore results may be available. Use page=${params.page + 1} to see next page.\n`;
    }

    return {
      content: [
        {
          type: "text",
          text,
        },
      ],
      structuredContent: {
        issues: issues.map((issue: any) => ({
          number: issue.number,
          title: issue.title,
          state: issue.state,
          url: issue.html_url,
          labels: issue.labels.map((l: any) => l.name),
        })),
        pagination: {
          page: params.page,
          per_page: params.per_page,
          has_more: issues.length === params.per_page,
        },
      },
    };
  } catch (error) {
    if (axios.isAxiosError(error) && error.response?.status === 404) {
      throw new Error(
        `Repository '${params.owner}/${params.repo}' not found. ` +
          `Verify the owner and repo names are correct.`
      );
    }
    throw error;
  }
}

// Register handlers
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "github_create_issue",
        description:
          "Create a new issue in a GitHub repository with title, body, and labels",
        inputSchema: zodToJsonSchema(CreateIssueSchema),
      },
      {
        name: "github_list_issues",
        description:
          "List issues in a GitHub repository with optional filtering and pagination",
        inputSchema: zodToJsonSchema(ListIssuesSchema),
      },
    ],
  };
});

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  switch (name) {
    case "github_create_issue":
      return await handleCreateIssue(args);
    case "github_list_issues":
      return await handleListIssues(args);
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("GitHub MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

---

## Testing

### Manual Testing with MCP Inspector

```bash
# Build the project
npm run build

# Run MCP Inspector
npx @modelcontextprotocol/inspector build/index.js
```

### Unit Testing with Jest

```bash
npm install --save-dev jest @types/jest ts-jest
```

```typescript
// tests/server.test.ts
import { describe, it, expect, jest } from "@jest/globals";
import axios from "axios";

jest.mock("axios");
const mockedAxios = axios as jest.Mocked<typeof axios>;

describe("GitHub MCP Server", () => {
  it("should create an issue", async () => {
    const mockIssue = {
      number: 123,
      title: "Test Issue",
      state: "open",
      html_url: "https://github.com/owner/repo/issues/123",
      body: "Test body",
      labels: [],
    };

    mockedAxios.post.mockResolvedValue({ data: mockIssue });

    const result = await handleCreateIssue({
      owner: "owner",
      repo: "repo",
      title: "Test Issue",
      body: "Test body",
      labels: [],
    });

    expect(result.content[0].text).toContain("Test Issue");
    expect(result.structuredContent?.number).toBe(123);
  });

  it("should handle not found error", async () => {
    mockedAxios.post.mockRejectedValue({
      isAxiosError: true,
      response: { status: 404 },
    });

    await expect(
      handleCreateIssue({
        owner: "owner",
        repo: "nonexistent",
        title: "Test",
        body: "",
        labels: [],
      })
    ).rejects.toThrow("not found");
  });
});
```

---

## Quality Checklist

### Code Quality

- [ ] TypeScript strict mode enabled
- [ ] All functions have proper type annotations
- [ ] No use of `any` type (use `unknown` instead)
- [ ] Zod schemas for all tool inputs
- [ ] Output schemas defined where applicable
- [ ] No duplicated code (DRY principle)
- [ ] Async/await for I/O operations
- [ ] No hardcoded credentials

### Tool Quality

- [ ] Clear, descriptive tool names with service prefix
- [ ] Concise tool descriptions
- [ ] Complete parameter descriptions with examples
- [ ] Input validation with Zod
- [ ] Output schemas for structured data
- [ ] Actionable error messages
- [ ] Pagination for list/search operations
- [ ] Appropriate response formatting (text + structuredContent)

### Testing

- [ ] Builds without errors (`npm run build`)
- [ ] All tools tested with MCP Inspector
- [ ] Unit tests for tool handlers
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
- [ ] Proper error handling for missing config
- [ ] Entry point in package.json bin
- [ ] Build script in package.json
- [ ] Dependencies properly declared

---

## Additional Resources

### TypeScript SDK Documentation

Load from: `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

### MCP Protocol Specification

Start with sitemap: `https://modelcontextprotocol.io/sitemap.xml`

### Best Practices

See: [MCP Best Practices](./mcp_best_practices.md)

### Evaluation Guide

See: [Evaluation Guide](./evaluation.md)

---

## Common Patterns

### API Client Wrapper

```typescript
import axios, { AxiosInstance, AxiosError } from "axios";

class APIClient {
  private client: AxiosInstance;

  constructor(baseURL: string, apiKey: string) {
    this.client = axios.create({
      baseURL,
      headers: {
        Authorization: `Bearer ${apiKey}`,
      },
    });
  }

  async get<T>(path: string, params?: any): Promise<T> {
    try {
      const response = await this.client.get<T>(path, { params });
      return response.data;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  async post<T>(path: string, data: any): Promise<T> {
    try {
      const response = await this.client.post<T>(path, data);
      return response.data;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  private handleError(error: unknown): Error {
    if (axios.isAxiosError(error)) {
      const axiosError = error as AxiosError;

      if (axiosError.response?.status === 404) {
        return new Error("Resource not found. Verify the ID is correct.");
      }

      if (axiosError.response?.status === 401) {
        return new Error("Authentication failed. Verify your API key.");
      }

      if (axiosError.response?.status === 429) {
        return new Error("Rate limit exceeded. Please try again later.");
      }
    }

    return new Error(`API request failed: ${error instanceof Error ? error.message : "Unknown error"}`);
  }
}
```

### Response Formatter

```typescript
interface Item {
  id: string;
  title: string;
  description: string;
  status: string;
  created_at: string;
}

function formatItem(item: Item): string {
  return `# Item ${item.id}

**Title:** ${item.title}
**Status:** ${item.status}
**Created:** ${new Date(item.created_at).toLocaleString()}

## Description
${item.description}
`;
}

function formatItemList(items: Item[], page: number, per_page: number): string {
  if (items.length === 0) {
    return "# Items\n\n*No items found*";
  }

  let result = `# Items (Page ${page})\n\nFound ${items.length} items:\n\n`;

  for (const item of items) {
    result += `## ${item.title}\n`;
    result += `**ID:** ${item.id} | **Status:** ${item.status}\n`;
    result += `${item.description.substring(0, 100)}...\n\n`;
  }

  if (items.length === per_page) {
    result += `---\nMore results may be available. Use page=${page + 1} to see next page.\n`;
  }

  return result;
}
```

---

## Troubleshooting

### Common Issues

**TypeScript compilation errors**:
```bash
npm run build
# Fix errors shown in output
```

**Module resolution issues**:
- Ensure `"type": "module"` in package.json
- Use `.js` extensions in imports
- Check `tsconfig.json` module settings

**MCP Inspector connection issues**:
```bash
# Ensure server builds successfully
npm run build

# Run inspector with correct path
npx @modelcontextprotocol/inspector build/index.js
```

**Environment variables not loading**:
```typescript
import dotenv from "dotenv";
dotenv.config(); // Add at top of file
```

### Debug Logging

```typescript
const DEBUG = process.env.DEBUG === "true";

function log(...args: any[]) {
  if (DEBUG) {
    console.error("[DEBUG]", ...args);
  }
}

async function handleGetItem(args: unknown) {
  log("handleGetItem called with:", args);
  const params = GetItemSchema.parse(args);
  log("Parsed params:", params);

  const item = await fetchItem(params.item_id);
  log("Fetched item:", item);

  return formatItemResponse(item);
}
```

Run with debug logging:
```bash
DEBUG=true node build/index.js
```
