## If you see an error that LuaTeX can’t find a font

Starting in [v1.0.2](https://github.com/ekassos/swift-book-pdf/releases/tag/v1.0.2), swift-book-pdf will warn you if LuaTeX can’t find one of the required fonts for typesetting. See [this article](https://github.com/ekassos/swift-book-pdf/wiki/Fonts) for an overview of required fonts.

## If swift-book-pdf hangs on a log line containing a font name

If you’re using [v1.0.1](https://github.com/ekassos/swift-book-pdf/releases/tag/v1.0.1) or earlier, typesetting logs may hang shortly after swift-book-pdf starts creating your PDF document.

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

This behavior indicates that one of the required fonts for typesetting is not accessible by LuaTeX. See [this article](https://github.com/ekassos/swift-book-pdf/wiki/Fonts) for more information.