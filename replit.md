# Baka-Chan Bot

## Overview
Baka-Chan Bot is a modernized Facebook Messenger bot built with the ws3-fca library. This project has been rebranded from Goat Bot and now features a clean, modern architecture with updated dependencies.

**Current Version:** 2.0.0  
**Maintained by:** Gtajisan (ffjisan804@gmail.com)  
**GitHub:** https://github.com/Gtajisan/baka-chan-bot

## Recent Changes (October 11, 2025)

### Major Updates
1. **FCA Library Replacement** - Replaced old nexus-fca with ws3-fca (https://github.com/tas33n/ws3-fca)
2. **Complete Rebranding** - Changed from Goat Bot to Baka-Chan Bot throughout the codebase
3. **Dependency Cleanup** - Removed Google APIs, verification system, and dashboard features
4. **Fixed Console Errors** - Resolved LSP errors and updated deprecated syntax
5. **Modernized Structure** - Updated project configuration and removed unused features

### Removed Features
- Google Drive API integration
- Gmail/Email functionality
- Dashboard UI (removed entire dashboard directory)
- User verification system
- Google reCAPTCHA

### Architecture Changes
- **FCA Integration:** Bot now uses ws3-fca located in `fb-chat-api/` directory
- **Simplified Config:** Removed Google credentials and dashboard settings from config.json
- **Cleaner Dependencies:** Removed googleapis, nodemailer, and dashboard-related packages

## Project Structure

```
baka-chan-bot/
├── bot/                    # Bot core logic
│   ├── handler/           # Event and action handlers
│   └── login/             # Login and authentication
├── fb-chat-api/           # ws3-fca library
├── assets/                # Bot assets and media
├── database/              # Database schemas
├── languages/             # Localization files
├── scripts/               # Utility scripts
├── logger/                # Logging utilities
├── Goat.js               # Main bot file
├── index.js              # Entry point with auto-restart
├── config.json           # Bot configuration
└── package.json          # Dependencies
```

## Setup & Configuration

### Prerequisites
- Node.js >= 18.x
- npm >= 8.0.0

### Installation
```bash
npm install
```

### Configuration Files
1. **config.json** - Main bot configuration
   - **IMPORTANT:** Add your Facebook account email/password (never commit credentials to Git)
   - Configure bot prefix and nickname
   - Set admin IDs  
   - Database settings (SQLite/MongoDB)

2. **account.txt** - Facebook cookies/credentials (auto-populated)

### Security Notes
⚠️ **NEVER commit real Facebook credentials to the repository!**
- Keep config.json in .gitignore
- Use environment variables for production
- Change default credentials before first use

### Running the Bot
```bash
npm start       # Production mode
npm run dev     # Development mode
```

## Facebook Login

The bot supports multiple login methods:
1. Email/Password with 2FA
2. Facebook Token
3. Cookie String
4. Cookie Array

Note: Facebook may block login from unknown locations. If you encounter login errors, try logging in from a browser first to verify your account.

## User Preferences

### Coding Style
- Standard JavaScript with Node.js best practices
- Async/await for asynchronous operations
- Modular structure with clear separation of concerns

### Bot Configuration
- **Prefix:** `!` (configurable in config.json)
- **Database:** SQLite (can be changed to MongoDB)
- **Timezone:** Asia/Ho_Chi_Minh (configurable)

## Known Issues

1. **Facebook Login Required:** You MUST provide valid Facebook credentials in config.json before the bot can run. The bot cannot login without valid email/password or cookies.
2. **Facebook Login Restrictions:** The bot may encounter login issues due to Facebook's security measures. If login fails, try logging into Facebook from a browser first.
3. **Google Drive Features Removed:** Commands using Google Drive will fail gracefully with an error message.
4. **Email Features Removed:** Mail functionality has been disabled.

## Development Notes

### Dependencies
- Core: axios, express, fs-extra
- Bot: ws3-fca (Facebook Chat API)
- Database: mongoose, sequelize, sqlite3
- Utilities: canvas, cheerio, moment-timezone, node-cron

### Environment
- Runs on Replit with Node.js 20.x
- Auto-restart on crash
- Keep-alive HTTP server on port 5000

## Support & Contact

- **GitHub Issues:** https://github.com/Gtajisan/baka-chan-bot/issues
- **Email:** ffjisan804@gmail.com
- **Maintainer:** Gtajisan

## License
MIT License

---
Last Updated: October 11, 2025
