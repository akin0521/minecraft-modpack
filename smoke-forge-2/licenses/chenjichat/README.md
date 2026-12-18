# ChenjiChat 1.2.2-chenji.4 (Minecraft 1.20.1 Forge, client only)

Unofficial fork of LemonCaramel/caramelChat `08c4713ba549c038368d5d4e3df2270d08782d1e` (LGPL-3.0-or-later). The X11 source is from Korea-Minecraft-Forum/CocoaInput-lib `e6816a5aac4d84a989ed5282444194ccd51f185a` (MMPL_J), with ChenjiChat changes under the same license. Both licenses are included (`META-INF/LICENSE-ChenjiChat.txt`, `META-INF/LICENSE-CocoaInput.txt`).

Release the JAR together with this version's full corresponding-source ZIP and SHA256SUMS on the same public download page. Do not install on a dedicated server, combine with upstream caramelChat (the internal Forge mod ID is shared), report problems to the upstream project, or run upstream publication workflows.

## 1.2.2-chenji.4 Linux input

- 한글이 입력되지 않으면 채팅창을 열고 **F6**을 한 번 누른 뒤 두벌식으로 입력하세요. 다시 누르면 시스템 입력기로 돌아갑니다. 기존 설정 파일은 유지됩니다. `linuxFallbackToggle=none`으로 꺼 둔 경우 `hangul`로 바꾸고 게임을 재시작하세요.
- F6 works in editable Linux text fields, including when a native preedit has stalled. It leaves modified shortcuts, gameplay and the existing AltGr and Shift+Space defaults alone. The built-in IME suspends native composition while active, keeps its mode across fields and handles key-only, character-only and paired GLFW events.
- The X11 draw callback no longer sends a synchronous spot-location update. With IBus this could recursively dispatch a later syllable before the previous commit and turn `한글` into `ㄱ한ㄹㅡ`. The X11 test now enters `한글천지` with just one final Return and checks the complete result.
- In an X11 chat line with native Hangul input, Enter waits one tick for pending XIM events before closing the screen. It allows up to 250 ms for composition to settle. An edit, another key or a lost input field cancels deferred submission. A late final Hangul syllable at the end of ordinary chat is allowed. Commands must match the original line. The built-in keyboard sends immediately.
- For a manual check, use a fresh Forge 47.4.10 single-player world with IBus Hangul on X11. Send `한글 안녕하세요` in one go. Reopen chat, compose `한`, press F6, type `rmf cjswl`, then send. Expect `한글 천지` exactly once. With no XIM, start with F6 and also check Backspace, Shift, selection replacement, Esc, reopening chat and mixed Latin text.

## 1.2.2-chenji.3 (previous)
- **macOS (preedit invisible while typing in chat):** `DarwinOperator` now keeps strong references to its three JNA callbacks (insert text, set marked text, character rect). Upstream passed capturing lambdas that JNA only holds weakly, so after a GC the native library's marked-text calls were dropped ("JNA: callback object has been garbage collected") while committed text still arrived through GLFW's char event. The rest of the 1.2.2-chenji.2 macOS changes were reverted to upstream (per-frame `ensureFocused`, `resetComposition` — the bundled dylib's `discardMarkedText` is a no-op —, operator tracking across `refreshInstance`, `EditBox` IME-editable override, `onValueChange` guard, formatter changes). Windows and macOS behave like upstream apart from the callback references.
- **Linux built-in 2-beolsik fallback (`LinuxHangulIme`):**
  - Default toggle is only the dedicated 한/영 key: X11 keycode 130 (`<HNGL>`, evdev `KEY_HANGEUL` 122 + 8, reported by GLFW as `GLFW_KEY_UNKNOWN`) or, on X11, any key whose keysym in the active XKB group is `Hangul` (e.g. Right Alt with the `kr` layout); Wayland evdev code 122. Right Alt and Shift+Space no longer toggle by default, so AltGr and Space are never consumed. Opt-in via `config/chenjichat.properties` (`linuxFallbackToggle=hangul,ralt`, `shift+space`, `key:<n>`, `scancode:<n>`, `none`).
  - Any key or character that is not a composed jamo commits the syllable first (keypad, ISO `<>`, dead keys, native commits: `가`+keypad `1` → `가1`).
  - Yields to the native input method only when it delivers a real preedit (X11 draw / Wayland preedit callback), committing the fallback syllable first; re-armed on text-field focus change. Characters ≥ U+1100 no longer disable the fallback.
  - Language indicator only while the fallback is in use (`한` / `En`); nothing is shown for ibus/fcitx.
  - One gray chat line the first time chat opens in a session explains the toggle key.
- **X11 native library:** `initialize` returns 1 when the XIM preedit-callback context is installed and 0 otherwise; Java only calls `set_focus` when it is active.
- Version 1.2.2-chenji.3; `mods.toml` no longer points at the upstream issue tracker or homepage.
- The chat version mark reads "ChenjiChat v…" and its tooltip says this is an unofficial caramelChat fork for the Chenji server (it no longer claims Modrinth-only distribution).

## 1.2.2-chenji.2 (previous)
Linux X11/XWayland/Wayland XIM fixes (locale, preedit/status callback negotiation, incremental preedit buffer, `XmbResetIC` on unfocus, no `glfwSetKeyCallback(null)`), first version of the built-in fallback IME, macOS chat focus changes (mostly reverted in chenji.3).

## Build from source (Linux x86_64, GCC, JDK 17)
1. X11 headers: Ubuntu `libx11-dev 2:1.8.7-1ubuntu0.1` and `x11proto-dev 2023.2-1` (`dpkg-deb -x` into `$INC_ROOT` if not installed), then
   `gcc -std=gnu11 -O2 -fPIC -shared -Wl,-z,relro,-z,now,-z,defs -isystem $INC_ROOT/usr/include native-x11/libx11cocoainput.c native-x11/logger.c -l:libX11.so.6 -o common/src/main/resources/native/libx11cocoainput.so`
2. `./gradlew :forge:remapJar` produces `forge/build/libs/ChenjiChat-mc1.20.1-forge-1.2.2-chenji.4.jar`.

## Tests
- Fallback IME (no Minecraft needed):
  `javac -encoding UTF-8 --release 17 -cp lwjgl-glfw-3.3.1.jar -d out common/src/main/java/moe/caramel/chat/driver/KeyboardStatus.java common/src/main/java/moe/caramel/chat/driver/arch/linux/LinuxHangulIme.java common/src/test/java/moe/caramel/chat/driver/arch/linux/LinuxHangulImeTest.java && java -cp out moe.caramel.chat.driver.arch.linux.LinuxHangulImeTest`
- Native library without a preedit-capable IM: `xvfb-run -a python3 native-x11/test_fallback.py <so>` (and with a second argument for the no-GLFW-IC case).
- Native library with real IBus Hangul: run `native-x11/test_ibus_hangul.py <libglfw.so> <so>` inside Xvfb with `XMODIFIERS=@im=ibus`, a UTF-8 locale IBus registers (e.g. `en_US.UTF-8`, not `C.UTF-8`), and `ibus-daemon --xim` started and registered in `XIM_SERVERS` first.
