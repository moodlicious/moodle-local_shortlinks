# Installation

## Requirements

- Moodle 5.2.0 (2026042000+)
- PHP 8.3+

## Install

1. Copy `local/shortlinks/` to your Moodle `local/` directory.
2. Visit Site admin > Notifications to install.

Creates table `local_shortlinks`.

## Capabilities

| Capability | Default | Description |
|------------|---------|-------------|
| `local/shortlinks:create` | Allow (user) | Can create short links |
| `local/shortlinks:delete` | Allow (user) | Can delete own links |
| `local/shortlinks:edit` | Allow (user) | (Not yet used) |
