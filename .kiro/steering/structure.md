# Project Structure

## Root Directory

- `bot/` - Main application code
- `web/` - Web server for torrent file selection UI
- `qBittorrent/config/` - qBittorrent configuration
- `config_sample.env` - Environment configuration template
- `requirements.txt` - Python dependencies
- `Dockerfile` - Container build instructions
- `docker-compose.yml` - Multi-container orchestration
- `start.sh` - Entry point script (runs update.py then bot)

## Bot Package (`bot/`)

### Entry Points
- `__init__.py` - Configuration loading, client initialization, global state
- `__main__.py` - Bot startup, command handlers registration, main event loop
- `version.py` - Version information

### Helper Modules (`bot/helper/`)

#### `ext_utils/` - External utilities
- `bot_utils.py` - General bot utilities (time formatting, stats, commands)
- `db_handler.py` - MongoDB database operations
- `fs_utils.py` - File system operations and cleanup
- `task_manager.py` - Task queueing and management
- `telegraph_helper.py` - Telegraph page generation
- `shortners.py` - URL shortener integration
- `bulk_links.py` - Bulk link processing
- `leech_utils.py` - Telegram upload utilities
- `help_messages.py` - Help text and documentation
- `exceptions.py` - Custom exception classes

#### `listeners/` - Event listeners for download engines
- `aria2_listener.py` - Aria2c download events
- `qbit_listener.py` - qBittorrent torrent events
- `direct_listener.py` - Direct download events
- `tasks_listener.py` - Generic task lifecycle events

#### `mirror_utils/` - Core mirroring functionality

**`download_utils/`** - Download implementations
- `aria2_download.py`, `qbit_download.py` - Torrent downloaders
- `direct_downloader.py`, `direct_link_generator.py` - Direct link handling
- `gd_download.py` - Google Drive downloads
- `mega_download.py` - Mega.nz downloads
- `telegram_download.py` - Telegram file downloads
- `yt_dlp_download.py` - YouTube/media downloads
- `rclone_download.py` - RClone downloads

**`upload_utils/`** - Upload implementations
- `gdriveTools.py` - Google Drive API operations
- `pyrogramEngine.py` - Telegram uploads via Pyrogram
- `ddlEngine.py` - DDL service uploads
- `ddlserver/` - Individual DDL service implementations (gofile, streamtape)

**`status_utils/`** - Status tracking for each operation type
- Individual status classes for each download/upload/processing type
- `queue_status.py` - Queued task status

**`rclone_utils/`** - RClone operations
- `transfer.py` - Upload/download via rclone
- `list.py` - Remote file listing
- `serve.py` - RClone serve functionality

#### `telegram_helper/` - Telegram-specific utilities
- `bot_commands.py` - Command definitions
- `message_utils.py` - Message sending/editing utilities
- `button_build.py` - Inline keyboard builders
- `filters.py` - Custom Pyrogram filters (auth, sudo, blacklist)

#### `themes/` - UI themes
- `wzml_minimal.py` - Minimal theme implementation
- Theme system for customizable bot messages

### Modules (`bot/modules/`)

Command implementations (one file per feature):
- `mirror_leech.py` - Main mirror/leech commands
- `clone.py` - Google Drive cloning
- `ytdlp.py` - YouTube download commands
- `status.py` - Status display
- `cancel_mirror.py` - Task cancellation
- `torrent_search.py`, `torrent_select.py` - Torrent search and file selection
- `gd_list.py`, `gd_count.py`, `gd_delete.py`, `gd_clean.py` - Google Drive operations
- `rss.py` - RSS feed management
- `authorize.py` - User authorization
- `bot_settings.py`, `users_settings.py` - Settings management
- `shell.py`, `eval.py` - Admin commands
- `images.py`, `imdb.py`, `anilist.py`, `mediainfo.py`, `mydramalist.py` - Media info
- `broadcast.py`, `save_msg.py` - Messaging features
- `speedtest.py` - Network speed testing
- `gen_pyro_sess.py` - Session string generation
- `category_select.py` - Drive category selection

## Coding Conventions

- Async/await pattern throughout
- Global state in `bot/__init__.py` (config_dict, user_data, download_dict, etc.)
- Locks for thread-safe operations (download_dict_lock, status_reply_dict_lock, etc.)
- Decorators: `@new_task` for async task wrapping
- Custom filters for authorization checks
- Environment-based configuration with fallback defaults
