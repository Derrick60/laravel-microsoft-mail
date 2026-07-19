# nukeflame/microsoft-mail

Microsoft Graph mail integration for Laravel — read/send mail, manage folders and attachments,
and track conversation replies via a connected Microsoft mailbox (OAuth token supplied by the
consuming app).

Maintained fork — includes fixes for:
- to/cc recipients missing from `mapMessage()` output
- `downloadAttachment()` 400 error (Graph rejects `$select=contentBytes` on the base attachment type)
- exposing `conversationId`/`internetMessageId` + `findByFilter()` for reply detection
