<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/banner-light.png">
    <img src="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/banner-light.png" alt="CosmkZ — iOS Reverse Engineering · IL2CPP Runtime Tooling" width="100%">
  </picture>
</p>

### 01 / About

专注于 **iOS 运行时逆向与注入工具链**：把 Unity IL2CPP、Unreal Engine 的黑盒运行时，拆成可读的 SDK、可注入的 dylib 与可复现的构建流程。

- **Runtime IL2CPP** — 基于 `il2cpp_*` 导出 C API 的运行时枚举，生成 `dump.cs`、`script.json`、`il2cpp.h`、`Assembly/*.cs`。
- **Injection & Patching** — PlayCover 4.x 按 App 注入 / 移除 dylib；iOS 重签、越狱环境与 Xcode / Theos 构建。
- **Dev Tooling** — Unreal 移动端转储、Frida / Zygisk 工具、macOS 原生 GUI 与开发效率工具。

> **Now** — **Il2CppResolver-iOS v1.0.0** 已发布：运行时 IL2CPP SDK Dumper，实测 85 镜像 / 49,309 类 / 447,805 方法，`errors=0`；附 PlayCover 与 iOS 预编译 dylib。
> **[Releases ↗](https://github.com/CosmkZ/Il2CppResolver-iOS/releases/tag/v1.0.0)** · **[Source →](https://github.com/CosmkZ/Il2CppResolver-iOS)**

### 02 / Selected Work

<p align="center">
  <a href="https://github.com/CosmkZ/Il2CppResolver-iOS"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-il2cpp-dark.png"><img src="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-il2cpp-light.png" width="284" alt="Il2CppResolver-iOS — runtime IL2CPP SDK dumper for iOS and PlayCover"></picture></a>
  <a href="https://github.com/CosmkZ/PlayCover-dylib-injection"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-playcover-dark.png"><img src="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-playcover-light.png" width="284" alt="PlayCover-dylib-injection — PlayCover 4.0.0 with per-app dylib injection"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/CosmkZ/Codex-X"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-codex-dark.png"><img src="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-codex-light.png" width="284" alt="Codex-X — visual manager for Codex desktop and CLI"></picture></a>
  <a href="https://github.com/CosmkZ/MobileDumper-7"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-mobiledumper-dark.png"><img src="https://cdn.jsdelivr.net/gh/CosmkZ/CosmkZ@1dbdbbcbf7f04e2e4b95dc905c20a4f738ebe40d/assets/card-mobiledumper-light.png" width="284" alt="MobileDumper-7 — Unreal Engine dumper for iOS and Android"></picture></a>
</p>

### 03 / Toolbox

**Languages** — `C++20` `Objective-C++` `Swift` `Rust` `TypeScript` `C`  
**Runtime** — `IL2CPP` `Mach-O` `dyld` `Frida` `PlayCover` `Theos`  
**Focus** — Runtime SDK Dumping · Dylib Injection · Reverse Engineering Tools

---

<p align="center">
  <sub>Reverse engineering the runtime layer — one clean dump at a time.</sub><br>
  <sub><a href="https://github.com/CosmkZ?tab=repositories">All repositories →</a></sub>
</p>
