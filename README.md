# NotFair for Cursor

NotFair connects Cursor to live advertising, analytics, search, and CRM data through one hosted Model Context Protocol server.

Use NotFair to audit performance, diagnose wasted spend, optimize campaigns, create or update ads, and upload or update image and video assets across supported advertising platforms. Write operations remain subject to Cursor's approval controls and the permissions of the accounts connected to NotFair.

## Supported platforms

- Google Ads
- Meta Ads
- X Ads
- LinkedIn Ads
- Google Search Console
- Google Analytics 4
- GoHighLevel

## Install

Install **NotFair** from the Cursor Marketplace. Cursor connects to the canonical hosted MCP endpoint and opens NotFair's OAuth flow when authentication is required.

The plugin contains no API keys or user credentials. Each user signs in to NotFair and authorizes access to their own workspace and connected platforms.

## MCP configuration

The marketplace plugin installs this configuration:

```json
{
  "mcpServers": {
    "notfair": {
      "url": "https://notfair.co/api/mcp/notfair"
    }
  }
}
```

The same endpoint can be configured manually in Cursor's `mcp.json` if needed.

## Links

- [NotFair](https://notfair.co)
- [MCP overview](https://notfair.co/mcp)
- [Privacy policy](https://notfair.co/privacy)
- [Terms of service](https://notfair.co/terms)
