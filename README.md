# Microsoft Mail — Laravel Package

A Laravel package for integrating a user's **Microsoft mailbox (Outlook/Exchange) via Microsoft
Graph** — read folders and messages, send/reply/forward mail with attachments, and track
conversation threads for reply detection. Built on top of an OAuth access/refresh token supplied
by your app's own Microsoft SSO login flow.

---

## Features

- ✅ List mail folders and per-folder unread counts (inbox, sent, drafts, archive, junk, deleted, starred)
- ✅ List and search messages, fetch a single message, mark read/unread, flag/unflag, move, delete
- ✅ Send mail with attachments — small attachments inline, large ones via Graph's chunked upload session
- ✅ Reply / reply-all / forward, with quoted-original handling done correctly
- ✅ Save, update, and send drafts
- ✅ Download individual attachments
- ✅ Automatic access-token refresh using the stored refresh token
- ✅ `findByFilter()` for locating messages by OData filter (e.g. matching a just-sent message, or replies by `conversationId`) — built for renewal-reminder reply tracking
- ✅ Exposes `conversationId` / `internetMessageId` on every mapped message

---

## Installation

```bash
composer require nukeflame/microsoft-mail
```

The service provider (`MicrosoftMailServiceProvider`) auto-registers `MailRepository` and
`MicrosoftMailService` as singletons via Laravel package discovery.

## Requirements

This package expects the consuming app to provide:

**1. Microsoft OAuth config** — add to `config/services.php`:

```php
'microsoft_mail' => [
    'client_id'     => env('MICROSOFT_CLIENT_ID'),
    'client_secret' => env('MICROSOFT_CLIENT_SECRET'),
    'redirect'      => env('MICROSOFT_MAIL_REDIRECT_URI'),
    'scopes'        => 'offline_access Mail.ReadWrite Mail.Send User.Read',
    'tenant'        => env('MICROSOFT_TENANT', 'common'),
],
```

**2. A `UserMailToken` Eloquent model + migration**, storing the OAuth token obtained during your
app's own Microsoft SSO login (this package reads/refreshes it, but does not perform the login
itself):

```php
Schema::create('user_mail_tokens', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->unique()->constrained()->cascadeOnDelete();
    $table->text('access_token');
    $table->text('refresh_token');
    $table->timestamp('expires_at');
    $table->text('scope')->nullable();
    $table->string('token_type')->default('Bearer');
    $table->timestamps();
});
```

```php
class UserMailToken extends Model
{
    protected $fillable = ['user_id', 'access_token', 'refresh_token', 'expires_at', 'scope', 'token_type'];
    protected $casts = ['expires_at' => 'datetime'];

    public function isExpired(): bool
    {
        return now()->gte($this->expires_at);
    }
}
```

Store a token after your Microsoft SSO callback via `MailRepository::store()`, and clear it on
logout via `MailRepository::delete()`.

---

## Usage

Resolve `Nukeflame\MicrosoftMail\MicrosoftMailService` from the container (it's a singleton):

```php
use Nukeflame\MicrosoftMail\MicrosoftMailService;

$mail = app(MicrosoftMailService::class);

// Folders & counts
$folders = $mail->getFolders($userId);
$counts  = $mail->getUnreadCounts($userId); // ['inbox' => 3, 'starred' => 1, ...]

// Listing & reading
$result  = $mail->getMessages($userId, folder: 'inbox', query: null, top: 50, skip: 0);
$message = $mail->getMessage($userId, $messageId);

// Attachments
$attachments = $mail->getAttachments($userId, $messageId);
$file        = $mail->downloadAttachment($userId, $messageId, $attachmentId);

// Sending
$mail->sendMail($userId, [
    'to'      => 'jane@example.com',
    'cc'      => 'team@example.com',
    'subject' => 'Renewal reminder',
    'body'    => "Hi Jane,\n\nJust a reminder...",
    'attachments' => [
        ['name' => 'quote.pdf', 'contentType' => 'application/pdf', 'contents' => $bytes],
    ],
]);

// Reply / forward
$mail->reply($userId, $messageId, 'Thanks, confirmed.', replyAll: false);
$mail->forward($userId, $messageId, 'someone@example.com', 'FYI');

// Drafts
$draft = $mail->saveDraft($userId, ['to' => 'a@example.com', 'subject' => 'Draft', 'body' => '...']);
$mail->updateDraft($userId, $draft['id'], [...]);
$mail->sendDraft($userId, $draft['id']);

// State changes
$mail->markRead($userId, $messageId, true);
$mail->toggleFlag($userId, $messageId);
$mail->moveMessage($userId, $messageId, 'archive');
$mail->deleteMessage($userId, $messageId);

// Locating messages by filter (e.g. renewal-reminder reply detection by conversationId)
$replies = $mail->findByFilter($userId, 'inbox', "conversationId eq '{$conversationId}'");
```

Access tokens are refreshed automatically via the stored `refresh_token` whenever
`UserMailToken::isExpired()` is true — no manual refresh handling needed.

---

## Fixes included in this fork

- **To/cc recipients** now correctly appear in `mapMessage()` output (upstream never mapped
  `toRecipients`/`ccRecipients`).
- **`downloadAttachment()` 400 error** fixed — Graph rejects `$select=contentBytes` on the base
  attachment type; this endpoint is now called without `$select`.
- **`conversationId` / `internetMessageId`** exposed on every mapped message, plus `findByFilter()`
  added, to support renewal-reminder reply detection by locating replies via `conversationId`.

## License

MIT
