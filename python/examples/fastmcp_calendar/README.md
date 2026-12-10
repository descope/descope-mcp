# FastMCP Calendar Example

This example demonstrates how to protect MCP tools with Descope authentication and use connection tokens to call external APIs (Google Calendar).

## Prerequisites

- Python 3.10 or higher
- Descope project with an MCP Server configured (you’ll use its **`.well-known` URL** and **MCP Server URL**, plus your project's well-known URL)
  - See: [Descope docs — MCP Server Settings](https://docs.descope.com/agentic-identity-hub/mcp-servers/settings)
- Google Calendar API access (OAuth app configured in Descope)

## Setup

### Option 1: Using uv (Recommended)

```bash
# Install uv if you haven't already
curl -LsSf https://astral.sh/uv/install.sh | sh

# Navigate to this directory
cd examples/fastmcp_calendar

# Install dependencies
uv sync

# Run the example
uv run python fastmcp_example.py
```

### Option 2: Using pip

```bash
# Navigate to this directory
cd examples/fastmcp_calendar

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install the SDK in development mode from the root directory
cd ../..
pip install -e .
cd examples/fastmcp_calendar

# Run the example
python fastmcp_example.py
```

## Configuration

Set the following environment variables before running. The example uses two well-known URLs. `DESCOPE_MCP_WELL_KNOWN_URL` is your project's URL, which `descope-mcp` uses. `DESCOPE_MCP_SERVER_CONFIG_URL` is the URL from your MCP server's Discovery settings, which `DescopeProvider` uses.

```bash
export DESCOPE_MCP_WELL_KNOWN_URL="https://api.descope.com/your-project-id/.well-known/openid-configuration"
export DESCOPE_MCP_SERVER_CONFIG_URL="https://api.descope.com/v1/apps/agentic/your-project-id/your-mcp-server-id/.well-known/openid-configuration"
export MCP_SERVER_URL="https://your-mcp-server.com"
export GOOGLE_CALENDAR_APP_ID="google-calendar"
```

Or create a `.env` file in this directory:

```
DESCOPE_MCP_WELL_KNOWN_URL=https://api.descope.com/your-project-id/.well-known/openid-configuration
DESCOPE_MCP_SERVER_CONFIG_URL=https://api.descope.com/v1/apps/agentic/your-project-id/your-mcp-server-id/.well-known/openid-configuration
MCP_SERVER_URL=https://your-mcp-server.com
GOOGLE_CALENDAR_APP_ID=google-calendar
```

## What This Example Shows

1. **Session Validation**: Validating MCP server access tokens with audience claim checking
2. **Scope-Based Authorization**: Requiring specific scopes (e.g., `calendar.read`) for tools
3. **Connection Tokens**: Retrieving OAuth tokens for external services (Google Calendar) from Descope
4. **External API Integration**: Using connection tokens to call Google Calendar API

## Key Features

- ✅ Token validation with audience claim
- ✅ Scope-based access control
- ✅ Connection token retrieval
- ✅ Google Calendar API integration
- ✅ Error handling

## Running

```bash
python fastmcp_example.py
```

The server listens on port 8000 (set `PORT` to change it) and serves MCP at `/mcp`. Point an MCP client at `http://localhost:8000/mcp`, and it finds Descope through `/.well-known/oauth-protected-resource/mcp`.

## Example Flow

1. User authenticates and receives an MCP server access token
2. `DescopeProvider` validates the bearer token on the request, or returns a `401` that points the client to Descope
3. The tool reads the token with `get_access_token()`, and the SDK validates it and checks for required scopes
4. SDK retrieves Google Calendar OAuth token from Descope
5. Tool uses Google Calendar token to fetch calendar events

## Notes

- This example uses FastMCP’s Descope auth provider (`DescopeProvider`) so FastMCP is the auth layer for the server
- Make sure your Descope project has the Google Calendar outbound app configured
