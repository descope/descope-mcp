# FastMCP Calendar Example

This example demonstrates how to protect MCP tools with Descope authentication and use connection tokens to call external APIs (Google Calendar).

## Prerequisites

- Python 3.10 or higher
- Descope project with a [Resource](https://docs.descope.com/resources) of type MCP for this server. Set its identifier to `{MCP_SERVER_URL}/mcp` and add the `read` and `calendar.read` scopes.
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

Set the following environment variables before running. The example uses Descope's project-level issuer, so it only needs your project ID. Set `DESCOPE_BASE_URL` too if you use a custom domain or another region.

```bash
export DESCOPE_PROJECT_ID="your-project-id"
export MCP_SERVER_URL="https://your-mcp-server.com"
export GOOGLE_CALENDAR_APP_ID="google-calendar"
```

Or create a `.env` file in this directory:

```
DESCOPE_PROJECT_ID=your-project-id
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
