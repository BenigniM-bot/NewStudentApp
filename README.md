# College of Charleston New Student App

A React PWA designed to help new students navigate their first days on campus with essential information, resources, and community connections.

## Features

- 📱 **Progressive Web App (PWA)** - Install as a native app on your phone
- 📋 **Checklist** - Track your to-do items with localStorage persistence
- 💻 **Tech Support** - IT resources and help desk information
- 🖨️ **Printers** - Find printer locations with maps
- ❓ **Help & Resources** - Quick links and support resources
- 👥 **Social & Community** - Connect with other students
- 🎨 **Mobile-First Design** - Optimized for phones with Safe Area support for iPhones

## Installation

### Prerequisites
- Node.js 14+ and npm

### Setup

1. Clone the repository
```bash
git clone https://github.com/BenigniM-bot/NewStudentApp.git
cd NewStudentApp
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm start
```

The app will open at `http://localhost:3000`

## Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` folder.

## Install as PWA

### On iOS
1. Open Safari and go to the app URL
2. Tap the Share button
3. Scroll down and tap "Add to Home Screen"
4. Enter a name and tap Add

### On Android
1. Open Chrome and go to the app URL
2. Tap the menu (⋮)
3. Tap "Install app"
4. Tap Install

## Project Structure

```
src/
├── components/
│   ├── Header.jsx       # Safe Area header with maroon branding
│   └── BottomNav.jsx    # Bottom navigation bar (6 pages)
├── pages/
│   ├── Welcome.jsx      # Welcome page
│   ├── Checklist.jsx    # Checklist with localStorage
│   ├── Tech.jsx         # Tech support with maps
│   ├── Printers.jsx     # Printer locations with maps
│   ├── Help.jsx         # Help & Resources
│   └── Social.jsx       # Social & Community
├── utils/
│   └── csvParser.js     # Google Sheets CSV parser
├── App.jsx              # Main app component
├── index.js             # React entry point
└── index.css            # Tailwind & Safe Area styles

public/
├── index.html           # PWA-enabled HTML
├── manifest.json        # PWA manifest
└── service-worker.js    # Service worker for offline support
```

## Data Sources

- **Checklist**: https://docs.google.com/spreadsheets/d/e/2PACX-1vRAUOX5fCQMNE_dW0ZHfMXIcji3DkzuFhohUptbdgvZXU5Fi-rVbPE1jhfmjNT7QXBJFdCQ0l5vIl7b/pub?gid=0&single=true&output=csv
- **Tech Support**: https://docs.google.com/spreadsheets/d/e/2PACX-1vTTOuyLg4Cy2-hHibwrHlOXUtkHTTl-Fl1eEnyrH_Ndz0f8yGyjzdKO7oCmIeHtUhmuBNEJk2Ifo0O3/pub?gid=0&single=true&output=csv
- **Printers**: https://docs.google.com/spreadsheets/d/e/2PACX-1vSvmD7xg-xTdqw5QWIf-XnFS1YZtyK9UY-hgTAWoanvmHH_043QZSBTNW7o9oDoFVEIrOR8dO4aym19/pub?gid=0&single=true&output=csv
- **Resources**: https://docs.google.com/spreadsheets/d/e/2PACX-1vTcxhb5Y082FSNgrv8ONVqLWhiNhi1ByHca00JY0fdXCPUHGe0fRQGwT6rXk5konOvg81b7oBCBtSb_/pub?gid=0&single=true&output=csv

## Styling

- **Framework**: Tailwind CSS
- **Colors**: Maroon (#660000) with white backgrounds
- **Mobile**: Bottom navigation bar for easy thumb access
- **iPhone Support**: Safe Area insets for notch and home indicator
- **Responsive**: Mobile-first design optimized for all screen sizes

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

All rights reserved © College of Charleston

## Support

For issues or feature requests, please contact the development team.
