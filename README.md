# Note Reader Plugin

## Purpose

Transform your notes (or articles via Obsidian Web Clipper) into an immersive audio experience with advanced text-to-speech technology. Enjoy high-quality customizable voices, real-time word highlighting, and convenient controls. Supports both online and on-device TTS for most devices.

## Table of Contents

- [Purpose](#purpose)
- [Features](#features)
- [Installation](#how-to-install-the-plugin)
- [Usage](#usage)
- [Settings](#settings)
- [Commands](#commands)
- [Data security](#data-security)
- [Support and Contributing](#support-and-contributing)

## Features

### Reader

- **Text-to-Speech**: Read Obsidian notes aloud using high-quality voices with online (Azure Cognitive Services) or local (Web Speech API) TTS providers.
- **Reader Modes**: Enhanced mode with highlighting and progress tracking, plus Lite mode for audio-focused reading.
- **Media Key Support**: Use keyboard media keys for playback control.
- **Resume Position**: Automatically remember and resume reading position (if enabled).
- **Jump to Position**: Hover over any line in the editor while reading to reveal a play icon; click it to start reading from that exact line.

### Text Processing

- **Content Filtering**: Skip frontmatter, code blocks, tables, headers, inline code, tags, URLs, images, emojis, highlights, asterisks, underscores, and more.
- **Phrase Filtering**: Skip lines with custom phrases or stop on specific phrases.
- **File Name Announcement**: Optionally announce file name before content.

### Highlighting (enhanced mode only)

- **Word Highlighting**: Real-time highlighting of spoken words. Works in both Edit and Reading views. Research shows word-by-word highlighting improves [reading comprehension](https://pmc.ncbi.nlm.nih.gov/articles/PMC7959096/).
- **Guided Scrolling**: Auto-scroll to keep highlights visible and prevent editing during reading.
- **Highlight Themes**: Customizable visual themes for highlighting.

![Note Reader Demo](readme-img/note-reader-demo.gif)

## How to install the plugin

1. **Community Plugins Store**: Open Obsidian, go to Settings → Community plugins → Browse, and search for "Note Reader". If available, select Install and then Enable. (Note: Plugin approval is taking several months, so if not found, use manual installation below.)
2. **Manual Installation**: Download the plugin files (`main.js`, `manifest.json`, `styles.css`) from the plugin's GitHub repository. Create a new folder in your Obsidian vault's plugins directory (e.g., `.obsidian/plugins/note-reader`). Place the downloaded files in this folder, then enable the plugin in Settings → Community plugins.

## Usage

To use Note Reader:

1. Open the note you want to listen to in Obsidian.

2. Activate the "Read note from top" command using one of these methods:
    - Press the assigned hotkey (if you've set one).
    - Click the ribbon icon.
    - Use the Command Palette and search for "Read note from top".

3. The reader controls will appear at the top of the current pane, showing a loading spinner while preparing the audio.

4. Use the controls to manage Note Reader:
    - **Play/Pause**: Toggle between reading and pausing the audio.
    - **Rewind**: Jump back 10 seconds.
    - **Settings**: Access the plugin settings.
    - **Close**: Stop reading and hide the reader interface.

5. If you switch to a different note while reading, use the "Reload active note" command to restart reading from the beginning of the active note.

To assign a hotkey: Go to Settings → Hotkeys, search for "note reader", and assign a key combination to the "Read note from top" command.

## Settings

The plugin provides comprehensive settings accessible through Obsidian's settings panel.

### Basic Settings

- **Show ribbon icon**: Toggle to display the plugin's icon in the ribbon for quick access.
- **Reader mode**: Choose between Enhanced (visual progress with highlighting) or Lite (audio focused).
- **Hotkey configuration**: Button to switch to the hotkey settings screen to assign shortcuts.

### Content Filters

Toggle various filters to exclude content from being read:

- Ignore YAML frontmatter
- Ignore fenced code blocks
- Ignore inline code backticks
- Ignore blockquotes
- Ignore tags
- Ignore Markdown header syntax
- Ignore markdown tables
- Ignore highlight markers
- Ignore image embeds and attachments
- Ignore lines which look like links
- Ignore emojis
- Ignore asterisks
- Ignore backslash escapes
- Ignore underscores
- Ignore footnote references (e.g. `[^1]`)

Additionally, enable phrase line filtering to ignore lines containing specific phrases, and prefix line filtering to skip lines that start with a specific prefix.

### Text-to-Speech

- **Provider**: Choose Online (Azure Cognitive Services) or Local (browser's Web Speech API).
- **Voice**: Choose from available voices, grouped by locale with easy filtering by language and region.
- **Pitch**: -50 to +50 Hz
- **Speed**: 0.5x to 2.0x

### Audio File Generation

- **Storage location**: Choose where generated audio files are saved (Vault folder, Same folder as current file, Subfolder under current folder, or Specified folder).
- **Subfolder name**: Name for the subfolder when using subfolder storage option.

### Word Highlighting (Enhanced Mode Only)

- **Enable word highlighting**: Highlight words as they are spoken.
- **Locked scrolling**: Auto-scroll with highlighting and disable user interaction.
- **Scroll to highlight position on pause**: When paused, automatically scroll to the current highlight position.
- **Highlight theme**: Select a visual theme for highlighting.
- **Custom themes**: Create and manage your own highlight themes.

### Reading Behavior

- **Read file name before document**: Announce the file name before content.
- **Persist reading position**: Save and restore reading position in note frontmatter.
- **Rewind persisted positions**: Rewind slightly to provide context when resuming reading.
- **Always start from beginning when note is modified**: Skip the prompt when opening a note that has been modified since it was read.
- **When re-triggering read command** (Enhanced Mode Only): Choose what happens when you use the 'read note' command again while reading - pause/play, stop/start, or reload from beginning.
- **When re-triggering read command with a new note** (Enhanced Mode Only): Choose what happens when 'read note' is used on a different note while already reading.

### Reading Completion Behavior

- **Play chime**: Play a sound when reading finishes.
- **Automatically close player**: Close the reader UI on completion.
- **Stop reading phrase**: Stop reading when a specific phrase is found on its own line.

### Troubleshooting

- **Target buffer ahead**: How much audio to prepare in advance, in seconds. Defaults to 180 seconds (360 seconds in Lite mode); synthesis resumes when the buffer drains to 30 seconds. Higher values reduce interruptions but use more memory.
- **Read active note on load**: Automatically start reading on plugin load.
- **Enable debug logging**: Verbose logging for debugging.
- **Route desktop TTS through proxy**: Send online TTS requests through the Worker proxy instead of connecting directly to Microsoft. Mobile routing is unchanged.
- **Show estimated reading time**: Display estimated time to read to the right of the progress bar.

### Statistics

#### Statistics storage modes
- **Sync across devices (plugin storage):** Stores counters in the plugin's settings so they will be included when you sync your vault (e.g., via Obsidian Sync or other vault-syncing solutions).
- **Local device only (browser storage):** Stores counters in the browser/localStorage for the current device only; these values are not synced across devices.

## Commands

The plugin provides the following commands accessible via the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`), hotkeys, or the ribbon icon:

### Core Reading Commands

- **Read note from top**: Reads the document from the beginning. If text is selected, reads only the selected portion (from the start of the selection to the cursor/selection end). Otherwise, reads the entire note from the top (or from the persisted position if enabled).
  - **Start reading from cursor**: Begins reading from the current cursor position in the active note.
  - **Read from selected text**: Reads only the currently selected text. Only available when text is selected.
- **Read all notes in folder**: When Note Navigator is loaded, starts with the active Markdown note and continues in the Navigator sort order through the other Markdown notes in that same folder. Stops at the last note.
- **Reload active note**: Reloads and restarts reading of the currently active note from the beginning.

### Playback Control Commands

- **Toggle (pause or play)**: Pauses if currently playing, or resumes if paused.
- **Rewind 10 seconds**: Moves the playback position back by 10 seconds.
- **Stop and close**: Stops playback and closes the reader controls panel.

### Audio File Generation Commands

- **Generate audio file for current note**: Creates an audio file (MP3) for the currently active note. Requires online TTS provider.
- **Generate audio files for folder**: Opens a folder picker to select a folder and generates audio files for all markdown notes within it. Requires online TTS provider.

### Command Availability

> **Reference:** Reading commands require an active markdown or text file to be open. **Read all notes in folder** also requires Note Navigator to be loaded. Playback controls are only available while actively reading. Audio file generation requires the online TTS provider (see [TTS Provider](#text-to-speech) in Settings).

### Hotkey Configuration

To assign custom hotkeys:

1. Go to **Settings** → **Hotkeys**
2. Search for "note reader" to see all available commands
3. Click the hotkey field and press your desired key combination

> **Note:** Not all commands may be available depending on the current state (e.g., playback controls are disabled when not reading).

## Data Security

The TTS system has two modes:

- **Local mode**: Uses the browser's Web Speech API (speechSynthesis) for client-side TTS, processing everything locally without sending data to external servers. This API may not be available on all platforms, including some Android devices.
- **Online mode**: Sends text and tokens over a secure WebSocket connection to Microsoft's servers for processing.

**Voice Selection Dialog**: When using the voice selection dialog, country flags may be loaded from the network to display alongside voice options. If you prefer to avoid loading flags from the network, you can skip using the voice selection dialog and instead configure voices directly.

## Support and Contributing

For support, please check the [GitHub repository](https://github.com/mudnug/note-reader) for issues and discussions.

If you find the plugin useful, you can [support the developer](https://buymeacoffee.com/softwarefriend) from the links at the bottom of the plugin settings.