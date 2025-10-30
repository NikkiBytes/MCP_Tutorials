# SmartAPI-MCP Prompt Interpretation Inspection Guide

## Executive Summary

The smartapi-mcp interprets prompts through the AWS Labs OpenAPI MCP Server's `MCPPromptManager`, which automatically generates MCP-compliant prompts from OpenAPI specifications. Prompts are created for each API operation and can be inspected via MCP protocol commands, debug logging, or direct server introspection.

---

## 1. Prompt Generation Architecture

**Location**: `smartapi_mcp/awslabs_server.py` (lines 246-264)

**Summary**: Prompts are automatically generated from OpenAPI specs during server initialization using the `MCPPromptManager` class from the `awslabs.openapi_mcp_server.prompts` module.

**Key Points**:
- Prompt generation occurs in the `create_mcp_server()` function
- Each API operation from the OpenAPI spec gets a corresponding prompt
- Prompts are registered with the FastMCP server instance
- Generation happens asynchronously: `await prompt_manager.generate_prompts(server, config.api_name, openapi_spec)`
- Failures in prompt generation are caught and logged as warnings (line 260-264)

---

## 2. Prompt Storage and Access

**Location**: `smartapi_mcp/awslabs_server.py` (lines 352-369)

**Summary**: Prompts are stored in the server's internal `_prompt_manager._prompts` dictionary and can be accessed via the MCP protocol's `prompts/list` and `prompts/get` methods.

**Key Points**:
- Server exposes `get_prompts()` async method
- Prompt count tracked: `len(server._prompt_manager._prompts)`
- Prompt names logged at info level during server startup (line 369)
- All registered prompt names available via: `list(server._prompt_manager._prompts.keys())`

---

## 3. Inspection Methods

### 3.1 MCP Protocol Commands

**Summary**: Use the MCP JSON-RPC protocol to query prompts directly from a running server.

**Available Commands**:
- `prompts/list` - Returns all available prompts
- `prompts/get` - Retrieves details for a specific prompt by name

**Example Request**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "prompts/list",
  "params": {}
}
```

### 3.2 Debug Logging

**Summary**: Enable detailed logging to see prompt generation in real-time.

**Commands**:
```bash
# Full debug output
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id <your_id>

# Filter for prompt-related logs only
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id <your_id> 2>&1 | grep -i prompt
```

**What You'll See**:
- Prompt generation attempts (line 247)
- Number of prompts registered
- Prompt names and details
- Any generation failures or warnings

### 3.3 Test Client

**Location**: `test_mcp_client.py`

**Summary**: Existing test client can be modified to inspect prompts via stdio communication.

**Modification Required**:
- Add `prompts/list` request after initialization
- Add `prompts/get` requests for specific prompt details
- Parse and display prompt structure and arguments

---

## 4. Programmatic Inspection

**Summary**: Access prompts directly in Python code for detailed analysis.

**Code Example**:
```python
# Get all prompts
prompts = await server.get_prompts()

# Iterate through prompts
for prompt_name, prompt_obj in prompts.items():
    print(f"Prompt: {prompt_name}")
    print(f"Description: {prompt_obj.description}")
    print(f"Arguments: {prompt_obj.arguments}")
```

**Key Attributes**:
- `name` - Prompt identifier
- `description` - Human-readable purpose
- `arguments` - Expected input parameters
- Associated OpenAPI operation metadata

---

## 5. Related Components

### 5.1 Route Mapping

**Location**: `smartapi_mcp/awslabs_server.py` (lines 194-210)

**Summary**: GET operations with query parameters are explicitly mapped as TOOLS, affecting how they're exposed as prompts.

### 5.2 Server Metadata Resources

**Location**: `smartapi_mcp/server.py` (lines 88-177)

**Summary**: The merged server provides JSON resources for inspecting server configuration, though these focus on tools rather than prompts.

**Available Resources**:
- `file:///smartapi/manifest.json` - Complete server manifest
- `file:///smartapi/tools-summary.json` - Tool summaries by API
- `file:///smartapi/openapi-specs.json` - Full OpenAPI specifications

---

## Quick Start Commands

```bash
# 1. Run with debug logging
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id edcbbf0d48afebd0d25e2d66d6596a2a

# 2. Test client with stdio
python test_mcp_client.py

# 3. Inspect prompt count
# Check server logs for: "Registered prompts: [...]"
```

---

## Additional Resources

- MCP Protocol Specification: https://modelcontextprotocol.io/
- AWS Labs OpenAPI MCP Server: https://github.com/awslabs/openapi-mcp-server
- SmartAPI Documentation: https://smart-api.info/
