# MCP Server Builder Guide

> **Comprehensive guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools.**

## 📖 Overview

This repository contains a complete guide for building production-ready MCP servers. Whether you're integrating a new API service or creating custom tools for LLM agents, this guide provides everything you need to create effective, well-tested MCP servers.

**Quality Focus**: The guide emphasizes creating servers that enable LLMs to accomplish real-world tasks effectively, not just servers that technically work.

## 🚀 Quick Start

1. **Read the main guide**: [mcp-builder.md](./mcp-builder.md)
2. **Choose your language**:
   - TypeScript (recommended): [TypeScript Guide](./reference/node_mcp_server.md)
   - Python: [Python Guide](./reference/python_mcp_server.md)
3. **Follow best practices**: [MCP Best Practices](./reference/mcp_best_practices.md)
4. **Create evaluations**: [Evaluation Guide](./reference/evaluation.md)

## 📚 Documentation Structure

### Main Guide
- **[mcp-builder.md](./mcp-builder.md)** - Complete development workflow
  - Phase 1: Deep Research and Planning
  - Phase 2: Implementation
  - Phase 3: Review and Test
  - Phase 4: Create Evaluations

### Reference Guides

#### Core Guidelines
- **[MCP Best Practices](./reference/mcp_best_practices.md)** - Universal MCP guidelines
  - Server and tool naming conventions
  - Response format guidelines (JSON vs Markdown)
  - Pagination best practices
  - Transport selection (streamable HTTP vs stdio)
  - Security and error handling standards
  - Tool annotations and documentation

#### Language-Specific Implementation

- **[TypeScript Implementation Guide](./reference/node_mcp_server.md)** - Complete TypeScript/Node.js guide
  - Project structure and configuration
  - Zod schema patterns
  - Tool registration with `server.registerTool`
  - Structured content patterns
  - Complete working examples
  - Testing with MCP Inspector
  - Quality checklist

- **[Python Implementation Guide](./reference/python_mcp_server.md)** - Complete Python/FastMCP guide
  - Server initialization patterns
  - Pydantic model examples
  - Tool registration with `@mcp.tool`
  - Complete working examples
  - Testing approaches
  - Quality checklist

#### Evaluation Guide
- **[Evaluation Guide](./reference/evaluation.md)** - Creating effective evaluations
  - Question creation guidelines
  - Answer verification strategies
  - XML format specifications
  - Example questions and answers
  - Running evaluations
  - Interpreting results

## 🎯 What You'll Learn

### MCP Architecture & Design
- Modern MCP design principles
- API coverage vs workflow tools
- Tool naming and discoverability
- Context management for agents
- Actionable error messages

### Implementation Best Practices
- Input validation with Zod (TypeScript) or Pydantic (Python)
- Output schemas for structured data
- Proper error handling patterns
- Pagination implementation
- Response formatting (JSON and Markdown)

### Testing & Quality Assurance
- Manual testing with MCP Inspector
- Creating comprehensive evaluations
- Unit and integration testing
- Code quality standards

### Real-World Examples
- GitHub Issues MCP server
- Weather API MCP server
- Slack MCP server (evaluation examples)
- Complete working code samples

## 🛠️ Recommended Stack

**Language**: TypeScript (recommended)
- High-quality SDK support
- Good compatibility in many execution environments
- Excellent tooling and type safety
- AI models generate high-quality TypeScript code

**Transport**:
- Streamable HTTP for remote servers (stateless JSON)
- stdio for local servers

**Alternative**: Python with FastMCP
- Simpler syntax for quick prototypes
- Good for data science integrations
- Strong community support

## 📋 Key Principles

1. **Comprehensive API Coverage**: Prioritize complete API coverage over specialized workflows
2. **Clear Tool Naming**: Use consistent prefixes and action-oriented naming
3. **Actionable Errors**: Error messages should guide agents toward solutions
4. **Proper Pagination**: Always paginate list/search operations
5. **Structured Outputs**: Provide both text and structured content when possible
6. **Real-World Testing**: Create evaluations that test realistic, complex scenarios

## 🔍 Quality Indicators

A high-quality MCP server has:
- ✅ Tools that are easily discoverable with clear names
- ✅ Comprehensive, helpful descriptions
- ✅ Actionable error messages with specific guidance
- ✅ Proper pagination on all list operations
- ✅ Well-formatted responses (JSON + Markdown)
- ✅ Complete test coverage with MCP Inspector
- ✅ Evaluations demonstrating real-world effectiveness

## 🚦 Getting Started

### 1. Research Phase
```bash
# Study MCP protocol
# Review API documentation
# Plan tool coverage
```

### 2. Implementation Phase
```bash
# TypeScript
npm init -y
npm install @modelcontextprotocol/sdk zod

# Python
pip install fastmcp httpx pydantic
```

### 3. Testing Phase
```bash
# Build and test
npm run build  # TypeScript
python -m py_compile server.py  # Python

# Run MCP Inspector
npx @modelcontextprotocol/inspector
```

### 4. Evaluation Phase
```bash
# Create evaluation.xml
# Verify answers manually
# Run automated tests
```

## 📖 Example Workflow

```
1. Read mcp-builder.md for overview
2. Study mcp_best_practices.md for guidelines
3. Choose language and review implementation guide
4. Build your MCP server following patterns
5. Test with MCP Inspector
6. Create evaluations following evaluation.md
7. Iterate based on evaluation results
```

## 🔗 External Resources

### Official Documentation
- **MCP Protocol**: https://modelcontextprotocol.io/
  - Start with sitemap: `https://modelcontextprotocol.io/sitemap.xml`
  - Fetch pages with `.md` suffix for markdown

### SDKs
- **TypeScript SDK**: https://github.com/modelcontextprotocol/typescript-sdk
- **Python SDK**: https://github.com/modelcontextprotocol/python-sdk

### Tools
- **MCP Inspector**: `npx @modelcontextprotocol/inspector`
  - Essential for testing and debugging MCP servers

## 📝 Document Conventions

Throughout this guide:
- 🚀 indicates workflow steps
- 📋 indicates checklists
- 🐍 indicates Python-specific content
- ⚡ indicates TypeScript-specific content
- ✅ indicates evaluation/testing content
- ❌/✅ indicates bad/good examples

## 🤝 Contributing

This guide is designed to be comprehensive and up-to-date. Contributions that improve clarity, add examples, or update best practices are welcome.

## 📄 License

Complete terms in LICENSE.txt

## 🎓 Learning Path

### Beginner
1. Read [mcp-builder.md](./mcp-builder.md) overview
2. Study one language guide (TypeScript or Python)
3. Build a simple MCP server (e.g., Weather API)
4. Test with MCP Inspector

### Intermediate
1. Review [MCP Best Practices](./reference/mcp_best_practices.md)
2. Implement pagination and error handling
3. Add structured content to responses
4. Create basic evaluations

### Advanced
1. Study [Evaluation Guide](./reference/evaluation.md) deeply
2. Create comprehensive evaluations (10+ questions)
3. Optimize for agent discoverability
4. Implement complex workflow tools
5. Measure and improve evaluation accuracy

## 🎯 Success Criteria

Your MCP server is ready when:
- ✅ All tools work with MCP Inspector
- ✅ Error messages are actionable
- ✅ Pagination works correctly
- ✅ Tool names are clear and consistent
- ✅ Evaluations show >80% accuracy
- ✅ Documentation is complete
- ✅ No hardcoded credentials

## 💡 Tips for Success

1. **Start small**: Begin with basic CRUD operations
2. **Test early**: Use MCP Inspector from day one
3. **Focus on errors**: Spend time crafting helpful error messages
4. **Think like an agent**: What information would help tool discovery?
5. **Iterate on evaluations**: Low scores reveal improvement opportunities
6. **Follow conventions**: Consistent patterns help agents learn faster

## 🔄 Continuous Improvement

1. Run evaluations regularly
2. Analyze failure patterns
3. Improve tool descriptions
4. Add missing functionality
5. Refine error messages
6. Re-run evaluations
7. Measure improvement

---

**Ready to build?** Start with [mcp-builder.md](./mcp-builder.md) and create your first MCP server!
