# Pomodoro Timer 🍅

A modern, lightweight Pomodoro Timer application built with Tauri, React, and TypeScript. Stay focused and boost your productivity with the Pomodoro Technique.

## ✨ Features

- ⏱️ **Customizable Timer** - Set your own work and break durations
- 🔔 **Notifications** - Get notified when sessions complete
- 📊 **Session Tracking** - Keep track of your completed pomodoros
- 🎨 **Clean Interface** - Minimalist design for distraction-free focus
- 🚀 **Lightweight** - Fast and efficient thanks to Tauri
- 💾 **Cross-platform** - Works on Windows, macOS, and Linux

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or higher)
- [Rust](https://www.rust-lang.org/) (latest stable version)
- [Bun](https://bun.sh/) / npm / pnpm (choose your preferred package manager)

## 🛠️ Recommended IDE Setup

|                                             Tool                                             |                             Icon                             |
| :------------------------------------------------------------------------------------------: | :----------------------------------------------------------: |
|                          [VS Code](https://code.visualstudio.com/)                           | <img src="https://skillicons.dev/icons?i=vscode" width="48"> |
|     [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode)     | <img src="https://skillicons.dev/icons?i=tauri" width="48">  |
| [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) |  <img src="https://skillicons.dev/icons?i=rust" width="48">  |

## 🚀 Installation

1. **Clone the repository**

```bash
git clone https://github.com/AnaelTech/pomodoro.git
```

2. **Navigate to the project directory**

```bash
cd pomodoro
```

3. **Install dependencies**

Choose your preferred package manager:

**With Bun:**
```bash
bun install
```

**With npm:**
```bash
npm install
```

**With pnpm:**
```bash
pnpm install
```

## 💻 Development

Run the application in development mode with hot-reload:

**With Bun:**
```bash
bun tauri dev
```

**With npm:**
```bash
npm run tauri dev
```

**With pnpm:**
```bash
pnpm tauri dev
```

## 📦 Build

Create a production build for your platform:

**With Bun:**
```bash
bun tauri build
```

**With npm:**
```bash
npm run tauri build
```

**With pnpm:**
```bash
pnpm tauri build
```

The built application will be available in `src-tauri/target/release/bundle/`.

## 🧰 Tech Stack

- **[Tauri](https://tauri.app/)** - Build smaller, faster, and more secure desktop applications
- **[React](https://react.dev/)** - A JavaScript library for building user interfaces
- **[TypeScript](https://www.typescriptlang.org/)** - JavaScript with syntax for types
- **[Vite](https://vitejs.dev/)** - Next generation frontend tooling
- **[TailwindCss](https://tailwindcss.com/)** - A utility-first CSS framework packed with classes.

## 📝 Project Structure

```
pomodoro/
├── src/                  # React frontend source code
├── src-tauri/           # Tauri backend (Rust)
├── public/              # Static assets
├── package.json         # Node dependencies and scripts
└── README.md           # You are here!
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/AnaelTech/pomodoro/issues).

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**AnaelTech**

- GitHub: [@AnaelTech](https://github.com/AnaelTech)

## ⭐ Show your support

Give a ⭐️ if this project helped you!

---

Made with ❤️ using Tauri + React + TypeScript