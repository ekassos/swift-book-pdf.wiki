LuaTeX expects that fonts exist in a standard fonts location when typesetting, for example `~/Library/Fonts/` on macOS, or `C:\Windows\Fonts` on Windows. On Linux, common font locations include `/usr/share/fonts/`, `~/.local/share/fonts/`, and `~/.fonts/`. If a font isn't detected, running `fc-cache -fv` may help update the font cache. Fonts are also accessible if found in the TEXMF tree. See the [fontspecs package documentation](https://ctan.org/pkg/fontspec) for more details.

If you would like to check that a font is available to LuaTeX, run the following command:

**macOS or Linux:**
```
luaotfload-tool --list="*" | grep "Your Font Name"
```

**Windows (PowerShell):**
```
luaotfload-tool --list="*" | Select-String "Your Font Name"
```

**Windows (Command Prompt):**
```
luaotfload-tool --list="*" | findstr "Your Font Name"
```