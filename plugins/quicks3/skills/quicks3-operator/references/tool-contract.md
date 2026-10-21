# quickS3 MCP Tool Contract

Use this reference when constructing tool calls, interpreting structured results, or troubleshooting a failed quickS3 operation.

Every successful tool result carries its data twice: as `structuredContent`, and as the same JSON in a text block (the last line of the text when a usage hint precedes it). Read whichever your client provides; they are identical.

## Server

- MCP server identifier: `QuickS3`
- Transport: Streamable HTTP
- Endpoint: `https://quicks3.com/mcp`
- Authentication: Browser-based OAuth with a quickS3 access grant

The access grant delegates selected roles the user already holds. It does not expose provider credentials. Role removal, permission changes, membership changes, grant revocation, and grant expiry affect subsequent calls.

## `list_connections`

Read-only. Input:

```json
{ "includeBuckets": true }
```

`includeBuckets` is optional and defaults to `true`. Set it to `false` to omit the bucket inventories when only connection names are needed.

Structured result:

```json
{
  "connections": [
    {
      "id": "conn_...",
      "name": "Customer files",
      "provider": "r2",
      "canRead": true,
      "canWrite": false,
      "buckets": ["documents", "media"],
      "bucketsRefreshedAt": "2026-09-11T07:52:00.000Z",
      "bucketsStale": false
    },
    {
      "id": "conn_...",
      "name": "Archive",
      "provider": "wasabi",
      "canRead": true,
      "canWrite": true,
      "bucketsError": "The storage provider did not answer in time."
    }
  ]
}
```

Only connections with an effective read or write allowance somewhere are returned. Reuse the ID; later tools do not accept the display name in its place.

Each connection carries either `buckets` (same filtering as `list_buckets`) or `bucketsError`. One failing connection never fails the whole call. With `includeBuckets: false`, none of the bucket fields are present.

Bucket inventories are cached per connection for 15 minutes, so a bucket created or deleted in the last few minutes may not show yet:

- `bucketsRefreshedAt` is when the inventory was last fetched from the storage provider.
- `bucketsStale` is `false` when the inventory is within the 15 minutes or was just fetched. It is `true` when the cache had expired and the provider could not be reached, so the last known inventory is returned instead.
- `bucketsError` appears only when there is no cached inventory to fall back on and the provider failed or took longer than about 8 seconds.

Call `list_buckets` for one connection when the user expects a bucket that is missing, when `bucketsStale` is true and the exact current list matters, or to retry after `bucketsError`.

## `list_buckets`

Read-only. Input:

```json
{ "connectionId": "conn_..." }
```

Structured result:

```json
{
  "buckets": ["documents", "media"],
  "refreshedAt": "2026-09-11T08:00:00.000Z",
  "stale": false
}
```

`list_connections` already includes this list for every connection; call this tool to refresh one connection or retry one that reported `bucketsError`. It always asks the storage provider again, bypassing the 15-minute cache. `stale: true` means the provider could not be reached and the last cached inventory was returned; if there is no cached inventory, the call fails instead. Bucket names are returned as strings. Only visible buckets allowed by both the connection restriction and delegated permissions are returned. An empty array is a successful result.

## `list_objects`

Read-only. Input:

```json
{
  "connectionId": "conn_...",
  "bucket": "documents",
  "prefix": "approved/",
  "continuationToken": null,
  "limit": 100
}
```

`prefix`, `continuationToken`, and `limit` are optional. Omit `prefix` for the root. Limit defaults to 100 and cannot exceed 500.

Structured result:

```json
{
  "objects": [
    {
      "key": "approved/report.pdf",
      "kind": "object",
      "size": 18420,
      "lastModified": "2026-09-11T08:00:00.000Z"
    },
    {
      "key": "approved/archive/",
      "kind": "prefix",
      "size": 0
    }
  ],
  "continuationToken": null
}
```

quickS3 always requests provider listings with delimiter `/`, so results describe only the immediate level. It merges provider common prefixes into `objects`, removes the listed folder's own marker, filters denied keys, and can append synthetic prefix entries that lead to deeper allowed scopes.

Folder keys are full prefixes, not names relative to the requested prefix. Preserve the full key in subsequent calls. Use a trailing slash to list inside a folder.

Continuation tokens are provider-issued opaque strings. Pass a returned token back with the same connection, bucket, prefix, and limit to obtain the next page.

## `create_download_link`

Read-only with respect to storage. Input:

```json
{
  "connectionId": "conn_...",
  "bucket": "documents",
  "key": "approved/report.pdf"
}
```

The content includes a `resource_link` to the download link. Structured result:

```json
{
  "url": "https://quicks3.com/...",
  "transferId": "xfer_...",
  "expiresAt": "2026-09-11T08:05:00.000Z"
}
```

The download link is valid for five minutes and works up to five times. Each use rechecks authorization, creates a provider URL valid for about one minute, and redirects to the provider. Follow redirects. A HEAD request runs the same checks and answers 200 without counting a use. Create a new download link when the link expires or has no uses left.

Common responses when you open the download link:

- `403 forbidden`: the grant or current permissions no longer allow the object.
- `410 not_found`: the link is unknown, or its connection was deleted after the link was created.
- `410 expired_or_used`: the link expired or has no uses left.
- `410 signing_failed`: quickS3 could not create the provider URL. This failure does not count as a use.
- `404 not_found`: the link is malformed, or quickS3 hides an internal lookup failure on purpose.

## `create_share_link`

Creates public external state (not read-only). Input:

```json
{
  "connectionId": "conn_...",
  "bucket": "documents",
  "key": "approved/report.pdf",
  "expiresInSeconds": 604800
}
```

`expiresInSeconds` is optional: an integer from 300 (5 minutes) to 2592000 (30 days). The default is 86400 (24 hours). The organisation can set a shorter maximum; a longer expiry is refused with the organisation's limit in the message. The grant must allow both Read and Share on the object.

Structured result:

```json
{
  "shareUrl": "https://quicks3.com/shrt/<code>",
  "shareLinkId": "3f0c...",
  "expiresAt": "2026-09-18T08:00:00.000Z",
  "limitedByGrant": false
}
```

This is the same link the quickS3 web app's Share dialog creates. Anyone who has it can download the file, any number of times, until `expiresAt`. The expiry never goes past the access grant's expiry; `limitedByGrant` is true when it was shortened for that reason.

Each time the link is opened, quickS3 rechecks the grant it was created under and the object's Read and Share permissions, then redirects to a fresh provider URL. Revoking the grant, the grant expiring, removing a role, adding a deny, revoking the link on the Shared links page, or the organisation switching share links off disables the link. Opening a disabled link shows a "Link unavailable" page (403); an expired link shows "Link expired" (410).

## `create_upload_url`

Write operation. Input:

```json
{
  "connectionId": "conn_...",
  "bucket": "documents",
  "key": "reports/2026/q3.csv",
  "size": 18420,
  "contentType": "text/csv",
  "overwrite": false
}
```

`size` is required and must be a non-negative safe integer. `contentType` and `overwrite` are optional; overwrite defaults to false.

Structured result:

```json
{
  "url": "https://storage-provider.example/presigned-secret",
  "method": "PUT",
  "headers": {},
  "expiresAt": "2026-09-11T08:15:00.000Z",
  "maxBytes": 5368709120
}
```

The URL lasts 15 minutes. Send the bytes directly to the provider with `PUT`. Include every returned header; Azure Blob uploads currently require `x-ms-blob-type: BlockBlob`. Use a file-backed, known-length body. The URL and any provider error body may contain sensitive details and should not be repeated to the user.

With `overwrite: false`, quickS3 checks for an existing object before signing. If the provider refuses that check with 403 (for example, a write-only role), quickS3 proceeds without it, so an existing object can still be replaced. When replacement matters and the connection has `canRead: false`, tell the user the check may be skipped.

The current MCP server has no multipart tools registered. If a file exceeds `maxBytes`, report that limitation rather than attempting nonexistent tools.

## Tool errors

Tool failures set `isError: true` and include a short message. Respond according to the message without probing beyond the requested scope.

- Access denied: selected roles do not grant the operation, or the grant was revoked or expired.
- Connection does not exist: refresh connections once if the ID came from stale context; otherwise report it.
- Missing bucket or key: correct the call using user-provided or freshly listed values.
- Invalid upload size: measure the file again; do not estimate.
- Object exists: keep `overwrite: false` until the user authorizes replacement.
- Upload too large: no multipart MCP tools are currently available.
- Invalid expiry: `expiresInSeconds` must be from 300 to 2592000, or to the lower maximum the message names for this organisation; correct the value rather than retrying.
- Share links switched off: the organisation has disabled public share links. Tell the user; only an Owner or Admin can switch them back on.
- Links temporarily unavailable: server public-origin configuration is unavailable, or no unique share code could be generated; retrying the same call repeatedly is not useful.

Provider failures are intentionally summarized. Do not ask quickS3 to reveal credentials, endpoints, signatures, stack traces, or raw provider error bodies.
