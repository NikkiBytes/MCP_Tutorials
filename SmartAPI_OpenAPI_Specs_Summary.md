# SmartAPI OpenAPI Specs Summary

SmartAPI uses the AWS Labs OpenAPI MCP Server, which automatically generates prompts from OpenAPI specifications. Here's how it works:

## Key Components

### 1. OpenAPI Spec Loading (`smartapi.py`)
- Fetches specs from SmartAPI registry: `https://smart-api.info/api/metadata/{smartapi_id}`
- Loads from Biothings APIs (MyGene.info, MyVariant.info, MyChem.info, MyDisease.info, etc.)
- Validates specs before using them

### 2. Automatic Prompt Generation (`awslabs_server.py`, lines 245-258)
- Uses `MCPPromptManager` to generate MCP-compliant prompts
- Takes the OpenAPI spec, server instance, and API name
- Generates operation-specific prompts automatically
- Registers prompts as MCP resources

### 3. Tool Creation from Specs
- `FastMCPOpenAPI` converts OpenAPI paths into tools
- GET operations with query parameters become callable tools
- Custom route mappings ensure proper tool identification

### 4. MCP Resources Generated
- `smartapi/manifest.json` - Server manifest with API info
- `smartapi/tools-summary.json` - Available tools per API
- `smartapi/openapi-specs.json` - Complete OpenAPI specs
- Operation-specific prompts (via `MCPPromptManager`)

## Predefined API Sets

- **biothings_core**: MyGene, MyVariant, MyChem, MyDisease
- **biothings_test**: Core + SemmedDB
- **biothings_all**: All biothings APIs (queryable)

## How It Works

The prompts tell the LLM how to call each API endpoint, what parameters are required, and what to expect in responses—all derived directly from the OpenAPI schema. This allows language models to understand and interact with APIs without requiring manual tool definitions.
