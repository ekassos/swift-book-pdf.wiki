## If you see an error that a font is not accessible by LuaTeX

swift_book_pdf currently requires that the following fonts are accessible by LuaTeX:
   - Apple Color Emoji
   - Arial Unicode MS
   - Helvetica Neue
   - Helvetica Neue Bold
   - Menlo
   - [SF Compact Display](https://developer.apple.com/fonts/)

These fonts should come preinstalled in recent versions of macOS, except for SF Compact Display, which must be downloaded separately from the [Apple Developer website](https://developer.apple.com/fonts/). 

Accessible by, or known to LuaTeX in this case generally means _exists in a standard fonts location_ such as `~/Library/Fonts/` on macOS, or `C:\Windows\Fonts` on Windows. On Linux, common font locations include `/usr/share/fonts/`, `~/.local/share/fonts/`, and `~/.fonts/`. If a font isn't detected, running `fc-cache -fv` may help update the font cache. Fonts are also accessible if found in the TEXMF tree. See the [fontspecs package documentation](https://ctan.org/pkg/fontspec) for more details.

## If swift_book_pdf hangs on a line containing one of the required fonts

You might encounter a hang after swift_book_pdf starts creating your PDF document:

```
Creating PDF...
  0%|                                                          | 0/4 [00:00<?, ?it/s]
For immediate help type H <return>.
 ...                                              
                                                  
l.169 \setmonofont{Menlo}[Scale=1]
```

```
Creating PDF...
  0%|                                                          | 0/4 [00:00<?, ?it/s]
For immediate help type H <return>.
 ...                                              
                                                  
l.172 ...moji{Apple Color Emoji}[Renderer=Harfbuzz]
```

In both cases, one of the [required fonts](https://github.com/ekassos/swift-book-pdf?tab=readme-ov-file#requirements), `Menlo` or `Apple Color Emoji`, is not accessible by LuaTeX. See [[If you see an error that a font is not accessible by LuaTeX|if-you-see-an-error-that-a-font-is-not-accessible-by-luatex]].