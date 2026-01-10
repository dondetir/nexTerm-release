# nexTerm

<div align="center">

**Your Modern Terminal Companion**

A powerful terminal emulator with comprehensive protocol support, beautiful themes, and professional session management. *macOS and Linux support coming soon!*

[Download](https://github.com/dondetir/nexTerm-release/releases) • [Features](#features) • [Installation](#installation) • [Getting Started](#getting-started) • [Support](#support)

---

</div>

## Why nexTerm?

nexTerm combines the reliability of classic terminal emulators with modern UI/UX design. Whether you're managing remote servers via SSH, debugging embedded systems over serial, or working with legacy Telnet infrastructure, nexTerm provides a unified, intuitive interface for all your terminal needs.

**Currently available for Windows 10/11**, with macOS and Linux versions in active development.

**Quick Highlights:**
- 🌐 **Multi-Protocol**: SSH, Telnet, Local Terminals, Serial (RS-232)
- 🎨 **Beautiful Themes**: 2 built-in themes with full RGB color customization
- 📁 **Session Management**: Organize connections in folders, import/export profiles
- ⚡ **Modern Terminal**: Full xterm/VT100 emulation with 256-color and TrueColor support
- 🔒 **Enterprise Security**: SSH host key verification, multiple authentication methods
- 🚀 **Performance**: Efficient rendering with glyph caching and double-buffering

---

## Features

### 🌍 Protocol Support

#### SSH (Secure Shell)
- **Full SSH2 implementation** powered by libssh2
- **4 Authentication Methods**: Password, Public Key, Keyboard-Interactive, SSH Agent
- **Host Key Verification**: PuTTY-compatible known_hosts with SHA256 fingerprints
- **Connection Management**: Configurable keepalive, timeouts, and port settings
- **Metrics Tracking**: Monitor bandwidth, latency, and connection health

#### Telnet
- **RFC 854 Compliant**: Full IAC protocol parsing with 5-state negotiation
- **Window Size Negotiation** (NAWS)
- **Terminal Type Negotiation**
- **Binary Mode Support**

#### Local Terminals (Windows)
- **Windows ConPTY** (Windows 10+):
  - Native pseudo-console support
  - Smart shell detection: pwsh.exe → PowerShell → cmd.exe
  - Full environment variable inheritance
  - Default 80x24 terminal size with dynamic resizing
- **Coming Soon**: Unix/Linux POSIX PTY, macOS support

#### Serial (RS-232)
- **Configurable Parameters**: Baud rate, data bits, stop bits, parity
- **Flow Control**: None, Hardware (RTS/CTS), Software (XON/XOFF)
- **Local Echo & Line Endings**

---

### 🖥️ Terminal Emulation

- **VT100/VT220/xterm Compatible**: Industry-standard escape sequence support
- **Advanced Features**:
  - 14 cursor movement operations
  - Scroll regions with DECSTBM
  - Line drawing character set (VT100 graphics)
  - Bracketed paste mode
  - Cursor save/restore
  - Mouse tracking (SGR format)

- **Rich Color Support**:
  - Standard 16 ANSI colors
  - Extended 256-color palette
  - **TrueColor (24-bit RGB)** via `ESC[38;2;R;G;Bm`
  - Per-theme ANSI color customization

- **Text Attributes**:
  - Bold, Dim, Italic, Underline, Strikethrough
  - Blink, Inverse, Hidden
  - Combining diacritics support
  - Double-width characters (CJK support)

---

### 🎨 Customization & Themes

- **2 Built-in Themes** with instant preview:
  - **Bold & Gold** (default dark theme) - Rich black background with warm cream text and classic gold accents
  - **Warm Light** (light theme) - Warm off-white background with dark brown text and gold accents

- **Full RGB Color Control**:
  - Primary/Secondary/Accent color pickers with hex input
  - 16 ANSI color palette customization per theme (colors 0-15)
  - Real-time preview and color swatches
  - Supports full xterm-256 color palette (256 colors) and TrueColor (24-bit RGB)

- **Typography**:
  - Monospace font selection
  - Adjustable font size (6-72pt)

- **Zoom Support**: Ctrl+Plus/Minus/0 for easy text scaling across all terminals

---

### 📂 Session Management

- **Profile System**:
  - Create, edit, duplicate, and organize unlimited connection profiles
  - Last-used timestamp tracking
  - Import/Export profiles (JSON format)
  - Support for up to 100 concurrent sessions

- **Folder Organization**:
  - Hierarchical folder structure
  - Drag-and-drop profile reordering
  - Folder expansion state persistence
  - Search/filter profiles with instant results

- **Session Lifecycle**:
  - Visual connection status indicators (color-coded dots with pulsing animation)
  - Session metrics (bytes sent/received, latency, uptime)
  - Optional session logging to timestamped log files
  - Graceful disconnect with reconnect option

---

### ⌨️ Productivity Features

#### Keyboard Shortcuts
- **Tab Management**: Ctrl+T (new), Ctrl+W (close), Ctrl+Tab (switch)
- **Quick Actions**: Ctrl+1-9 (jump to tab)
- **Sidebar**: Ctrl+B (toggle sidebar visibility)
- **Navigation**: Arrow keys, Page Up/Down in sidebar and terminal
- **Zoom**: Ctrl+Plus/Minus/0
- **Fullscreen**: F11

View all shortcuts with `Ctrl+Shift+?` or Help → Keyboard Shortcuts

#### Text Selection & Copy/Paste
- **4 Selection Modes**:
  - Character (click and drag)
  - Word (double-click)
  - Line (triple-click)
  - Rectangular/block (Alt+drag)
- **Smart Features**:
  - URL detection with Ctrl+Click to open
  - Smart word boundaries with URL awareness
- **Clipboard Integration**:
  - Standard Ctrl+C/V or Ctrl+Shift+C/V
  - Right-click context menu (copy/paste/select all)
  - Bracketed paste mode for safe multi-line pasting
  - Windows clipboard integration

#### Scrollback
- **10,000 lines default** (configurable)
- Memory-efficient ring buffer
- Scroll regions support
- Preserve scrollback on disconnect
- Search within scrollback (coming soon)

---

### 🎯 UI/UX Excellence

- **Tabbed Interface**:
  - Drag-and-drop tab reordering
  - Middle-click to close
  - Color-coded status indicators
  - Tab title elision for long names

- **Collapsible Sidebar**:
  - Hierarchical session tree
  - Quick search/filter
  - Session avatars with status colors
  - Active session highlighting

- **Action Bar**:
  - One-click access to Settings, New Session, New Folder
  - Sidebar toggle
  - Visual feedback on hover

- **Status & Metrics**:
  - Optional per-tab system metrics (CPU, RAM, network)
  - Connection status bar
  - Real-time bandwidth monitoring

---

### 🔐 Security

- **SSH Security**:
  - Host key verification with fingerprint display
  - Known hosts management (PuTTY format)
  - Support for encrypted private keys with passphrase
  - Secure password handling (memory clearing on disconnect)
  - SSH Agent integration

- **Best Practices**:
  - No hardcoded credentials
  - Atomic file writes for data integrity
  - Thread-safe session management
  - Connection timeout protection
  - Input validation on all dialogs

---

## Download

Visit the [**Releases Page**](https://github.com/dondetir/nexTerm-release/releases) to download the latest version:

### Windows (Available Now)

| Format | Description | Recommended |
|--------|-------------|-------------|
| `.msi` | Windows Installer package | ✅ **Recommended** for most users |
| `.exe` | NSIS installer | Alternative installer format |

**System Requirements**: Windows 10 or Windows 11

### Coming Soon
- **macOS** - `.dmg` (Universal binary for Intel + Apple Silicon)
- **Linux** - `.AppImage`, `.deb`, `.rpm` packages

---

## Installation

### Windows (Current Release)

**Step 1: Download**
- Download the `.msi` installer (recommended) or `.exe` from [Releases](https://github.com/dondetir/nexTerm-release/releases)

**Step 2: Install**
1. Run the downloaded installer
2. Follow the installation wizard
3. Choose installation directory (default: `C:\Program Files\nexTerm`)

**Step 3: First Launch**
- Windows SmartScreen may show a warning (app is not code-signed yet)
- Click **"More info"** → **"Run anyway"**

**Note**: We're working on code signing certificates. This security warning is expected for now and will be resolved in future releases.

**Step 4: Start Using**
- Launch nexTerm from Start Menu or Desktop shortcut
- Create your first SSH connection profile
- Enjoy!

---

### macOS & Linux (Coming Soon)

We're actively developing native versions for macOS and Linux:

**macOS** (In Development)
- Universal binary for Intel and Apple Silicon
- `.dmg` installer with drag-to-Applications
- Native POSIX PTY support
- Planned release: Q2 2026

**Linux** (In Development)
- `.AppImage` (universal compatibility)
- `.deb` packages (Debian/Ubuntu)
- `.rpm` packages (Fedora/RHEL)
- X11 and Wayland support
- Planned release: Q2 2026

Want early access? Request source code access to help with development (see "Open Source & Licensing" section below).

---

## Getting Started

### 1. Create Your First SSH Session

1. Click the **"+"** button in the action bar or press `Ctrl+T`
2. Fill in the connection details:
   - **Name**: A friendly name for this session (e.g., "Production Server")
   - **Host**: IP address or hostname
   - **Port**: 22 (default for SSH)
   - **Username**: Your remote username
   - **Authentication**: Choose Password or Key-based
3. Click **"Save"** to add to your profile list
4. Double-click the profile to connect

### 2. Organize Sessions with Folders

1. Click the **folder icon** in the action bar
2. Create folders like "Production", "Development", "Routers", etc.
3. Drag and drop profiles into folders
4. Right-click folders for more options (rename, delete, etc.)

### 3. Customize Your Experience

1. Open **Settings** (gear icon)
2. **Appearance Tab**: Try different themes, adjust fonts and colors
3. **Terminal Tab**: Configure scrollback, cursor style, clipboard behavior
4. **General Tab**: Set connection defaults, enable/disable features
5. Changes apply immediately with live preview

### 4. Essential Keyboard Shortcuts

| Action | Shortcut | Description |
|--------|----------|-------------|
| New Session | `Ctrl+T` | Open new connection dialog |
| Close Tab | `Ctrl+W` | Close current terminal tab |
| Next/Previous Tab | `Ctrl+Tab` / `Ctrl+Shift+Tab` | Switch between tabs |
| Jump to Tab | `Ctrl+1-9` | Jump directly to tab 1-9 |
| Toggle Sidebar | `Ctrl+B` | Show/hide session sidebar |
| Zoom | `Ctrl+Plus/Minus/0` | Zoom in/out/reset |
| Fullscreen | `F11` | Toggle fullscreen mode |
| Shortcuts Help | `Ctrl+Shift+?` | View all keyboard shortcuts |

---

## Acknowledgments

nexTerm stands on the shoulders of giants. We are deeply grateful to:

- **[PuTTY](https://www.putty.org/)** – For pioneering SSH terminal emulation on Windows and establishing industry standards for terminal protocols, host key management, and secure remote access. PuTTY's robust implementation has been the gold standard for decades, and its influence is felt throughout nexTerm's architecture.

- **[MobaXterm](https://mobaxterm.mobatek.net/)** – For demonstrating how a modern terminal emulator can combine powerful functionality with exceptional user experience. MobaXterm's approach to tabbed interfaces, session management, and visual design inspired many of nexTerm's UI/UX decisions.

These tools have empowered millions of users worldwide, and we're honored to contribute to the terminal emulator ecosystem they helped create.

---

## Open Source & Licensing

### Free to Use

**nexTerm is 100% free** for personal and commercial use. No hidden fees, no subscriptions, no feature paywalls.

### Source Code Availability

While the primary development repository is private, **we welcome collaboration**. The source code is available upon request for:
- 🤝 Contributing features or bug fixes
- 🔍 Security audits and code reviews
- 📚 Educational purposes
- 🏢 Enterprise evaluation

**To request access**: Open a GitHub issue or contact us at [add your contact method]. We review requests promptly and grant access to genuine contributors and interested parties.

### License

Copyright © 2025 nexTerm Team. All rights reserved.

*[Consider adopting an open-source license in the future: MIT, Apache 2.0, or GPLv3 would encourage community contributions while maintaining attribution.]*

---

## Support & Community

### 🐛 Found a Bug?

Open an issue on this repository with:
- Steps to reproduce
- Expected vs. actual behavior
- OS/platform version
- nexTerm version (Help → About)

### 💡 Feature Requests

We love hearing your ideas! Open an issue with the `enhancement` tag and describe:
- What feature you'd like to see
- Your use case
- Why it would benefit other users

### 💬 Questions & Discussions

- **General Questions**: Use GitHub Discussions
- **Security Issues**: Please email [your contact] instead of opening public issues
- **Documentation**: Check our [Wiki](https://github.com/dondetir/nexTerm-release/wiki) (coming soon)

### 🤝 Contributing

Interested in contributing? We'd love to have you!
1. Request source code access (see "Open Source & Licensing" above)
2. Review our contribution guidelines
3. Submit pull requests with clear descriptions
4. Join our community of contributors

---

## Technical Details

**Built With:**
- **Language**: C++17
- **GUI Framework**: Qt 6 (Widgets, Network, SerialPort)
- **SSH Library**: libssh2
- **Cryptography**: OpenSSL
- **Build System**: CMake 3.20+

**Supported Platforms:**
- **Windows 10/11** (Current Release)
- **macOS 10.15+** (Coming Soon - Q22 2026)
- **Linux** (X11, Wayland) (Coming Soon - Q2 2026)

**Terminal Compatibility:**
- VT100, VT220, xterm
- 256-color palette
- TrueColor (24-bit RGB)
- UTF-8 encoding
- Mouse tracking
- Bracketed paste mode

---

## Roadmap

### Coming Soon (Q2 2026)
- 🍎 **macOS Support** - Native build with Apple Silicon support
- 🐧 **Linux Support** - AppImage, .deb, and .rpm packages
- 🔍 Search within terminal scrollback
- 🌈 More built-in themes (expanding from current 2)
- ⚡ Auto-scroll when selecting at screen edge

---

## Screenshots

*Coming soon: Screenshots of the main interface, theme selector, session management, and customization options.*

---

<div align="center">

**Made with ❤️ by the nexTerm Team**

[Download](https://github.com/dondetir/nexTerm-release/releases) • [Report Bug](https://github.com/dondetir/nexTerm-release/issues) • [Request Feature](https://github.com/dondetir/nexTerm-release/issues) • [Discussions](https://github.com/dondetir/nexTerm-release/discussions)

</div>
