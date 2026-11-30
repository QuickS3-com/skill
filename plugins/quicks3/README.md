# quickS3

Lets Claude browse, transfer, and share files in your object storage through [quickS3](https://quicks3.com). Claude acts only with the quickS3 roles you delegate during OAuth consent, and it never sees your storage credentials.

Supported providers: AWS S3, Google Cloud Storage, Azure Blob Storage, Cloudflare R2, Backblaze B2, Wasabi, DigitalOcean Spaces, MinIO, and other S3-compatible services.

## What you can ask

- "List the folders I can access in quickS3."
- "Show me the files in the reports folder of the documents bucket."
- "Download the Q3 report and summarize it."
- "Upload this build to the releases folder without overwriting anything."
- "Create a share link for the NDA that lasts 7 days."

## What the plugin contains

- A reference to the quickS3 hosted MCP server at `https://quicks3.com/mcp` (Streamable HTTP with OAuth). The server is run by quickS3; its source is not part of this plugin.
- The `quicks3-operator` skill, which teaches Claude to list narrowly, download through short-lived links, share files only when asked, and upload without overwriting by default.

The plugin has no hooks, no scripts, and no local executables, and it installs no packages.

## What it sends and fetches

- Tool calls go to `https://quicks3.com/mcp`. They carry connection IDs, bucket names, folder prefixes, object keys, and, for uploads, the file size and content type.
- When you ask for a download, Claude follows a short-lived quickS3 link that redirects to a signed URL at your storage provider, and the file is fetched from there.
- When you ask for an upload, Claude sends the file with an HTTP `PUT` directly to a signed URL at your storage provider.
- When you ask to share a file, quickS3 creates a public link that anyone holding it can use until it expires.

File bytes move directly between Claude and your storage provider. Only listings and metadata pass through the MCP server. Every request, sign-in, grant, and link open is recorded in the quickS3 audit log.

## Requirements

- A quickS3 organization with at least one storage connection. New to quickS3? [Start a free 14-day trial](https://quicks3.com).
- A quickS3 role that gives you access to the buckets or folders Claude should use.

## Install

In Claude Code, run:

```
/plugin marketplace add QuickS3-com/skill
/plugin install quicks3@quicks3
```

## Sign in

After installing, connect the `QuickS3` server and sign in. quickS3 opens a consent page where you choose the roles to delegate and how long the access lasts (30, 60, or 90 days). You can revoke the grant at any time from that page or from **AI agents** in quickS3.

## Tools

| Tool | Effect |
| --- | --- |
| `list_connections` | Storage connections the grant can see, with their buckets |
| `list_buckets` | Refreshes the visible buckets of one connection |
| `list_objects` | One folder level, paginated |
| `create_download_link` | Download link, valid 5 minutes, up to 5 uses |
| `create_share_link` | Public share link for someone else, valid 5 minutes to 30 days (default 24 hours). Needs Read and Share. |
| `create_upload_url` | Presigned `PUT` URL, valid 15 minutes, no overwrite by default |

See [tool-contract.md](skills/quicks3-operator/references/tool-contract.md) for schemas and errors.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| quickS3 tools are missing | Reconnect the `QuickS3` server and sign in again. |
| "Access denied" | The roles you delegated don't cover that connection, bucket, or folder, or the grant was revoked or expired. Update or renew the grant in quickS3. |
| Upload refused because the object exists | Claude doesn't overwrite by default. Tell it explicitly to replace the file. |
| Upload too large | The MCP server supports single uploads only (no multipart yet). Use the quickS3 web app for very large files. |
| Download link fails | Links last 5 minutes and work up to 5 times. Ask Claude to create a new one. |
| Share link shows "Link unavailable" | The link was revoked, the grant it was created under was revoked or expired, Read or Share was removed, or the organization switched share links off. |

## Learn more

- [Setup guide](https://quicks3.com/s3-mcp-server/)
- [Security model](https://quicks3.com/docs/security/model/)
- [Privacy policy](https://quicks3.com/privacy/)
- [Source repository](https://github.com/QuickS3-com/skill)
