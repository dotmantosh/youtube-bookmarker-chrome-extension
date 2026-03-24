# YouTube Bookmarker Chrome Extension

A lightweight Chrome extension that allows you to bookmark important timestamps while watching YouTube videos and revisit them later with a single click.

## Features

- **Easy Bookmarking**: Click a button in the YouTube player to bookmark the current timestamp
- **Timestamp Tracking**: Automatically saves the video ID and timestamp for each bookmark
- **Descriptive Labels**: Each bookmark is labeled with the time it was created (e.g., "Bookmark at 12:34:56")
- **Quick Playback**: Jump to any bookmarked timestamp with a single click
- **Easy Deletion**: Remove bookmarks you no longer need
- **Local Storage Sync**: Bookmarks are saved to Chrome's sync storage and available across all your devices
- **Clean UI**: Simple, intuitive popup interface to manage bookmarks

## How It Works

### Architecture Overview

The extension is built with three main components:

1. **Background Service Worker** (`background.js`)
   - Monitors tab updates to detect YouTube video pages
   - Sends messages to the content script when a new video is loaded

2. **Content Script** (`contentScript.js`)
   - Injects into YouTube video pages
   - Adds a custom bookmark button to the player controls
   - Handles bookmark creation, playback, and deletion
   - Stores bookmarks in Chrome's sync storage

3. **Popup UI** (`popup.js`, `popup.html`, `popup.css`)
   - Displays all bookmarks for the currently playing video
   - Provides play and delete controls for each bookmark
   - Shows a message when no bookmarks exist

### Data Flow

```
User clicks bookmark button (YouTube page)
    ↓
Content Script creates bookmark with timestamp
    ↓
Bookmark saved to Chrome Storage (sync)
    ↓
User opens extension popup
    ↓
Popup queries storage and displays all bookmarks
    ↓
User clicks play → Content Script jumps to timestamp
User clicks delete → Bookmark removed from storage
```

## Installation

### From Source (Developer Mode)

1. Download or clone this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable **Developer mode** (toggle in top-right corner)
4. Click **Load unpacked**
5. Select the extension directory
6. The extension icon should appear in your Chrome toolbar

### First Use

1. Navigate to any YouTube video page
2. You should see a bookmark icon added to the YouTube player controls (left side)
3. Click the bookmark icon to create a bookmark at the current timestamp you want to bookmark
4. Click the extension icon in your toolbar to see all bookmarks and the current video included

## Usage

### Creating a Bookmark

1. While watching a YouTube video, locate the bookmark icon in the player controls (left side)
2. Click the bookmark button at the timestamp you want to save
3. A bookmark will be created with a description showing the time (e.g., "Bookmark at 5:23:12")

### Viewing Bookmarks

1. Click the **My YT Bookmarks** extension icon in your Chrome toolbar
2. A popup will appear showing all bookmarks for the current video
3. If you're not on a YouTube video page, you'll see a message: "This is not a youtube video page."

### Playing a Bookmarked Timestamp

1. In the bookmarks popup, click the **play icon** (▶️) next to any bookmark
2. The video player will jump to that timestamp instantly

### Deleting a Bookmark

1. In the bookmarks popup, click the **delete icon** (🗑️) next to the bookmark you want to remove
2. The bookmark will be deleted from storage

## Project Structure

```
youtube-bookmarker-finished-code/
├── manifest.json           # Chrome extension configuration
├── background.js           # Service worker for tab monitoring
├── contentScript.js        # Content script for YouTube pages
├── popup.html              # Popup UI markup
├── popup.css               # Popup styling
├── popup.js                # Popup functionality
├── utils.js                # Utility functions
├── assets/                 # Extension icons and images
│   ├── ext-icon.png       # Extension toolbar icon
│   ├── bookmark.png       # Bookmark button icon
│   ├── play.png           # Play button icon
│   └── delete.png         # Delete button icon
└── README.md              # This file
```

## Technical Details

### Permissions

- **storage**: Access to Chrome's sync storage for saving/retrieving bookmarks
- **tabs**: Permission to query active tabs and send messages
- **host_permissions**: Access to YouTube domains (https://_.youtube.com/_)

### Storage Format

Bookmarks are stored as JSON in Chrome's sync storage with the video ID as the key:

```json
{
  "dQw4w9WgXcQ": [
    {
      "time": 123.456,
      "desc": "Bookmark at 0:02:03"
    },
    {
      "time": 456.789,
      "desc": "Bookmark at 0:07:36"
    }
  ]
}
```

### Message Passing

The extension uses Chrome's message passing API for communication:

- **NEW**: Sent when a new YouTube video is loaded

  ```javascript
  { type: "NEW", videoId: "dQw4w9WgXcQ" }
  ```

- **PLAY**: Sent to seek to a specific timestamp

  ```javascript
  { type: "PLAY", value: 123.456 }
  ```

- **DELETE**: Sent to delete a bookmark
  ```javascript
  { type: "DELETE", value: 123.456 }
  ```

### Browser Compatibility

- **Chrome**: Version 88+ (supports Manifest V3)
- **Edge**: Version 88+ (Chromium-based)
- Other Chromium-based browsers may also work

## Limitations

- Bookmarks are only stored for the current Google account (Chrome sync)
- Extension only works on official YouTube video pages (youtube.com/watch)
- Bookmarks are stored per video ID (video URL parameter `v`)
- Requires active internet connection for sync storage

## Future Enhancement Ideas

- ✅ Custom bookmark labels/notes
- ✅ Export bookmarks as JSON or CSV
- ✅ Bookmark sharing between users
- ✅ Categories or playlists for bookmarks
- ✅ Keyboard shortcuts
- ✅ Search functionality for bookmarks
- ✅ Dark mode support

## Troubleshooting

### Bookmarks not showing up

- Ensure you're on an actual YouTube video page (youtube.com/watch?v=...)
- Check that the extension has storage permissions
- Try refreshing the YouTube page

### Bookmark button not visible on YouTube

- Reload the YouTube page
- Check that the extension is enabled in chrome://extensions/
- Ensure you're using a compatible Chrome version

### Bookmarks not syncing across devices

- Verify you're signed into Chrome with the same Google account
- Check that Chrome sync is enabled in Settings → Sync and Google services
- Wait a few moments for sync to complete

## Development

### File Descriptions

**background.js**

- Monitors when tabs are updated
- Detects YouTube video pages and sends a NEW message to content script
- Runs as a service worker (background)

**contentScript.js**

- Runs on every YouTube page
- Creates and injects the bookmark button into the player controls
- Handles all bookmark operations (create, play, delete)
- Manages storage communication

**popup.js**

- Handles all popup UI interactions
- Queries the active tab and retrieves bookmarks from storage
- Creates bookmark elements dynamically
- Manages play and delete event handlers

**utils.js**

- Contains reusable utility functions
- `getActiveTabURL()`: Gets the current active tab information

### Modifying the Extension

1. Make changes to the source files
2. Go to `chrome://extensions/`
3. Click the **reload icon** on the extension card
4. Test the changes

## License

This project is provided as-is for educational and personal use.

## Support

If you encounter issues or have suggestions for improvement, please check the troubleshooting section above or refer to the Chrome extension documentation at https://developer.chrome.com/docs/extensions/

---

**Made with ❤️ for better YouTube viewing experience**
