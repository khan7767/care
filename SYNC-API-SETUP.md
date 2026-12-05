# Abdullah Khan Billing — Vercel Sync API (first backend stage)

This package adds authenticated PostgreSQL sync endpoints to the existing Vercel Node.js handler. It does not yet add Android SQLite or automatically wire the browser UI to sync; those are the next implementation stages.

## Environment

Set `DATABASE_URL` in Vercel → Project → Settings → Environment Variables for Production, Preview, and Development as needed. Use the Neon pooled connection string and keep it server-side. Do not place it in client JavaScript or the APK. Redeploy after adding/changing the variable.

The existing `AUTH_SECRET_JSON` configuration is still required for the existing admin login.

## Endpoints

Both endpoints require the existing `ak_admin_sess` authenticated admin cookie. Requests use same-origin credentials.

### GET `/api/sync/pull?after=0&limit=200`
Returns ordered change events after the numeric cursor. `nextCursor` is the last event ID returned. Maximum page size is 500. A consumer should apply each record only if its returned version is newer than its locally stored version. `deleted: true` means a tombstone.

### POST `/api/sync/push`
JSON body:

```json
{
  "deviceId": "stable-installation-id",
  "deviceName": "Abdullah phone",
  "records": [
    {
      "recordType": "bill",
      "recordId": "bill-unique-id",
      "baseVersion": 0,
      "operation": "upsert",
      "payload": { "billNo": "101", "items": [] }
    }
  ]
}
```

Allowed record types: `business_profile`, `quotation`, `bill`, `particulars`, `history`, `catalog`. `baseVersion` must match the cloud version (0 for a new record). Updates increment the version. Deletes use `operation: "delete"`; the server keeps a tombstone. A stale base version returns HTTP 409 with conflicts and makes no changes to the batch. Batch size is 1–100.

## Database tables

The API uses the three tables created in Neon: `sync_records`, `sync_devices`, and `sync_events`. `sync_records` must have the columns `id`, `record_type`, `record_id`, `payload`, `version`, `device_id`, `created_at`, `updated_at`, `deleted_at`; `sync_devices` must have `device_id`, `device_name`, `last_sync_at`; `sync_events` must have `id`, `record_type`, `record_id`, `version`, `device_id`, `operation`, `created_at`.

## Deploy

1. Replace the matching project files in the GitHub repository root with this ZIP contents.
2. Confirm `api/index.js` and `lib/handler.js` are at repository root under their folders.
3. Confirm `DATABASE_URL` and `AUTH_SECRET_JSON` are set in Vercel.
4. Commit and push; Vercel will install `pg` from `package.json` and deploy.
5. Test endpoints only after logging in. An unauthenticated request should return 401. A successful empty pull should return `{ "ok": true, "changes": [], "nextCursor": 0, "hasMore": false }`.

## Important next stage

The web app currently stores its working state in browser `localStorage`. The Android client still needs a local SQLite database, a stable device ID, a durable outbox, and code that calls these endpoints on reconnect. Until that stage is implemented and tested, do not assume records are synchronizing between devices.
