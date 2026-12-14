# ChenjiChat 1.2.2-chenji.1 (Minecraft 1.20.1 Forge, client only)

Unofficial fork of LemonCaramel/caramelChat `08c4713ba549c038368d5d4e3df2270d08782d1e` (LGPL-3.0-or-later). The X11 source is from Korea-Minecraft-Forum/CocoaInput-lib `e6816a5aac4d84a989ed5282444194ccd51f185a` (MMPL_J), with ChenjiChat changes under the same license. Both licenses are included.

Release the JAR together with this version's full corresponding-source ZIP and SHA256SUMS on the same public download page. Do not install on a dedicated server, combine with upstream caramelChat (the internal Forge mod ID is shared), or run upstream publication workflows. The authoritative release build is `native-x11/build_forge_candidate.py`; do not publish raw Gradle output.

Obtain the unmodified Forge JAR from https://modrinth.com/mod/caramel-chat/version/xyB6Pr5e and run `python3 native-x11/build_forge_candidate.py UPSTREAM.jar output` on Linux x86_64 with GCC and libx11 development headers. The script verifies SHA-512 and combines the original remapped classes with the rebuilt X11 driver, revised Forge metadata and matching license texts. No original remapped classes or non-X11 drivers are changed.

If X11 cannot open an input context using the required style, the driver preserves the original GLFW input context and skips focus changes. Advanced composition preview may not be available on that fallback path. The enhanced path inherits upstream's private GLFW layout assumption and is not guaranteed for other GLFW binaries. The tested Prism native is `3.3.2-lwjgl.1` (SHA-1 `0766bb0e8e829598b1c8052fd8173c62af741c52`).
