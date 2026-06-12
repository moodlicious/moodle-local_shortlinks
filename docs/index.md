# Short Links

Moodle URL shortener. Create short links that redirect to a destination URL.

## Link Types

| Type | Code length | Description |
|------|-------------|-------------|
| Short | 6 chars | Standard short link |
| Long | 12 chars | More entropy |
| Unguessable | 12 chars + 16-char base62 `?c=` param | Cannot be easily guessed or crawled |

## Pages

| Page | Description |
|------|-------------|
| [Installation](installation.md) | Requirements, setup, capabilities |
| [Usage](usage.md) | Web UI, API, creating/managing links |
| [Architecture](architecture.md) | Data flow, DB, router, events, handler |
| [Development](development.md) | JS build, CI, extending |

## Quick Start

1. Install plugin.
2. Navigate to `/local_shortlinks/`.
3. Click "Create short link" -> enter URL -> choose type -> submit.
4. Share the generated short URL.
