# 📝 TodoApp

<div align="center">

![TodoApp Banner](./screenshots/baner.png)

A modern, feature-rich Progressive Web App (PWA) for managing your tasks efficiently. Built with React, TypeScript, Vite, and Material UI, TodoApp offers seamless cross-device sync, offline support, and a beautiful user experience.

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![React](https://img.shields.io/badge/React-19.1.0-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-blue.svg)](https://typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.3.2-purple.svg)](https://vitejs.dev/)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-green.svg)](https://web.dev/progressive-web-apps/)

[🚀 Live Demo](https://todo-dionysus-gray.vercel.app) | [📱 Install as App](https://todo-dionysus-gray.vercel.app/) | [🐛 Report Bug](https://github.com/Saksham-Goel1107/TodoApp/issues)

</div>

## ✨ Features

### 📋 Task Management
- ✅ **Add, edit, and delete tasks** with intuitive interface
- 📅 **Due dates and reminders** with notification support
- 🏷️ **Categories and labels** for better organization
- ⭐ **Priority levels** (High, Medium, Low)
- 📝 **Rich text descriptions** with emoji support
- 🔄 **Drag & drop reordering** for easy prioritization
- ✔️ **Mark tasks as complete** with satisfying animations

### 🎨 Customization & Themes
- 🌙 **Dark mode & light mode** with system preference detection
- 🎨 **Multiple color themes** (Blue, Purple, Pink, Orange, Green, Red)
- 🖼️ **Custom profile pictures** with avatar support
- 😊 **Emoji picker integration** for expressive tasks
- 🎯 **Customizable settings** for personalized experience

### 📱 Progressive Web App (PWA)
- 📲 **Installable on all devices** (Android, iOS, Windows, macOS, Linux)
- ⚡ **Offline support** - works without internet connection
- 🔄 **Background sync** when connection is restored
- 📬 **Push notifications** for reminders
- 🚀 **Fast loading** with service worker caching
- 📱 **Native app experience** with app-like behavior

### 🔄 Sync & Backup
- ☁️ **Cloud sync across devices** using peer-to-peer connection
- 📤 **Import/Export functionality** with JSON format
- 🔗 **QR code sharing** for easy data transfer
- 💾 **Local storage backup** with automatic save
- 📱 **Cross-device synchronization** via unique sync codes

### 🛠️ Advanced Features
- 📊 **Productivity statistics** and task completion insights
- 🧹 **Bulk operations** - delete multiple tasks at once
- 🔍 **Search and filter** tasks by various criteria
- 📈 **Progress tracking** with visual indicators
- 🎵 **Sound effects** for task completion (optional)
- 🌐 **Multi-language support** potential
- ♿ **Accessibility features** with keyboard navigation

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Saksham-Goel1107/TodoApp.git
   cd TodoApp
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser and navigate to:**
   ```
   http://localhost:5173
   ```

### Development with HTTPS (for PWA testing)
```bash
npm run dev:host
```
This enables HTTPS and generates a QR code for testing on mobile devices.

### Building for Production
```bash
npm run build
npm run preview
```

## 📱 Installation as PWA

### Android
1. Open the app in Chrome
2. Tap the menu (three dots)
3. Select "Add to Home screen"
4. Follow the prompts

### iOS (Safari)
1. Open the app in Safari
2. Tap the share button
3. Select "Add to Home Screen"
4. Follow the prompts

### Desktop (Chrome/Edge)
1. Look for the install icon in the address bar
2. Click "Install" when prompted
3. The app will be added to your applications

## 📸 Screenshots

<div align="center">

### 🖥️ Desktop Experience
![Desktop Interface](./screenshots/sspc1.png)

### 📱 Mobile Interface
<img src="./screenshots/ss1.png" alt="Mobile Main" width="200"/> <img src="./screenshots/ss2.png" alt="Mobile Add Task" width="200"/> <img src="./screenshots/ss3.png" alt="Mobile Categories" width="200"/> <img src="./screenshots/ss4.png" alt="Mobile Settings" width="200"/>

### 🎨 Themes & Customization
![Color Themes](./screenshots/ColorThemes.png)

### ⚙️ Settings & Features
<img src="./screenshots/settings.png" alt="Settings" width="200"/> <img src="./screenshots/ShareDialog.png" alt="Share Dialog" width="200"/> <img src="./screenshots/UpdatePrompt.png" alt="Update Prompt" width="200"/>

### 🤖 AI Integration
![Emoji AI](./screenshots/emoji-ai.gif)

### 📊 Performance
![Performance](./screenshots/performance.png)

</div>

## 🛠️ Technology Stack

### Frontend
- **React 19.1.0** - Latest React with concurrent features
- **TypeScript 5.8.3** - Type-safe development
- **Vite 6.3.2** - Ultra-fast build tool and dev server
- **Material UI 7.0.2** - Google's Material Design components
- **Emotion** - CSS-in-JS styling solution

### PWA & Performance
- **Vite PWA Plugin** - Service worker and manifest generation
- **Workbox** - PWA best practices and caching strategies
- **Web App Manifest** - Native app-like experience

### Development Tools
- **ESLint** - Code linting and quality
- **Prettier** - Code formatting
- **Husky** - Git hooks for code quality
- **Vitest** - Unit testing framework

### Key Dependencies
- **@dnd-kit** - Drag and drop functionality
- **react-router-dom** - Client-side routing
- **emoji-picker-react** - Emoji selection
- **react-qr-code** - QR code generation
- **PeerJS** - Peer-to-peer data synchronization
- **react-hot-toast** - Beautiful notifications

## 📂 Project Structure

```
TodoApp/
├── public/                 # Static assets
│   ├── logo*.png          # App icons
│   ├── pwa/               # PWA assets
│   └── splash-screens/    # iOS splash screens
├── src/
│   ├── components/        # React components
│   ├── contexts/          # React contexts
│   ├── hooks/             # Custom hooks
│   ├── pages/             # Page components
│   ├── services/          # API services
│   ├── styles/            # Global styles
│   ├── theme/             # Theme configuration
│   ├── types/             # TypeScript types
│   └── utils/             # Utility functions
├── scripts/               # Build scripts
└── screenshots/           # Documentation images
```

## 🤝 Contributing

We love contributions! Here's how you can help:

### Getting Started
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Make your changes
4. Run tests: `npm test`
5. Commit your changes: `git commit -m 'Add some AmazingFeature'`
6. Push to the branch: `git push origin feature/AmazingFeature`
7. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure PWA functionality works correctly

### Code Style
- Run `npm run format` before committing
- Follow the existing code style
- Use meaningful variable and function names
- Add comments for complex logic

## 🐛 Bug Reports & Feature Requests

Found a bug or have a feature idea? We'd love to hear from you!

- 🐛 [Report a bug](https://github.com/Saksham-Goel1107/TodoApp/issues/new?template=bug_report.md)
- 💡 [Request a feature](https://github.com/Saksham-Goel1107/TodoApp/issues/new?template=feature_request.md)
- 💬 [Start a discussion](https://github.com/Saksham-Goel1107/TodoApp/discussions)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Special Thanks

### Original Creator
Special thanks to **[maciekt07](https://github.com/maciekt07)** for creating the [original TodoApp](https://github.com/maciekt07/TodoApp). This project is inspired by and builds upon their excellent work.

### Community
- Thanks to all contributors who have helped improve this project
- Material UI team for the excellent component library
- Vite team for the amazing build tool
- React team for the incredible framework

## 🌟 Support

If you found this project helpful, please give it a ⭐ on GitHub!

You can also:
- 📢 Share it with your friends
- 🐛 Report issues
- 💡 Suggest new features
- 🤝 Contribute to the codebase

## 📞 Contact

- **Developer:** Saksham-Goel1107
- **GitHub:** [@Saksham-Goel1107](https://github.com/Saksham-Goel1107)
- **Project Link:** [https://github.com/Saksham-Goel1107/TodoApp](https://github.com/Saksham-Goel1107/TodoApp)
- **Live Demo:** [https://todo-dionysus-gray.vercel.app](https://todo-dionysus-gray.vercel.app)

---

<div align="center">

**Made with ❤️ by [Saksham-Goel1107](https://github.com/Saksham-Goel1107)**

*original work of [maciekt07](https://github.com/maciekt07)*

</div>
