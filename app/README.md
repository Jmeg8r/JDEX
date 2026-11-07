# JDex - Johnny Decimal Index Manager

<div align="center">
  <img src="public/jdex-icon.svg" alt="JDex Logo" width="128" height="128">

**Personal Knowledge Organization Made Simple**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-2.0.1-green.svg)](https://github.com/As-The-Geek-Learns/JDEX/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg)](https://github.com/As-The-Geek-Learns/JDEX)
</div>

---

## What is JDex?

JDex is a desktop application that helps you organize your digital life using the [Johnny Decimal System](https://johnnydecimal.com/) - a simple yet powerful framework for structuring files, projects, and knowledge.

### The Johnny Decimal System in 30 Seconds

Instead of deeply nested folders like `Documents/Work/Projects/2024/Q1/ClientA/Reports/Draft/v3.docx`, you organize everything with a simple numbering system:

```
10-19 Administration
  11 Finance
    11.01 Invoices
    11.02 Expenses
  12 HR
    12.01 Policies
    12.02 Benefits

20-29 Projects
  21 Website Redesign
    21.01 Mockups
    21.02 Content
  22 Product Launch
    22.01 Marketing
    22.02 PR Materials
```

Every item has a unique identifier. Need that invoice? It's in `11.01`. Need the website mockups? `21.01`. Simple, memorable, searchable.

---

## Features

- 🗂️ **Visual Index Management** - Browse and manage your Johnny Decimal categories with a clean, modern interface
- 🔍 **Instant Search** - Find any item by number or title in milliseconds
- 📊 **SQLite Backend** - Your index is a SQLite database (sql.js), saved locally and exportable
- 🎨 **Clean UI** - Built with React and Tailwind CSS for a beautiful experience
- 💾 **Local-First** - Your data stays on your machine, no cloud required
- 🔄 **Import/Export** - Backup and share your organizational structure
- 🚀 **Cross-Platform** - Runs on macOS, Windows, and Linux

---

## Installation

### macOS

1. Download the latest `.dmg` file from [Releases](https://github.com/As-The-Geek-Learns/JDEX/releases)
2. Open the DMG and drag JDex to Applications
3. If macOS blocks the first launch (for example, a build that was not notarized), right-click → Open
4. Subsequent launches: Just double-click

### Windows

1. Download `JDex Setup 2.0.1.exe` (installer) or `JDex 2.0.1.exe` (portable) from [Releases](https://github.com/As-The-Geek-Learns/JDEX/releases)
2. Run the installer or portable executable
3. The app is EV code signed by FTL Consulting LLC

### Linux (Coming Soon)

Linux builds (AppImage, .deb) are in development. Follow this repo for updates!

---

## Quick Start

1. **Launch JDex** - Open the application
2. **Create Your First Area** - Areas are the top-level (10-19, 20-29, etc.)
3. **Add Categories** - Break down each area into categories
4. **Add Items** - Create specific items within categories
5. **Search & Browse** - Use search or browse your organized index

### Example Structure

```
10-19 Personal Life
  11 Health & Fitness
    11.01 Medical Records
    11.02 Workout Plans
    11.03 Meal Prep Ideas
  12 Finances
    12.01 Budget Spreadsheets
    12.02 Tax Documents
    12.03 Investment Tracking

20-29 Home Projects
  21 Kitchen Renovation
    21.01 Design Inspiration
    21.02 Contractor Quotes
    21.03 Purchase Receipts
```

---

## Building from Source

### Prerequisites

- Node.js 20.19+ or 22.12+ (required by Vite 7)
- npm

### Development Setup

```bash
# Clone the repository
git clone https://github.com/As-The-Geek-Learns/JDEX.git
cd JDEX

# The app lives in app/
cd app

# Install dependencies
npm install

# Run in development mode (Vite on :5173 + Electron)
# NODE_ENV=development is required: without it Electron loads the last dist/ build
NODE_ENV=development npm run electron:dev
```

### Building Distributables

```bash
# Build for your current platform
npm run electron:build

# Output will be in dist-electron/
```

Per-platform builds: `npm run electron:build:mac`, `electron:build:win`, `electron:build:linux`.
For detailed build instructions, see [DISTRIBUTION-SETUP.md](DISTRIBUTION-SETUP.md)

---

## Technology Stack

- **Frontend:** React 18, Tailwind CSS 3.4
- **Desktop Framework:** Electron 35
- **Database:** SQLite via sql.js (WebAssembly)
- **Build System:** Vite 7, electron-builder 26
- **Icons:** Lucide React

---

## Project Structure

```
app/
├── electron/main.js  # Electron main process (package.json "main")
├── src/
│   ├── App.jsx       # React UI (single-file app)
│   ├── db.js         # sql.js database: schema, CRUD, search, import/export
│   └── utils/        # Validation and error helpers
├── public/           # Static assets (icon)
├── scripts/          # Icon generation, notarization, Windows signing
├── build/            # Icons and entitlements (generated or added by the build; not committed)
└── dist-electron/    # Build output (generated)
```

---

## Roadmap

- [x] Core Johnny Decimal index management
- [x] SQLite database backend
- [x] Search functionality
- [x] macOS distribution
- [x] Windows distribution (EV code signed)
- [ ] Linux distribution
- [ ] File system integration (create/manage actual folders)
- [ ] Cloud sync options
- [ ] Mobile companion app
- [ ] Advanced reporting and analytics
- [ ] Import from existing folder structures

---

## Philosophy

JDex follows the Johnny Decimal philosophy of **"A place for everything, and everything in its place."**

The tool is designed to:

- **Stay out of your way** - Quick to learn, fast to use
- **Respect your data** - Local-first, SQLite-based, easily exportable
- **Be maintainable** - Clean code, well-documented, easy to extend
- **Remain free** - MIT licensed, available to everyone

---

## About the Author

Built by [James Cruce](https://astgl.com), a systems engineer with 25+ years of enterprise IT experience. JDex emerged from a personal need to organize thousands of technical notes, scripts, and project files using a consistent, scalable system.

More projects and technical writing at [As The Geek Learns](https://astgl.com).

---

## Contributing

Contributions welcome! Whether it's:

- 🐛 Bug reports
- 💡 Feature suggestions
- 📝 Documentation improvements
- 🔧 Code contributions

Please open an issue first to discuss major changes.

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

## Acknowledgments

- [Johnny.Decimal](https://johnnydecimal.com/) - The organizational system that inspired this tool
- [Electron](https://www.electronjs.org/) - For making cross-platform desktop apps accessible
- The open-source community for the amazing tools that make projects like this possible

---

## Support

- 📧 Email: james@astgl.com
- 🐛 Issues: [GitHub Issues](https://github.com/As-The-Geek-Learns/JDEX/issues)
- 📚 Docs: [Wiki](https://github.com/As-The-Geek-Learns/JDEX/wiki) (coming soon)
- 💬 Discussions: [GitHub Discussions](https://github.com/As-The-Geek-Learns/JDEX/discussions)

---

<div align="center">
  Made with ☕ by James Cruce

[Download](https://github.com/As-The-Geek-Learns/JDEX/releases) • [Documentation](https://github.com/As-The-Geek-Learns/JDEX/wiki) • [Report Bug](https://github.com/As-The-Geek-Learns/JDEX/issues)
</div>
