# MCP Prompts Tutorial

## What are MCP Prompts?

**MCP Prompts** are reusable, templated instructions that MCP servers can expose to AI assistants (clients). They provide a standardized way to guide LLMs in performing specific tasks or queries against your API.

### Key Concepts

- 🎯 **Prompt** = A pre-defined template with instructions for the LLM
- 📝 **Arguments** = Variables that can be filled in when using the prompt
- 🔄 **Reusability** = Same prompt structure can be used multiple times with different inputs
- 🤖 **LLM Guidance** = Prompts help LLMs understand how to use your API effectively

---

## How Prompts Work in MCP

### The MCP Prompt Lifecycle

```
1. Server Initialization
   ↓
2. Prompts Registered (from OpenAPI spec)
   ↓
3. Client Connects
   ↓
4. Client Lists Available Prompts (prompts/list)
   ↓
5. Client Requests Specific Prompt (prompts/get)
   ↓
6. Server Returns Prompt Template + Arguments
   ↓
7. Client Fills Arguments & Uses Prompt
```

### MCP Protocol Methods

**`prompts/list`**
- Returns all available prompts
- Provides prompt names and descriptions
- No parameters required

**`prompts/get`**
- Retrieves a specific prompt with full details
- Requires `name` parameter
- Returns template text and argument definitions

---

## Prompts in smartapi-mcp

### How smartapi-mcp Generates Prompts

In smartapi-mcp, prompts are **automatically generated** from OpenAPI specifications using the AWS Labs `MCPPromptManager`.

**Generation Process:**

```python
# From smartapi_mcp/awslabs_server.py (lines 246-258)

# 1. Create the prompt manager
prompt_manager = MCPPromptManager()

# 2. Generate prompts from OpenAPI spec
await prompt_manager.generate_prompts(
    server,           # FastMCP server instance
    config.api_name,  # API name (e.g., "MyGene.info API")
    openapi_spec      # Complete OpenAPI specification
)

# 3. Register resource handler for API responses
prompt_manager.register_api_resource_handler(
    server, 
    config.api_name, 
    client
)
```

### What Gets Generated?

For each **operation** in your OpenAPI spec, smartapi-mcp creates:

1. **A named prompt** - Based on the operation ID
2. **Argument definitions** - Derived from operation parameters
3. **Instructions** - How to use that specific API endpoint
4. **Context** - What the operation does and returns

### Example: Gene Query Prompt

**OpenAPI Operation:**
```yaml
/query:
  get:
    operationId: queryGenes
    summary: Query for gene annotations
    parameters:
      - name: q
        in: query
        description: Query string
        required: true
```

**Generated Prompt:**
- **Name:** `queryGenes`
- **Arguments:** 
  - `q` (required): Query string to search genes
- **Template:** Instructions on how to construct gene queries
- **Usage:** LLM uses this to help users search genes

---

## Key smartapi-mcp Implementation Details

### 1. Prompt Storage

**Location:** `smartapi_mcp/awslabs_server.py` (lines 352-369)

```python
# Prompts stored internally
server._prompt_manager._prompts  # Dictionary of all prompts

# Access prompts
prompts = await server.get_prompts()

# Count prompts
prompt_count = len(server._prompt_manager._prompts)

# List prompt names
prompt_names = list(server._prompt_manager._prompts.keys())
```

### 2. Multiple APIs = Merged Prompts

When using multiple SmartAPIs, prompts from all APIs are merged:

**Location:** `smartapi_mcp/server.py` (lines 36-87)

```python
# Each server has its own prompts
server1_prompts = await server1.get_prompts()
server2_prompts = await server2.get_prompts()

# Merged server combines all prompts
merged_server = await merge_mcp_servers([server1, server2])
all_prompts = await merged_server.get_prompts()
```

**Naming Convention:**
- Tools get prefixed: `{api_name}_{tool_name}`
- Prompts may follow similar convention to avoid conflicts

### 3. Prompt Generation Can Fail

**Location:** `smartapi_mcp/awslabs_server.py` (lines 260-264)

```python
except Exception as e:
    logger.warning(f"Failed to generate operation-specific prompts: {e}")
    import traceback
    logger.warning(f"Traceback: {traceback.format_exc()}")
```

**Why It Might Fail:**
- ❌ Invalid OpenAPI specification format
- ❌ Missing required fields in operations
- ❌ Unsupported operation types
- ⚠️ Server continues running even if prompt generation fails

---

## Practical Examples

### Example 1: Listing Prompts

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "prompts/list",
  "params": {}
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "prompts": [
      {
        "name": "queryGenes",
        "description": "Query for gene annotations using various filters"
      },
      {
        "name": "getGeneById",
        "description": "Retrieve detailed gene information by ID"
      }
    ]
  }
}
```

### Example 2: Getting a Specific Prompt

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "prompts/get",
  "params": {
    "name": "queryGenes"
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "name": "queryGenes",
    "description": "Query for gene annotations",
    "arguments": [
      {
        "name": "q",
        "description": "Query string (e.g., gene symbol, ID)",
        "required": true
      },
      {
        "name": "fields",
        "description": "Fields to return (comma-separated)",
        "required": false
      }
    ]
  }
}
```

### Example 3: Inspecting Prompts Programmatically

```python
#!/usr/bin/env python3
import asyncio
from smartapi_mcp.server import get_merged_mcp_server

async def inspect_prompts():
    # Create server
    server = await get_merged_mcp_server(
        smartapi_id="edcbbf0d48afebd0d25e2d66d6596a2a"
    )
    
    # Get all prompts
    prompts = await server.get_prompts()
    
    print(f"Found {len(prompts)} prompts:\n")
    
    # Inspect each prompt
    for name, prompt in prompts.items():
        print(f"Prompt: {name}")
        print(f"  Description: {prompt.description}")
        
        if hasattr(prompt, 'arguments'):
            print(f"  Arguments:")
            for arg in prompt.arguments:
                req = "required" if arg.get('required') else "optional"
                print(f"    - {arg['name']} ({req})")
        print()

if __name__ == "__main__":
    asyncio.run(inspect_prompts())
```

---

## Prompts vs Tools vs Resources

Understanding the differences:

| Feature | **Prompts** | **Tools** | **Resources** |
|---------|------------|----------|--------------|
| **Purpose** | Guide LLMs with instructions | Execute API operations | Provide reference data |
| **When Used** | Before making API calls | During API interactions | For context/config |
| **Example** | "How to query genes" | `queryGenes()` function | OpenAPI spec JSON |
| **Interactive** | No (just templates) | Yes (performs actions) | No (read-only data) |
| **In smartapi-mcp** | Generated from operations | Generated from endpoints | Manifest, specs, config |

### How They Work Together

```
1. LLM receives PROMPT: "Query genes by symbol"
   ↓
2. LLM understands it needs to use TOOL: queryGenes()
   ↓
3. LLM may check RESOURCE: OpenAPI spec for parameter details
   ↓
4. LLM calls TOOL with proper arguments
   ↓
5. Server executes API request
   ↓
6. Results returned to LLM
```

---

## Debugging Prompts in smartapi-mcp

### Method 1: Debug Logging

```bash
# Enable debug logging
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id <id>

# Filter for prompt messages
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id <id> 2>&1 | grep -i prompt
```

**What to look for:**
- `"Generating MCP prompts for API: ..."` - Generation started
- `"Registered prompts: [...]"` - List of created prompts
- `"Failed to generate operation-specific prompts"` - Errors

### Method 2: Use Test Client

Modify `test_mcp_client.py` to request prompts:

```python
# Add after initialization
prompts_request = {
    "jsonrpc": "2.0",
    "id": 3,
    "method": "prompts/list",
    "params": {}
}

process.stdin.write(json.dumps(prompts_request) + "\n")
process.stdin.flush()

response = process.stdout.readline()
data = json.loads(response)
print(f"Available prompts: {data['result']['prompts']}")
```

### Method 3: MCP Inspector

Use `mcp-inspector` tool (mentioned in your WARP.md rules):

```bash
# Inspect your smartapi-mcp server
mcp-inspector smartapi-mcp --smartapi_id <id>

# Navigate to Prompts section
# View prompt details interactively
```

---

## Best Practices

### For Prompt Generation

✅ **DO:**
- Ensure OpenAPI specs have clear operation descriptions
- Use descriptive `operationId` values (these become prompt names)
- Document all parameters thoroughly
- Test prompt generation with debug logging enabled

❌ **DON'T:**
- Assume all operations will generate prompts
- Ignore prompt generation warnings in logs
- Use generic operation IDs like "operation1"

### For Using Prompts

✅ **DO:**
- List available prompts before attempting to use them
- Check argument requirements before calling tools
- Use prompts to understand API capabilities
- Combine prompts with resources for full context

❌ **DON'T:**
- Assume prompt names match endpoint paths
- Skip validation of required arguments
- Rely solely on prompts (they're guidance, not documentation)

---

## Advanced: Custom Prompt Generation

While smartapi-mcp auto-generates prompts, you can extend functionality:

### Option 1: Modify Prompt Manager Behavior

```python
from awslabs.openapi_mcp_server.prompts import MCPPromptManager

class CustomPromptManager(MCPPromptManager):
    async def generate_prompts(self, server, api_name, openapi_spec):
        # Call parent to get default prompts
        await super().generate_prompts(server, api_name, openapi_spec)
        
        # Add custom prompts
        @server.prompt()
        async def custom_workflow():
            """Custom multi-step workflow prompt"""
            return {
                "messages": [
                    {
                        "role": "user",
                        "content": "Execute custom workflow..."
                    }
                ]
            }
```

### Option 2: Add Manual Prompts to Merged Server

```python
# After creating merged server
merged_server = await get_merged_mcp_server(smartapi_ids=[...])

# Add custom prompt
@merged_server.prompt()
async def multi_api_workflow(gene_name: str):
    """Search across multiple APIs"""
    return {
        "messages": [
            {
                "role": "user",
                "content": f"Search for {gene_name} across all available APIs"
            }
        ]
    }
```

---

## Quick Reference

### Essential Commands

```bash
# Start server with prompt logging
LOG_LEVEL=DEBUG smartapi-mcp --smartapi_id <id>

# Test prompts via stdio
python test_mcp_client.py

# Inspect with mcp-inspector
mcp-inspector smartapi-mcp --smartapi_id <id>
```

### Key Code Locations

- **Prompt Generation:** `smartapi_mcp/awslabs_server.py:246-258`
- **Prompt Storage:** `smartapi_mcp/awslabs_server.py:352-369`
- **Server Merging:** `smartapi_mcp/server.py:36-87`
- **Test Client:** `test_mcp_client.py`

### MCP Protocol Methods

- `prompts/list` - Get all available prompts
- `prompts/get` - Get specific prompt details

---

## Further Reading

- **MCP Specification:** https://modelcontextprotocol.io/
- **AWS Labs OpenAPI MCP Server:** https://github.com/awslabs/openapi-mcp-server
- **SmartAPI Registry:** https://smart-api.info/
- **FastMCP Documentation:** https://github.com/jlowin/fastmcp
- **OpenAPI Specification:** https://spec.openapis.org/oas/latest.html

---

## Summary

**MCP Prompts** in smartapi-mcp are automatically generated instruction templates that help LLMs understand how to interact with your APIs. They are:

- 🎯 Created from OpenAPI specifications
- 📋 Stored in the server's prompt manager
- 🔍 Accessible via MCP protocol
- 🤝 Combined across multiple APIs in merged servers
- 🛠️ Used alongside tools and resources for complete API integration

Understanding prompts is key to effectively using and debugging your smartapi-mcp server!
