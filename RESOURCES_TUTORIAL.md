# MCP Resources Tutorial

This tutorial covers how to implement and use **Resources** in the Model Context Protocol (MCP).

## What are Resources?

Resources are static or dynamic data sources that servers expose to clients. They represent content that can be read and used as context, such as:

- Files and documents
- Database records
- API responses
- System information
- Live data feeds

## Resource Structure

Each resource has:

```typescript
{
  uri: string;           // Unique identifier (e.g., "file:///path/to/file")
  name: string;          // Human-readable name
  description?: string;  // Optional description
  mimeType?: string;     // Content type (e.g., "text/plain", "application/json")
}
```

## Implementing Resources

### 1. Basic Server Setup

```python path=null start=null
from mcp.server import Server
from mcp.types import Resource, TextContent

app = Server("my-resource-server")

@app.list_resources()
async def list_resources() -> list[Resource]:
    """List all available resources"""
    return [
        Resource(
            uri="config://app/settings",
            name="Application Settings",
            description="Current application configuration",
            mimeType="application/json"
        ),
        Resource(
            uri="file:///data/users.json",
            name="Users Database",
            description="User records",
            mimeType="application/json"
        )
    ]
```

### 2. Reading Resource Content

```python path=null start=null
@app.read_resource()
async def read_resource(uri: str) -> str:
    """Fetch the actual content of a resource"""
    if uri == "config://app/settings":
        return json.dumps({
            "debug": False,
            "max_connections": 100,
            "timeout": 30
        })
    
    elif uri.startswith("file://"):
        # Read from filesystem
        file_path = uri.replace("file://", "")
        with open(file_path, 'r') as f:
            return f.read()
    
    else:
        raise ValueError(f"Unknown resource: {uri}")
```

### 3. Dynamic Resources with Templates

Resources can use URI templates for dynamic content:

```python path=null start=null
@app.list_resources()
async def list_resources() -> list[Resource]:
    return [
        Resource(
            uri="user://{user_id}/profile",
            name="User Profile",
            description="Get profile for any user ID",
            mimeType="application/json"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    # Parse template URI
    match = re.match(r"user://(\d+)/profile", uri)
    if match:
        user_id = match.group(1)
        # Fetch user data
        user_data = await get_user_from_database(user_id)
        return json.dumps(user_data)
    
    raise ValueError(f"Invalid URI: {uri}")
```

## Resource Subscriptions

Clients can subscribe to resource updates:

```python path=null start=null
@app.subscribe_resource()
async def subscribe(uri: str):
    """Handle subscription to a resource"""
    # Set up monitoring/polling
    pass

@app.unsubscribe_resource()
async def unsubscribe(uri: str):
    """Handle unsubscription"""
    pass

# Notify clients of changes
async def notify_resource_changed(uri: str):
    await app.request_context.session.send_resource_updated(uri)
```

## Complete Example: File System Resources

```python path=null start=null
import os
import json
from pathlib import Path
from mcp.server import Server
from mcp.types import Resource, TextContent

app = Server("filesystem-resources")

BASE_DIR = Path("/data/documents")

@app.list_resources()
async def list_resources() -> list[Resource]:
    """List all files in the base directory"""
    resources = []
    
    for file_path in BASE_DIR.rglob("*"):
        if file_path.is_file():
            relative_path = file_path.relative_to(BASE_DIR)
            resources.append(
                Resource(
                    uri=f"file:///{relative_path}",
                    name=file_path.name,
                    description=f"File: {relative_path}",
                    mimeType=guess_mime_type(file_path)
                )
            )
    
    return resources

@app.read_resource()
async def read_resource(uri: str) -> str:
    """Read file content"""
    if not uri.startswith("file:///"):
        raise ValueError(f"Invalid URI scheme: {uri}")
    
    # Extract path and resolve
    relative_path = uri.replace("file:///", "")
    full_path = BASE_DIR / relative_path
    
    # Security check
    if not full_path.resolve().is_relative_to(BASE_DIR.resolve()):
        raise ValueError("Access denied: path outside base directory")
    
    # Read and return content
    with open(full_path, 'r', encoding='utf-8') as f:
        return f.read()

def guess_mime_type(path: Path) -> str:
    """Determine MIME type from file extension"""
    extension = path.suffix.lower()
    mime_types = {
        '.txt': 'text/plain',
        '.json': 'application/json',
        '.md': 'text/markdown',
        '.html': 'text/html',
        '.csv': 'text/csv'
    }
    return mime_types.get(extension, 'application/octet-stream')
```

## Resource URI Schemes

Common URI schemes used in MCP:

| Scheme | Purpose | Example |
|--------|---------|---------|
| `file://` | Local filesystem | `file:///home/user/doc.txt` |
| `http://` / `https://` | Web resources | `https://api.example.com/data` |
| `config://` | Configuration data | `config://app/database` |
| `db://` | Database records | `db://users/123` |
| Custom schemes | Domain-specific | `github://repo/owner/name` |

## Best Practices

### 1. Use Descriptive Names
```python path=null start=null
# Good
Resource(uri="...", name="Customer Database - Production", ...)

# Bad
Resource(uri="...", name="db1", ...)
```

### 2. Include Helpful Descriptions
```python path=null start=null
Resource(
    uri="logs://app/errors",
    name="Error Logs",
    description="Application error logs from the last 24 hours",
    mimeType="text/plain"
)
```

### 3. Set Appropriate MIME Types
Helps clients understand how to process the content:
- `text/plain` - Plain text
- `application/json` - JSON data
- `text/markdown` - Markdown documents
- `application/xml` - XML data

### 4. Implement Efficient Listing
For large resource sets, consider pagination or filtering:

```python path=null start=null
@app.list_resources()
async def list_resources(cursor: str = None, limit: int = 100) -> list[Resource]:
    # Return paginated results
    pass
```

### 5. Handle Errors Gracefully
```python path=null start=null
@app.read_resource()
async def read_resource(uri: str) -> str:
    try:
        # Attempt to read resource
        return fetch_resource_content(uri)
    except FileNotFoundError:
        raise ValueError(f"Resource not found: {uri}")
    except PermissionError:
        raise ValueError(f"Access denied: {uri}")
    except Exception as e:
        raise ValueError(f"Error reading resource: {str(e)}")
```

## Testing Resources

Use mcp-inspector to test your resources:

```bash
mcp-inspector python path/to/your/server.py
```

In the inspector:
1. Click the **Resources** tab
2. View the list of available resources
3. Click on a resource to read its content
4. Verify the content is correct and properly formatted

## Common Use Cases

### Configuration Management
Expose application settings as resources for AI assistants to reference.

### Documentation Access
Provide API docs, README files, and guides as resources.

### Database Queries
Expose database records as resources with URI templates.

### API Integration
Proxy external API responses as resources for easier consumption.

### Log Monitoring
Stream log files as resources with subscription support.

## Resources vs Tools vs Prompts

| Feature | Resources | Tools | Prompts |
|---------|-----------|-------|---------|
| Purpose | Data sources | Actions/functions | Conversation templates |
| Client Usage | Read content | Execute operations | Generate responses |
| Updates | Can subscribe | N/A | N/A |
| Examples | Files, DB records | Search, calculate | Help templates |

## Next Steps

- Implement resource subscriptions for real-time updates
- Add caching for frequently accessed resources
- Explore resource templates for dynamic content
- Integrate with external APIs as resource providers

## Additional Resources

- [MCP Specification - Resources](https://spec.modelcontextprotocol.io/specification/server/resources/)
- [Python SDK Documentation](https://github.com/modelcontextprotocol/python-sdk)
- [TypeScript SDK Documentation](https://github.com/modelcontextprotocol/typescript-sdk)
