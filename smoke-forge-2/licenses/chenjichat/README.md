# ChenjiChat 1.2.2-chenji.2 (Minecraft 1.20.1 Forge, client only)

Unofficial fork of LemonCaramel/caramelChat `08c4713ba549c038368d5d4e3df2270d08782d1e` (LGPL-3.0-or-later). The X11 source is from Korea-Minecraft-Forum/CocoaInput-lib `e6816a5aac4d84a989ed5282444194ccd51f185a` (MMPL_J), with ChenjiChat changes under the same license. Both licenses are included (`META-INF/LICENSE-ChenjiChat.txt`, `META-INF/LICENSE-CocoaInput.txt`).

Release the JAR together with this version's full corresponding-source ZIP and SHA256SUMS on the same public download page. Do not install on a dedicated server, combine with upstream caramelChat (the internal Forge mod ID is shared), or run upstream publication workflows.

## 1.2.2-chenji.2 changes
- **Linux X11/XWayland/Wayland Korean IME**:
  - Updated `native-x11/libx11cocoainput.c` (`setlocale`/`XSetLocaleModifiers`, `XIMPreeditCallbacks|XIMStatusNothing` and `XIMStatusCallbacks` negotiation for Fcitx5/IBus, incremental `wchar_t` preedit buffer, `XmbResetIC` on unfocus).
  - Removed `glfwSetKeyCallback(windowId, null)` corruption in `X11Controller` and pinned JNA callbacks.
  - Added built-in pure-Java 2-Bulsik Korean Hangul fallback IME (`LinuxHangulIme`, toggle with Right-Alt / Hangul key / Shift+Space, live preedit & jamo backspace) that yields automatically whenever a native XIM/Wayland IME delivers preedit.
- **macOS (`T` chat preedit visibility)**:
  - Pinned Darwin JNA callbacks (`DarwinOperator`) against GC, tracked operators across `refreshInstance()` so `activeView` is never left `nil` on macOS 14+ (Sonoma/Sequoia), marshaled native callbacks onto the render thread, cleared stale marked text on chat focus, and allowed `ChatScreen` `EditBox` preedit immediately on open.

Build from source on Linux x86_64 with GCC, X11 headers, and JDK 17:
1. Compile `common/src/main/resources/native/libx11cocoainput.so` from `native-x11/libx11cocoainput.c` and `native-x11/logger.c`.
2. Run `./gradlew :forge:remapJar` to produce `forge/build/libs/ChenjiChat-mc1.20.1-forge-1.2.2-chenji.2.jar`.
