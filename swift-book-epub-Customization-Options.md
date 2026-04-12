All available customization options for `swift-book-epub`, the EPUB renderer for _The Swift Programming Language_.

## Quick reference
| Goal | Option | Usage / values |
| --- | --- | --- |
| Save the EPUB somewhere else | `OUTPUT_PATH` | `swift-book-epub /path/to/output.epub` |
| Use a local `swift-book` checkout | `-i`, `--input-path` | `swift-book-epub -i /path/to/swift-book/` |
| Build from a specific upstream branch or tag | `--source-ref` | `swift-book-epub --source-ref swift-6.2-fcs` |
| Build from a specific upstream commit | `--source-sha` | `swift-book-epub --source-sha abc1234` |
| Also save the generated cover art as PNG | `-e`, `--export-cover-image` | `swift-book-epub -e` |
| Add a custom footer line to the cover | `--cover-footer-line` | `swift-book-epub --cover-footer-line "Beta"` |
| Override the detected Swift version | `--override-version` | `swift-book-epub --override-version "6.2 beta 3"` |
| Set Apple Books version metadata | `--ibooks-version` | `swift-book-epub --ibooks-version 1.1` |
| Set publisher metadata | `--publisher` | `swift-book-epub --publisher "Swift.org"` |
| Set contributor metadata | `--contributor` | `swift-book-epub --contributor "Open Source Contributors"` |
| Omit the generated legal notices page | `--dangerously-skip-legal-notices` | `swift-book-epub --dangerously-skip-legal-notices` |
| Print debug logs while building | `--verbose` | `swift-book-epub --verbose` |

## Input and output

### Output path &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
By default, `swift-book-epub` saves the resulting EPUB as `swift_book.epub` in the current directory.

You can pass an output directory as the positional argument:

```sh
swift-book-epub /path/to/output-directory/
```

In that case, the generated file is saved as `swift_book.epub` inside that directory.

You can also pass a full `.epub` path to choose the file name explicitly:

```sh
swift-book-epub /path/to/output.epub
```

> [!NOTE]
> If you pass a file path, it must end in `.epub`. Missing output directories are created automatically when possible.

### Input path &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--input-path` or `-i` to point `swift-book-epub` to the root of a local copy of the [swift-book repository](https://github.com/swiftlang/swift-book). The path should contain the `TSPL.docc` directory. If you do not provide it, the repository is cloned from GitHub for the build.

```sh
swift-book-epub -i /path/to/swift-book/
```

### Build from a specific upstream revision &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
If you want to build from a particular upstream revision without preparing a separate local checkout first, use one of these options:

- `--source-ref` for a tag, branch, or other Git ref
- `--source-sha` for a specific commit SHA

```sh
swift-book-epub --source-ref swift-6.2-fcs
```

```sh
swift-book-epub --source-sha abc1234
```

> [!NOTE]
> `--source-ref` and `--source-sha` cannot be used together with `--input-path`.
>
> If you pass both `--source-ref` and `--source-sha`, `swift-book-epub` checks out the SHA and ignores the ref after printing a warning.

## Cover generation

### Export the generated cover image &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--export-cover-image` or `-e` to save the generated cover as a separate PNG file next to the EPUB output.

```sh
swift-book-epub --export-cover-image
```

If the EPUB file is saved as `swift_book.epub`, the exported cover image is saved as `swift_book_cover.png`. If you choose a custom EPUB file name such as `tspl.epub`, the exported image becomes `tspl_cover.png`.

### Cover footer line &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--cover-footer-line` to add a custom line of text to the footer of the generated cover image.

```sh
swift-book-epub --cover-footer-line "Beta"
```

This affects both the embedded EPUB cover image and any separately exported cover image created with `--export-cover-image`.

### Override version detection &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
By default, `swift-book-epub` reads the Swift version from the upstream table of contents. Use `--override-version` when that parsing fails or when you need to force a specific version string.

```sh
swift-book-epub --override-version "6.2 beta 3"
```

For EPUB builds, the resolved version affects the generated book title and cover treatment. If the version string contains `beta`, `swift-book-epub` uses the beta cover template.

If the version cannot be determined from the source and you do not provide `--override-version`, the build fails.

## Metadata

### Apple Books version metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.3_and_later-blue?style=flat)
Use `--ibooks-version` to write Apple Books version metadata into the generated EPUB package:

```sh
swift-book-epub --ibooks-version 1.1
```

This adds an OPF metadata entry in the form:

```xml
<meta property="ibooks:version">1.1</meta>
```

### Publisher metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--publisher` to add a `dc:publisher` field to the EPUB metadata.

```sh
swift-book-epub --publisher "Swift.org"
```

### Contributor metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--contributor` to add a `dc:contributor` field to the EPUB metadata.

```sh
swift-book-epub --contributor "Open Source Contributors"
```

> [!NOTE]
> `swift-book-epub` always includes baseline metadata for language (`en`), title, creator (`The Swift project authors`), and a generated publication identifier. `--publisher`, `--contributor`, and `--ibooks-version` add extra metadata on top of that default set.

## Content and diagnostics

### Legal notices page &nbsp; ![Static Badge](https://img.shields.io/badge/v2.4_and_later-blue?style=flat)
By default, `swift-book-epub` includes a generated legal notices page in the EPUB package and navigation files.

Use `--dangerously-skip-legal-notices` to omit it:

```sh
swift-book-epub --dangerously-skip-legal-notices
```

> [!CAUTION]
> Omitting the generated legal notices page may remove attribution, licensing, trademark, and non-affiliation disclosures that can be required for redistribution.
>
> Do not distribute or publish output generated with this flag unless you have independently verified that all applicable legal obligations remain satisfied.

### Verbose logging
Use `--verbose` to enable debug logging during the build.

```sh
swift-book-epub --verbose
```

This is useful when you are troubleshooting source checkout, cover generation, metadata, or output path issues.
