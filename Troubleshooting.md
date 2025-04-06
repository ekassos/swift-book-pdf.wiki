## If you see an error that LuaTeX can’t find a font  &nbsp; ![Static Badge](https://img.shields.io/badge/v1.0.2_and_later-blue?style=flat)

swift-book-pdf will warn you if LuaTeX can’t find one of the required fonts for typesetting. Learn [which fonts are required to typeset the TSPL book](https://github.com/ekassos/swift-book-pdf/wiki/Fonts).

## If you see an error that a font does not support some character  &nbsp; ![Static Badge](https://img.shields.io/badge/v1.2_and_later-blue?style=flat)

swift-book-pdf will warn you if a font does not support a typeset character based on the assigned font category. If you’re using a custom font, switch to a font that supports the unsupported character. 

If you’re using one of the default fonts supported by swift-book-pdf, [open a ticket](https://github.com/ekassos/swift-book-pdf/issues/new?template=01-font-bug-report.yaml) with details about the font you’re using and the character causing the issue.

<blockquote> <b>Deprecation Note</b> <br />Fonts <i>Noto Sans CJK</i> and <i>Noto Serif CJK</i> do not support the entire range of Unicode characters required for typesetting, and have been removed from the default fonts list in v1.3 and later. You might encounter typesetting errors if you do not specify another Unicode font with wider glyph support. <br /><br />Upgrade to v1.3 or later to <a href="https://github.com/ekassos/swift-book-pdf/wiki/Fonts#specify-your-preferred-fonts">specify multiple Unicode fonts</a>.</blockquote>

## If swift-book-pdf hangs on a log line containing a font name &nbsp; ![Static Badge](https://img.shields.io/badge/v1.0_and_v1.0.1-blue?style=flat)

Typesetting logs may hang shortly after swift-book-pdf starts creating your PDF document.

<details>

<summary>Examples of logs you might encounter:</summary>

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
</details>

This behavior indicates that one of the required fonts for typesetting is not accessible by LuaTeX. Learn [which fonts are required for typesetting](https://github.com/ekassos/swift-book-pdf/wiki/Fonts) and how to [make your fonts available to the typesetter](https://github.com/ekassos/swift-book-pdf/wiki/How-do-I-make-my-fonts-available-to-LuaTeX%3F).
