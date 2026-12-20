# How Feedwire for Telegram handles data

[Product overview](README.md) · [Agensi buyer license notice](LICENSE.md)

Feedwire runs in the environment you choose for your agent. Its scripts have no creator-operated backend or analytics service. Your agent and its host can see the data they process. Check their retention settings before using a shared or hosted environment.

## Network access

| Step | What leaves the workspace |
| --- | --- |
| Offline demo, saved preview review and delivery reconciliation | The scripts make no network requests. |
| Collect updates | The preview script resolves the source hostnames and requests the selected public URLs over HTTPS. Each source can see the requesting IP address and the requested path and query. Keep secrets out of URLs. |
| Publish | The sending script authenticates with your bot token and sends the approved chat identifier and plain text to the Telegram Bot API over HTTPS. People with access to the destination can read the posts. |

Supply the bot token privately to the sending process only. Keep it out of prompts, configuration files and logs. You can preview updates without a bot token.

## Local records

Use a dedicated private folder outside shared storage and version control. If you manage several clients’ channels, keep their folders separate and share only the finished bulletins.

- `sources.json` holds your sources, filters and optional destination.
- `preview.json` holds the proposed messages and destination. Each preview replaces the previous one. A send moves the approved preview to `last-send.json`, replacing the previous batch.
- `history.sqlite3` stores item hashes, delivery attempts, destinations, times and message IDs. Pending or uncertain deliveries can retain message text for verification. SQLite may also create journal files.

You control how long to keep these files and any copies in backups. Check unresolved deliveries before clearing history. Losing history can lead to duplicate posts. Deleting local files leaves Telegram posts and any records retained by your agent, source sites or Agensi in place.
