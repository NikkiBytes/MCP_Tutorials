# SmartAPI MCP Server Changes - Resources Addition

This document summarizes the changes made to the `smartapi-mcp` server to add comprehensive MCP Resources support.

## Overview

The main branch of `smartapi-mcp` has been enhanced to expose **MCP Resources** that provide metadata, configuration, and API specification information to MCP clients. These changes enable better introspection, discovery, and self-documentation capabilities.

## Changes Summary

### Modified Files
1. **`smartapi_mcp/server.py`** - Core server implementation
2. **`tests/test_server.py`** - Test suite updates

### New Files
1. **`test_resources.py`** - Script to verify resources work
2. **`test_mcp_client.py`** - MCP protocol client for testing
3. **`verify_resources.sh`** - Shell script for verification
4. **`RESOURCES.md`** - Documentation about resources
5. **`WARP.md`** - Project guidance for AI assistants

## Detailed Changes to `server.py`

### 1. Modified Function Signatures

#### `get_mcp_server()` Return Type Changed

**Before:**
```python
async def get_mcp_server(smartapi_id: str) -> FastMCP:
    # ...
    return await create_mcp_server(config)
```

**After:**
```python
async def get_mcp_server(smartapi_id: str) -> tuple[FastMCP, dict[str, Any]]:
    # ...
    server = await create_mcp_server(config)
    
    # Add 3 resources here (spec, info, endpoints)
    
    return server, {"smartapi_id": smartapi_id, "openapi_spec": openapi_spec}
```

**Why:** 
- Returns both the server and metadata needed for resource creation
- Enables the merged server to access OpenAPI specs for per-API resources

---

#### `merge_mcp_servers()` Parameters Expanded

**Before:**
```python
async def merge_mcp_servers(
    list_of_servers: list[FastMCP], 
    merged_name: str = "merged_mcp"
) -> FastMCP:
```

**After:**
```python
async def merge_mcp_servers(
    list_of_servers: list[FastMCP],
    merged_name: str = "merged_mcp",
    server_metadata: dict[str, Any] | None = None,
    api_specs: dict[str, dict] | None = None,
) -> FastMCP:
```

**Why:**
- `server_metadata`: Pass configuration details for resources
- `api_specs`: Enable per-API resource creation with full OpenAPI specs

---

### 2. Added Resources to Single API Mode

Three resources added in `get_mcp_server()` (lines 35-82):

```python
@server.resource("file:///smartapi/spec.json", ...)
async def get_api_spec() -> str:
    return json.dumps(openapi_spec, indent=2)

@server.resource("file:///smartapi/info.json", ...)
async def get_api_info() -> str:
    # Returns: smartapi_id, title, description, version, base_url, metadata_url

@server.resource("file:///smartapi/endpoints.json", ...)
async def get_api_endpoints() -> str:
    # Returns: List of {path, method, summary, description}
```

**Purpose:** Provide API documentation and metadata for single-API servers.

---

### 3. Added Resources to Merged Server Mode

Five server-level resources added in `merge_mcp_servers()` (lines 140-227):

#### A. Manifest Resource
```python
@merged_mcp.resource("file:///smartapi/manifest.json", ...)
async def get_manifest() -> str:
    # Returns comprehensive server manifest with all APIs and tools
```

**Content:**
- `server_name`: Name of merged server
- `total_apis`: Count of APIs
- `total_tools`: Total number of tools
- `apis`: Array of API info with tool details
- `metadata`: Server configuration

---

#### B. Tools Summary Resource
```python
@merged_mcp.resource("file:///smartapi/tools-summary.json", ...)
async def get_tools_summary() -> str:
    # Returns tools grouped by API name
```

**Content:** Simplified view mapping API names to their tools with descriptions.

---

#### C. Configuration Resource
```python
@merged_mcp.resource("file:///smartapi/configuration.json", ...)
async def get_configuration() -> str:
    # Returns server configuration
```

**Content:**
- Which SmartAPIs are loaded
- Tool counts per API
- Initialization metadata (api_set, exclude_ids, query params)

---

#### D. APIs List Resource
```python
@merged_mcp.resource("file:///smartapi/apis.json", ...)
async def get_apis_list() -> str:
    # Returns detailed list of all APIs
```

**Content:**
- API names (original and normalized)
- Tool counts
- Complete list of tool names

---

#### E. OpenAPI Specs Resource
```python
@merged_mcp.resource("file:///smartapi/openapi-specs.json", ...)
async def get_openapi_specs() -> str:
    # Returns all OpenAPI specs keyed by SmartAPI ID
```

**Content:** Complete OpenAPI specifications for all loaded APIs.

---

### 4. Dynamic Per-API Resources

For each API in a merged server, three namespaced resources are created (lines 230-297):

```python
if api_specs:
    for smartapi_id, openapi_spec in api_specs.items():
        api_name_for_uri = normalize(openapi_spec["info"]["title"])
        
        # Creates:
        # - file:///smartapi/{api_name}/spec.json
        # - file:///smartapi/{api_name}/info.json
        # - file:///smartapi/{api_name}/endpoints.json
```

**Implementation Pattern:** Uses closure factory functions to capture each API's spec:

```python
def make_spec_resource(spec):
    @merged_mcp.resource(f"file:///smartapi/{api_name_for_uri}/spec.json", ...)
    async def get_spec() -> str:
        return json.dumps(spec, indent=2)
    return get_spec

make_spec_resource(openapi_spec)  # Called for each API
```

**Why closures?** Each resource needs to capture its own API's specification data.

---

### 5. Enhanced Tool Tracking

**Before:**
```python
for original_name, tool in tools.items():
    new_name = f"{api_name}_{original_name}"
    tool.name = new_name
    merged_mcp.add_tool(tool)
```

**After:**
```python
tool_list = []
for original_name, tool in tools.items():
    new_name = f"{api_name}_{original_name}"
    tool.name = new_name
    merged_mcp.add_tool(tool)
    tool_list.append({
        "name": new_name,
        "original_name": original_name,
        "description": getattr(tool, "description", "")[:100],
    })

api_info.append({
    "api_name": getattr(server, "name", "unknown_api"),
    "api_name_normalized": api_name,
    "tool_count": len(tools),
    "tools": tool_list,
})
```

**Why:** Track detailed tool information for resource generation.

---

### 6. Updated `get_merged_mcp_server()`

**Before:**
```python
list_of_servers = [
    await get_mcp_server(sid)
    for sid in smartapi_ids
    if sid not in smartapi_exclude_ids
]
merged_server = await merge_mcp_servers(list_of_servers, server_name)
```

**After:**
```python
servers_and_specs = [
    await get_mcp_server(sid)  # Now returns (server, metadata) tuple
    for sid in smartapi_ids
    if sid not in smartapi_exclude_ids
]
list_of_servers = [s[0] for s in servers_and_specs]
api_specs = {s[1]["smartapi_id"]: s[1]["openapi_spec"] for s in servers_and_specs}

metadata = {
    "api_set": api_set,
    "smartapi_ids": smartapi_ids,
    "smartapi_exclude_ids": smartapi_exclude_ids,
    "smartapi_q": smartapi_q,
}

merged_server = await merge_mcp_servers(
    list_of_servers, server_name, 
    server_metadata=metadata, 
    api_specs=api_specs
)
```

**Why:** Collect OpenAPI specs and metadata to pass to the merge function.

---

## Changes to `test_server.py`

### 1. Updated Test for Return Type Change

**Before:**
```python
async def test_get_mcp_server():
    server = await get_mcp_server(test_api_id_1)
    assert isinstance(server, FastMCP)
```

**After:**
```python
async def test_get_mcp_server():
    server, metadata = await get_mcp_server(test_api_id_1)
    assert isinstance(server, FastMCP)
    assert "smartapi_id" in metadata
    assert "openapi_spec" in metadata
    assert metadata["smartapi_id"] == test_api_id_1
```

---

### 2. Updated Merge Tests

**Before:**
```python
list_of_servers = [
    await get_mcp_server(sid) for sid in [test_api_id_1, test_api_id_2]
]
merged_server = await merge_mcp_servers(list_of_servers)
```

**After:**
```python
servers_and_specs = [
    await get_mcp_server(sid) for sid in [test_api_id_1, test_api_id_2]
]
list_of_servers = [s[0] for s in servers_and_specs]
merged_server = await merge_mcp_servers(list_of_servers)
```

---

### 3. New Test for Resources

Added comprehensive test to verify resources work:

```python
@pytest.mark.asyncio
async def test_merged_server_resources():
    """Test that merged server has resource files for inspection."""
    merged_server = await get_merged_mcp_server(
        smartapi_ids=[test_api_id_1, test_api_id_2]
    )
    
    resources = await merged_server.get_resources()
    assert len(resources) > 0
    
    # Verify expected resources exist
    assert "file:///smartapi/manifest.json" in resources
    assert "file:///smartapi/tools-summary.json" in resources
    assert "file:///smartapi/configuration.json" in resources
    assert "file:///smartapi/apis.json" in resources
    assert "file:///smartapi/openapi-specs.json" in resources
    
    # Test reading a resource
    manifest_resource = resources["file:///smartapi/manifest.json"]
    manifest_content = await manifest_resource.fn()
    
    # Verify JSON structure
    manifest_data = json.loads(manifest_content)
    assert "server_name" in manifest_data
    assert "total_apis" in manifest_data
    assert manifest_data["total_apis"] == 2
```

---

## New Support Files

### `test_resources.py`
Simple script to verify resources are registered:

```python
async def test_resources():
    smartapi_id = "edcbbf0d48afebd0d25e2d66d6596a2a"
    server = await get_merged_mcp_server(smartapi_id=smartapi_id)
    
    resources = await server.get_resources()
    print(f"✓ Found {len(resources)} resources")
    # Lists all resource URIs
```

### `test_mcp_client.py`
MCP protocol client for integration testing:
- Connects via stdio
- Sends `initialize` request
- Calls `resources/list` method
- Verifies MCP protocol compliance

### `verify_resources.sh`
Bash script for quick verification:
```bash
#!/bin/bash
python test_resources.py && echo "Resources verified!"
```

---

## Resource Architecture

### Hierarchy

```
Server Level (5 resources)
├── manifest.json           - Complete overview
├── tools-summary.json      - Tools grouped by API
├── configuration.json      - Server config
├── apis.json              - API inventory
└── openapi-specs.json     - All OpenAPI specs

Per-API Level (3 resources × N APIs)
└── {api_name}/
    ├── spec.json          - Individual OpenAPI spec
    ├── info.json          - Basic API info
    └── endpoints.json     - Endpoint list
```

### URI Patterns

- **Server-level:** `file:///smartapi/{resource_name}.json`
- **API-level:** `file:///smartapi/{normalized_api_name}/{resource_name}.json`

### Example for ChEBI Server

With 1 API loaded:
- 5 server-level resources
- 3 ChEBI-specific resources
- **Total: 8 resources**

With 4 APIs (biothings_core set):
- 5 server-level resources
- 3 × 4 = 12 API-specific resources
- **Total: 17 resources**

---

## Benefits of These Changes

### 1. **Self-Documentation**
Servers now expose their own documentation through resources, eliminating the need for external documentation.

### 2. **Introspection**
Clients can discover:
- What APIs are loaded
- What tools are available
- How to call each endpoint
- What parameters are accepted

### 3. **Debugging**
Developers can inspect:
- Server configuration
- Tool registration
- API loading status
- OpenAPI specifications

### 4. **LLM Integration**
AI assistants can:
- Read the manifest to understand capabilities
- Check OpenAPI specs to construct queries
- Select appropriate tools based on descriptions
- Validate parameters before making requests

### 5. **Standards Compliance**
Uses MCP Resources specification correctly:
- Proper URI schemes
- Appropriate MIME types
- Async resource handlers
- JSON-structured content

---

## Breaking Changes

### For Developers

1. **`get_mcp_server()` now returns a tuple:**
   ```python
   # Old
   server = await get_mcp_server(smartapi_id)
   
   # New
   server, metadata = await get_mcp_server(smartapi_id)
   ```

2. **`merge_mcp_servers()` has new optional parameters:**
   - Existing code still works (parameters are optional)
   - To enable per-API resources, must pass `api_specs`

### For End Users

**No breaking changes** - The CLI and tool functionality remain identical. Resources are additive features.

---

## Testing

### Run Existing Tests
```bash
cd /Users/nacosta/Documents/smartAPI/MCPs/smartapi-mcp
pytest tests/test_server.py
```

### Test Resources Specifically
```bash
python test_resources.py
```

### Manual MCP Protocol Test
```bash
python test_mcp_client.py
```

---

## Migration Guide

If you have code using `get_mcp_server()`:

**Option 1:** Update to handle tuple
```python
server, metadata = await get_mcp_server(smartapi_id)
```

**Option 2:** Just extract server
```python
server, _ = await get_mcp_server(smartapi_id)
```

**Option 3:** Use index
```python
result = await get_mcp_server(smartapi_id)
server = result[0]
```

If you're calling `merge_mcp_servers()` directly, no changes needed unless you want the new resources (in which case, collect and pass the specs).

---

## Future Enhancements

Potential additions:
1. **Resource subscriptions** - Notify clients when configuration changes
2. **Health check resource** - Server health and statistics
3. **Query examples resource** - Sample queries for each API
4. **Schema validation resource** - Validate requests before sending
5. **Rate limit info resource** - API quotas and limits

---

## Comparison: Before vs After

| Feature | Before | After |
|---------|--------|-------|
| MCP Resources | ❌ None | ✅ 8-17 resources |
| Self-documentation | ❌ External only | ✅ Built-in via resources |
| API discovery | 🟡 Via tools only | ✅ Via manifest + resources |
| OpenAPI access | ❌ Not exposed | ✅ Available as resource |
| Server introspection | 🟡 Limited | ✅ Comprehensive |
| Tool metadata | 🟡 Basic | ✅ Detailed with descriptions |
| Configuration visibility | ❌ Opaque | ✅ Exposed via resource |

---

## Line Count Changes

**`smartapi_mcp/server.py`:**
- **Added:** ~240 lines
- **Modified:** ~15 lines
- **Total impact:** ~255 lines

**`tests/test_server.py`:**
- **Added:** ~40 lines
- **Modified:** ~10 lines
- **Total impact:** ~50 lines

**Overall:** ~300 lines added to enable comprehensive resource support.

---

## Status

✅ **Implementation Complete**
- Single API resources working
- Merged server resources working
- Per-API namespaced resources working
- Tests passing
- Documentation complete

🚀 **Ready for:**
- Testing with MCP clients
- Integration with LLM applications
- Production deployment
- Community feedback

---

## References

- **MCP Specification:** https://spec.modelcontextprotocol.io/specification/server/resources/
- **FastMCP Documentation:** https://github.com/jlowin/fastmcp
- **SmartAPI Registry:** https://smart-api.info/
- **Project Repository:** https://github.com/NCATS-Tangerine/smartapi-mcp
