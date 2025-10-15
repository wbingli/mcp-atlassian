# Local Build & Development Guide

This guide explains how to build and use a local Docker image after making code changes.

## Step 1: Build the Local Docker Image

Navigate to the repository directory and build the image:

```bash
cd /Users/wenbing.li/repos/mcp-atlassian

# Build the image with a local tag
docker build -t mcp-atlassian:local .
```

**Expected output:**
```
[+] Building 150.2s (15/15) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 1.23kB
 => [internal] load .dockerignore
 => [internal] load metadata for ghcr.io/astral-sh/uv:python3.10-alpine
 ...
 => => naming to docker.io/library/mcp-atlassian:local
```

**Build time:** Typically 2-5 minutes on first build. Subsequent builds are faster due to Docker caching.

## Step 2: Verify the Image

Check that your image was built successfully:

```bash
docker images | grep mcp-atlassian
```

You should see:
```
mcp-atlassian    local    abc123def456    2 minutes ago    150MB
```

## Step 3: Test the Local Image

Test your local image to ensure it works:

```bash
# Test with environment variables
docker run --rm -i \
  -e JIRA_URL="https://jira.mycompany.com" \
  -e JIRA_COOKIES_COMMAND="cookies get jira.mycompany.com" \
  mcp-atlassian:local \
  --help
```

This should display the help message, confirming the image works.

## Step 4: Configure Your MCP Client

### For Claude Desktop / Cursor

Edit your MCP configuration file:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

### Configuration with Cookie Authentication

```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e", "JIRA_URL",
        "-e", "JIRA_COOKIES_COMMAND",
        "-e", "CONFLUENCE_URL",
        "-e", "CONFLUENCE_COOKIES_COMMAND",
        "mcp-atlassian:local"
      ],
      "env": {
        "JIRA_URL": "https://jira.mycompany.com",
        "JIRA_COOKIES_COMMAND": "cookies get jira.mycompany.com",
        "CONFLUENCE_URL": "https://confluence.mycompany.com",
        "CONFLUENCE_COOKIES_COMMAND": "cookies get confluence.mycompany.com"
      }
    }
  }
}
```

**Key Points:**
1. Change the image name from `ghcr.io/sooperset/mcp-atlassian:latest` to `mcp-atlassian:local`
2. All other configuration remains the same
3. Your cookies command will be executed each time the client initializes

### Alternative: Using Direct Cookie Values

```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e", "JIRA_URL",
        "-e", "JIRA_COOKIE_VALUE",
        "mcp-atlassian:local"
      ],
      "env": {
        "JIRA_URL": "https://jira.mycompany.com",
        "JIRA_COOKIE_VALUE": "JSESSIONID=abc123; Path=/; Secure"
      }
    }
  }
}
```

## Step 5: Restart Your MCP Client

After updating the configuration:

1. **Claude Desktop**: Quit and restart the application
2. **Cursor**: Reload the window or restart Cursor
3. Check the MCP logs to confirm the server started successfully

### Viewing Logs

**macOS:**
```bash
tail -f ~/Library/Logs/Claude/mcp*.log
```

**Windows:**
```powershell
type %APPDATA%\Claude\logs\mcp*.log
```

Look for lines indicating cookie authentication:
```
INFO Initializing Jira client with Cookie auth
DEBUG Cookies configured: 2 cookie(s)
```

## Step 6: Test the Connection

In your AI assistant, try a simple query:
```
"Search for issue KATANA-158 in Jira"
```

If successful, you should see the issue details.

## Troubleshooting

### Build Fails

**Error: "failed to solve: executor failed running..."**
- Make sure Docker is running
- Try cleaning Docker cache: `docker system prune -a`
- Check disk space: `df -h`

### Image Not Found

**Error: "Unable to find image 'mcp-atlassian:local'"**
- Verify the image exists: `docker images | grep mcp-atlassian`
- Rebuild the image if needed

### Cookie Command Fails

**Error: "Failed to get cookies: Command 'cookies get...' not found"**
- Ensure the `cookies` command is in your PATH
- Test manually: `cookies get jira.mycompany.com`
- Consider using `COOKIE_VALUE` instead of `COOKIES_COMMAND`

### Authentication Fails

**Error: "Authentication validation failed"**
- Test your cookies manually with curl:
  ```bash
  curl -H "Cookie: $(cookies get jira.mycompany.com)" \
    "https://jira.mycompany.com/rest/api/2/myself"
  ```
- Ensure cookies haven't expired
- Check that your URL is correct

## Rebuilding After Code Changes

Whenever you make code changes:

```bash
# Rebuild the image (same command)
docker build -t mcp-atlassian:local .

# Restart your MCP client
# The new image will be used automatically
```

## Switching Back to Official Image

To switch back to the official published image:

1. Open your MCP configuration
2. Change `mcp-atlassian:local` back to `ghcr.io/sooperset/mcp-atlassian:latest`
3. Restart your MCP client

## Environment Variables Reference

### Cookie Authentication
- `JIRA_COOKIES_COMMAND` - Command to execute for Jira cookies
- `JIRA_COOKIE_VALUE` - Direct cookie string for Jira
- `CONFLUENCE_COOKIES_COMMAND` - Command to execute for Confluence cookies
- `CONFLUENCE_COOKIE_VALUE` - Direct cookie string for Confluence

### Other Common Variables
- `JIRA_URL` - Your Jira instance URL
- `CONFLUENCE_URL` - Your Confluence instance URL
- `JIRA_SSL_VERIFY` - Set to "false" for self-signed certs
- `CONFLUENCE_SSL_VERIFY` - Set to "false" for self-signed certs
- `MCP_VERBOSE` - Set to "true" for detailed logging
- `MCP_VERY_VERBOSE` - Set to "true" for debug logging

For a complete list, see [.env.example](/.env.example).

## Additional Resources

- [README.md](README.md) - Main documentation
- [.env.example](.env.example) - All configuration options
- [CONTRIBUTING.md](CONTRIBUTING.md) - Development guidelines
