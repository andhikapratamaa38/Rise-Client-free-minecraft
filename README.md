# 🌅 Rise Client
<img width="1113" height="360" alt="mc" src="https://github.com/user-attachments/assets/9d3fdd3b-0978-43e0-964b-5bf5bf17282a" />

**Free & Open-Source Minecraft Cheat Client**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()
[![Minecraft](https://img.shields.io/badge/Minecraft-1.8.9%20%7C%201.12.2-orange.svg)]()
[![Discord](https://img.shields.io/badge/Discord-Join-7289DA.svg)](https://discord.gg/yourinvite)

---

## ⚠️ Disclaimer

> **This project is for educational purposes only.**
> Using cheat clients on public servers violates their Terms of Service and may result in bans.
> The authors are not responsible for any consequences of using this software.
> **Use at your own risk. Play fair.**

---

## 📖 About

**Rise Client** is a lightweight, free and open-source cheat client for Minecraft. Built with a focus on performance, stability, and a clean modular architecture. No paywalls, no obfuscation, no shady stuff — just code.

### Features
- 🧩 **Modular system** — add your own modules easily
- 🎨 **Modern ClickGUI** — smooth animations & custom themes
- ⚡ **Optimized** — low FPS impact, even on low-end PCs
- 🔓 **100% free** — no premium tiers, no hidden features
- 🛠️ **Open source** — audit it, fork it, improve it

---

## ✨ Modules

| Category | Modules |
|----------|---------|
| **Combat** | KillAura, Reach, Velocity, AutoClicker, Criticals, HitBox |
| **Movement** | Sprint, Fly, Speed, NoFall, Step, LongJump |
| **Render** | ESP, Tracers, Nametags, FullBright, Chams |
| **Player** | FastPlace, Scaffold, AutoTool, ChestStealer |
| **Misc** | AntiAFK, Timer, Spammer, AutoRespawn |
| **World** | XRay, Nuker, NoSlow |

> More modules coming soon — check the [issues](../../issues) for the roadmap.

---

## 🚀 Installation

### Requirements
- Java 8 (for 1.8.9) or Java 17+ (for modern versions)
- Minecraft Launcher (official or third-party)
- Forge (for the mod version)

### Build from source
```bash
git clone https://github.com/yourusername/rise-client.git
cd rise-client
./gradlew build
```
The output `.jar` will be in `build/libs/`.

### Pre-built
Download the latest release from [Releases](../../releases) and drop it into your `mods` folder.

---

## 🎮 Usage

| Key | Action |
|-----|--------|
| `Right Shift` | Open ClickGUI |
| `R` | Toggle module (in GUI) |
| `ESC` | Close GUI |

---

## 🛠️ Development

### Project structure
```
rise-client/
├── src/main/java/rise/client/
│   ├── modules/        # All cheat modules
│   ├── ui/             # ClickGUI, HUD
│   ├── events/         # Event system
│   ├── mixins/         # Mixin patches
│   └── utils/          # Helpers
└── build.gradle
```

### Adding a module
```java
@ModuleInfo(name = "Example", category = Category.MISC, key = 0)
public class ExampleModule extends Module {
    @Override
    public void onUpdate() {
        // your logic
    }
}
```

---

## 🤝 Contributing

Contributions are welcome!
1. Fork the repo
2. Create a branch (`git checkout -b feature/NewModule`)
3. Commit your changes
4. Open a Pull Request

Please follow the existing code style and include comments where needed.

---

## 🐛 Bug Reports

Found a bug? Open an [issue](../../issues) with:
- Client version
- Minecraft version
- Steps to reproduce
- Crash log / screenshot

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

## 💬 Community

- [Discord Server](https://discord.gg/yourinvite)
- [Telegram Channel](https://t.me/yourchannel)

---

## ⭐ Support

If you like the project — leave a **star** ⭐ and share it with friends. It really helps!

---
