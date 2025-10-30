# ChEBI MCP Server Resources - Inspection Report

This document provides a detailed analysis of the **Resources** exposed by the ChEBI SmartAPI MCP server implementation.

## Overview

The ChEBI MCP server (SmartAPI ID: `edcbbf0d48afebd0d25e2d66d6596a2a`) exposes **8 resources** that provide metadata, configuration, and API specification information to MCP clients.

### Server Information
- **API Name**: BioThings ChEBI API
- **Base URL**: https://biothings.ncats.io/chebi
- **SmartAPI ID**: edcbbf0d48afebd0d25e2d66d6596a2a
- **Registered Tools**: 6 tools for querying chemical entity data
  - `GET_chemicalid` - Get chemical by ID
  - `POST_chemical` - Batch chemical queries
  - `GET_metadata` - API metadata
  - `GET_metadatafields` - Available fields
  - `GET_query` - Query chemicals
  - `POST_query` - Batch query

## Resource Catalog

### 1. SmartAPI Manifest
```
URI: file:///smartapi/manifest.json
Name: SmartAPI Manifest
MIME Type: application/json
```

**Description**: Complete server manifest with API and tool information

**Purpose**: Provides a comprehensive overview of the MCP server configuration, including all registered APIs, their tools, and metadata.

**Structure**:
```json
{
  "server_name": "smartapi_mcp",
  "total_apis": 1,
  "total_tools": 6,
  "apis": [
    {
      "api_name": "BioThings ChEBI API",
      "api_name_normalized": "biothings_chebi_api",
      "tool_count": 6,
      "tools": [
        {
          "name": "biothings_chebi_api_GET_chemicalid",
          "original_name": "GET_chemicalid",
          "description": "Tool description..."
        }
        // ... more tools
      ]
    }
  ],
  "metadata": {
    "api_set": null,
    "smartapi_ids": ["edcbbf0d48afebd0d25e2d66d6596a2a"],
    "smartapi_exclude_ids": [],
    "smartapi_q": null
  }
}
```

**Use Cases**:
- Server introspection and discovery
- Understanding available APIs and their capabilities
- Debugging tool registration
- Client capability negotiation

---

### 2. Tools Summary
```
URI: file:///smartapi/tools-summary.json
Name: Tools Summary
MIME Type: application/json
```

**Description**: Summary of all available tools grouped by API

**Purpose**: Provides a simplified view of tools organized by their parent API, making it easier to discover functionality.

**Structure**:
```json
{
  "BioThings ChEBI API": [
    {
      "name": "biothings_chebi_api_GET_chemicalid",
      "description": "Retrieve chemical entity by ID"
    },
    {
      "name": "biothings_chebi_api_POST_chemical",
      "description": "Batch retrieve chemical entities"
    }
    // ... more tools
  ]
}
```

**Use Cases**:
- Quick tool discovery
- Generating help documentation
- Building tool selection UIs
- API capability comparison

---

### 3. Server Configuration
```
URI: file:///smartapi/configuration.json
Name: Server Configuration
MIME Type: application/json
```

**Description**: Server configuration and SmartAPI IDs

**Purpose**: Exposes the server's runtime configuration including which SmartAPIs are loaded, filters applied, and metadata about the server setup.

**Structure**:
```json
{
  "server_name": "smartapi_mcp",
  "apis": [
    {
      "name": "BioThings ChEBI API",
      "tool_count": 6
    }
  ],
  "metadata": {
    "api_set": null,
    "smartapi_ids": ["edcbbf0d48afebd0d25e2d66d6596a2a"],
    "smartapi_exclude_ids": [],
    "smartapi_q": null
  }
}
```

**Use Cases**:
- Understanding server initialization parameters
- Debugging configuration issues
- Validating SmartAPI ID loading
- Multi-API server management

---

### 4. APIs List
```
URI: file:///smartapi/apis.json
Name: APIs List
MIME Type: application/json
```

**Description**: List of all APIs included in this server with their tools

**Purpose**: Provides a detailed inventory of APIs and their associated tools, with normalized naming for tool identification.

**Structure**:
```json
[
  {
    "name": "BioThings ChEBI API",
    "normalized_name": "biothings_chebi_api",
    "tool_count": 6,
    "tools": [
      "biothings_chebi_api_GET_chemicalid",
      "biothings_chebi_api_POST_chemical",
      "biothings_chebi_api_GET_metadata",
      "biothings_chebi_api_GET_metadatafields",
      "biothings_chebi_api_GET_query",
      "biothings_chebi_api_POST_query"
    ]
  }
]
```

**Use Cases**:
- Listing available APIs
- Tool name resolution
- API-to-tool mapping
- Server capability enumeration

---

### 5. OpenAPI Specifications
```
URI: file:///smartapi/openapi-specs.json
Name: OpenAPI Specifications
MIME Type: application/json
```

**Description**: Complete OpenAPI specifications for all APIs served by this server

**Purpose**: Provides the full OpenAPI/Swagger specifications for all loaded APIs in a single consolidated resource.

**Structure**:
```json
{
  "edcbbf0d48afebd0d25e2d66d6596a2a": {
    "openapi": "3.0.0",
    "info": {
      "title": "BioThings ChEBI API",
      "version": "1.0.0",
      "description": "API for accessing ChEBI chemical entities"
    },
    "servers": [...],
    "paths": {...},
    "components": {...}
  }
}
```

**Use Cases**:
- API schema validation
- Generating API documentation
- Client code generation
- Understanding request/response formats

---

### 6. ChEBI API - OpenAPI Spec
```
URI: file:///smartapi/biothings_chebi_api/spec.json
Name: BioThings ChEBI API - OpenAPI Spec
MIME Type: application/json
```

**Description**: Complete OpenAPI specification for BioThings ChEBI API

**Purpose**: Individual OpenAPI specification for the ChEBI API, providing detailed endpoint, schema, and parameter information.

**Key Components**:
- **Endpoints**: `/chemical/{chemicalid}`, `/chemical`, `/metadata`, `/metadata/fields`, `/query`
- **Operations**: GET and POST methods for querying chemical entities
- **Schemas**: Chemical entity structure, query parameters, response formats
- **Parameters**: Field selection, filtering, pagination

**Use Cases**:
- Understanding API capabilities
- Building ChEBI-specific clients
- Query construction guidance
- Response format documentation

---

### 7. ChEBI API - Information
```
URI: file:///smartapi/biothings_chebi_api/info.json
Name: BioThings ChEBI API - Information
MIME Type: application/json
```

**Description**: Basic information about the BioThings ChEBI API

**Purpose**: Provides high-level metadata about the ChEBI API including title, description, version, and URLs.

**Structure**:
```json
{
  "smartapi_id": "edcbbf0d48afebd0d25e2d66d6596a2a",
  "title": "BioThings ChEBI API",
  "description": "Documentation for the BioThings ChEBI API",
  "version": "1.0",
  "base_url": "https://biothings.ncats.io/chebi",
  "metadata_url": "https://smart-api.info/api/metadata/edcbbf0d48afebd0d25e2d66d6596a2a"
}
```

**Use Cases**:
- Quick API identification
- Version checking
- Finding API documentation
- Base URL discovery

---

### 8. ChEBI API - Endpoints
```
URI: file:///smartapi/biothings_chebi_api/endpoints.json
Name: BioThings ChEBI API - Endpoints
MIME Type: application/json
```

**Description**: List of endpoints for the BioThings ChEBI API

**Purpose**: Provides a simplified list of all API endpoints with their HTTP methods, summaries, and descriptions.

**Structure**:
```json
[
  {
    "path": "/chemical/{chemicalid}",
    "method": "GET",
    "summary": "Retrieve chemical entity by ChEBI ID",
    "description": "Returns detailed information about a specific chemical entity identified by its ChEBI ID"
  },
  {
    "path": "/chemical",
    "method": "POST",
    "summary": "Batch retrieve chemical entities",
    "description": "Retrieve multiple chemical entities by providing a list of ChEBI IDs"
  },
  {
    "path": "/metadata",
    "method": "GET",
    "summary": "Get API metadata",
    "description": "Returns metadata about the ChEBI API including available fields and statistics"
  },
  {
    "path": "/metadata/fields",
    "method": "GET",
    "summary": "Get available fields",
    "description": "Lists all fields available for chemical entities"
  },
  {
    "path": "/query",
    "method": "GET",
    "summary": "Query chemical entities",
    "description": "Search for chemical entities using query parameters"
  },
  {
    "path": "/query",
    "method": "POST",
    "summary": "Batch query chemical entities",
    "description": "Perform multiple queries in a single request"
  }
]
```

**Use Cases**:
- API endpoint discovery
- Quick reference for available operations
- Building API exploration UIs
- Endpoint documentation

---

## Resource Implementation Details

### Code Structure

Resources are implemented in `smartapi_mcp/server.py` using the FastMCP `@server.resource()` decorator:

```python path=/Users/nacosta/Documents/smartAPI/MCPs/smartapi-mcp/smartapi_mcp/server.py start=140
@merged_mcp.resource(
    "file:///smartapi/manifest.json",
    name="SmartAPI Manifest",
    description="Complete server manifest with API and tool information",
    mime_type="application/json",
)
async def get_manifest() -> str:
    """Get the SmartAPI MCP server manifest with API and tool information."""
    manifest = {
        "server_name": merged_name,
        "total_apis": len(list_of_servers),
        "total_tools": sum(info["tool_count"] for info in api_info),
        "apis": api_info,
        "metadata": server_metadata or {},
    }
    return json.dumps(manifest, indent=2)
```

### Single API vs Merged Server Resources

**Single API Mode** (via `get_mcp_server()`):
- 3 resources specific to that API:
  - `file:///smartapi/spec.json`
  - `file:///smartapi/info.json`
  - `file:///smartapi/endpoints.json`

**Merged Server Mode** (via `merge_mcp_servers()`):
- 5 server-level resources (manifest, tools-summary, configuration, apis.json, openapi-specs.json)
- 3 resources per API (spec.json, info.json, endpoints.json) with API-specific URIs

### Dynamic Resource Generation

For merged servers with multiple APIs, resources are dynamically created using closures:

```python path=/Users/nacosta/Documents/smartAPI/MCPs/smartapi-mcp/smartapi_mcp/server.py start=237
def make_spec_resource(spec):
    @merged_mcp.resource(
        f"file:///smartapi/{api_name_for_uri}/spec.json",
        name=f"{spec.get('info', {}).get('title', 'API')} - OpenAPI Spec",
        description=f"Complete OpenAPI specification for {spec.get('info', {}).get('title', 'this API')}",
        mime_type="application/json",
    )
    async def get_spec() -> str:
        return json.dumps(spec, indent=2)
    return get_spec
```

This allows each API to have its own namespaced resources while maintaining a consistent structure.

## Resource Access Patterns

### Via MCP Protocol

Resources are accessed through the standard MCP protocol methods:

1. **List Resources**:
   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "method": "resources/list",
     "params": {}
   }
   ```

2. **Read Resource**:
   ```json
   {
     "jsonrpc": "2.0",
     "id": 2,
     "method": "resources/read",
     "params": {
       "uri": "file:///smartapi/manifest.json"
     }
   }
   ```

### Via Python (Internal)

```python
server = await get_merged_mcp_server(smartapi_id="edcbbf0d48afebd0d25e2d66d6596a2a")
resources = await server.get_resources()

for resource in resources:
    print(f"URI: {resource.uri}")
    print(f"Name: {resource.name}")
```

## Best Practices Demonstrated

### 1. Hierarchical URI Structure
The ChEBI server uses a clear hierarchical structure:
- Server-level: `file:///smartapi/manifest.json`
- API-level: `file:///smartapi/{api_name}/info.json`

### 2. Comprehensive Metadata
Each resource includes:
- Descriptive names
- Clear descriptions
- Appropriate MIME types
- Structured JSON content

### 3. Multiple Views of the Same Data
Different resources provide different perspectives:
- **Manifest**: Complete overview
- **Tools Summary**: Tool-focused view
- **Configuration**: Setup-focused view
- **APIs List**: API inventory

### 4. Self-Documentation
Resources enable the server to be self-documenting:
- OpenAPI specs provide complete API documentation
- Metadata resources explain server configuration
- Endpoint lists provide quick references

### 5. Consistent JSON Formatting
All resources return well-formatted JSON with 2-space indentation for readability.

## Testing Resources

### Using test_resources.py

```bash
cd /Users/nacosta/Documents/smartAPI/MCPs/smartapi-mcp
python test_resources.py
```

**Expected Output**:
```
Creating MCP server with single SmartAPI ID...
Server created: smartapi_mcp

✓ Found 8 resources:
  1. file:///smartapi/manifest.json
  2. file:///smartapi/tools-summary.json
  3. file:///smartapi/configuration.json
  4. file:///smartapi/apis.json
  5. file:///smartapi/openapi-specs.json
  6. file:///smartapi/biothings_chebi_api/spec.json
  7. file:///smartapi/biothings_chebi_api/info.json
  8. file:///smartapi/biothings_chebi_api/endpoints.json

✓ Resources are working!
```

### Using mcp-inspector

```bash
mcp-inspector smartapi-mcp --smartapi_id edcbbf0d48afebd0d25e2d66d6596a2a
```

In the inspector:
1. Navigate to the **Resources** tab
2. See all 8 resources listed
3. Click on any resource to view its content
4. Verify JSON structure and data

## Common Use Cases

### 1. API Discovery
An LLM client can read the **manifest** or **apis.json** resource to discover what APIs are available:

```python
# Client reads file:///smartapi/apis.json
# Discovers "BioThings ChEBI API" with 6 tools
# Can then explore further or use the tools
```

### 2. Tool Selection
Use **tools-summary.json** to help an LLM choose the right tool:

```python
# Client reads file:///smartapi/tools-summary.json
# Sees available tools with descriptions
# Selects appropriate tool based on user query
```

### 3. Query Construction
Read the **OpenAPI spec** to understand parameters:

```python
# Client reads file:///smartapi/biothings_chebi_api/spec.json
# Extracts parameter schemas for /query endpoint
# Constructs properly formatted query
```

### 4. Server Health Monitoring
Check **configuration.json** to verify server state:

```python
# Client reads file:///smartapi/configuration.json
# Verifies expected APIs are loaded
# Checks tool counts match expectations
```

## Resource Design Insights

### Why These Resources?

The ChEBI MCP server's resource design follows key principles:

1. **Layered Information**: From high-level (manifest) to detailed (OpenAPI specs)
2. **Different Audiences**: Some resources for humans (info.json), others for machines (spec.json)
3. **Efficient Discovery**: Quick summaries (tools-summary) vs complete data (manifest)
4. **Extensibility**: Per-API resources allow scaling to many APIs
5. **Standards Compliance**: Uses OpenAPI for API documentation

### Comparison to Other MCP Servers

| Feature | ChEBI Server | Typical MCP Server |
|---------|-------------|-------------------|
| Resource Count | 8 (5 server + 3 per API) | 2-5 |
| Hierarchical URIs | ✓ | Sometimes |
| OpenAPI Integration | ✓ | Rare |
| Multiple Views | ✓ | Uncommon |
| Per-API Resources | ✓ | N/A (single API) |

## Conclusion

The ChEBI MCP server demonstrates a sophisticated resource implementation that provides:

- **Comprehensive introspection** capabilities
- **Multi-level documentation** from summary to detailed specs
- **Scalable design** for single or multiple APIs
- **Standards-based** using OpenAPI specifications
- **Developer-friendly** with clear naming and structure

These resources enable MCP clients to be self-sufficient in discovering capabilities, understanding APIs, and constructing proper requests—essential for autonomous AI agents working with biomedical chemical entity data.

## Additional Information

- **GitHub Repository**: [smartapi-mcp](https://github.com/NCATS-Tangerine/smartapi-mcp)
- **ChEBI Database**: https://www.ebi.ac.uk/chebi/
- **SmartAPI Registry**: https://smart-api.info/
- **MCP Specification**: https://spec.modelcontextprotocol.io/


