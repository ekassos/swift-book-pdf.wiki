All available customization options for `swift-book-epub`, the EPUB renderer for _The Swift Programming Language_.

## Quick reference

| Goal | Option | Usage / values |
| --- | --- | --- |
| Save the EPUB somewhere else | `OUTPUT_PATH` | `swift-book-epub /path/to/output.epub` |
| Use a local `swift-book` checkout | `-i`, `--input-path` | `swift-book-epub -i /path/to/swift-book/` |
| Build from a specific tag or branch | `--source-ref` | `swift-book-epub --source-ref main` |
| Build from a specific commit | `--source-sha` | `swift-book-epub --source-sha abc123` |
| Save the cover image separately | `-e`, `--export-cover-image` | `swift-book-epub -e` |
| Add text to the cover footer | `--cover-footer-line` | `swift-book-epub --cover-footer-line "Draft"` |
| Override the version number | `--override-version` | `swift-book-epub --override-version "6.1 beta"` |
| Set Apple Books version metadata | `--ibooks-version` | `swift-book-epub --ibooks-version "1.0"` |
| Set the publisher | `--publisher` | `swift-book-epub --publisher "Publisher Name"` |
| Add a contributor | `--contributor` | `swift-book-epub --contributor "Name"` |
| Skip the legal notices chapter | `--dangerously-skip-legal-notices` | `swift-book-epub --dangerously-skip-legal-notices` |
| Enable verbose logging | `--verbose` | `swift-book-epub --verbose` |

## Input and output

### Output path &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
By default, `swift-book-epub` saves the resulting EPUB as `swift-book.epub` in the current directory.

You can pass an output path as a positional argument:

```sh
swift-book-epub /path/to/output/directory
```

If you pass a directory, swift-book-epub saves the generated EPUB in that directory. You can also pass a full `.epub` path to choose the file name explicitly:

```sh
swift-book-epub /path/to/output.epub
```

### Input path &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--input-path` or `-i` to point swift-book-epub to the root of a local copy of the [swift-book repository](https://github.com/swiftlang/swift-book). The path should contain the `TSPL.docc` directory. If you do not provide it, the repository will be cloned from GitHub.

```sh
swift-book-epub -i /path/to/swift-book/
```

### Source reference &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--source-ref` to build from a specific Git tag, branch, or ref in the swift-book repository. This is used when the repository is cloned at runtime (that is, when `--input-path` is not provided).

```sh
swift-book-epub --source-ref main
```

### Source SHA &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--source-sha` to build from a specific Git commit SHA in the swift-book repository. Like `--source-ref`, this applies when the repository is cloned at runtime.

```sh
swift-book-epub --source-sha 7a2b3c4
```

## Cover

### Cover image export &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--export-cover-image` or `-e` to save the generated cover image as a separate PNG file in the output directory alongside the EPUB.

```sh
swift-book-epub -e
```

### Cover footer text &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--cover-footer-line` to include a custom line of text in the cover image footer.

```sh
swift-book-epub --cover-footer-line "Draft edition"
```

## Metadata

### Version override &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--override-version` to set a custom version number for the generated EPUB. By default, the version is determined automatically from the table of contents of the swift-book source. Include "beta" in the value for beta versions.

```sh
swift-book-epub --override-version "6.1 beta"
```

### Apple Books version metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.3_and_later-blue?style=flat)
Use `--ibooks-version` to write Apple Books version metadata (`<meta property="ibooks:version">`) in the generated EPUB package document.

```sh
swift-book-epub --ibooks-version "1.0"
```

### Publisher metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--publisher` to set the publisher metadata field in the generated EPUB.

```sh
swift-book-epub --publisher "Publisher Name"
```

### Contributor metadata &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--contributor` to include a contributor in the EPUB metadata.

```sh
swift-book-epub --contributor "Contributor Name"
```

## Advanced

### Legal notices &nbsp; ![Static Badge](https://img.shields.io/badge/v2.4_and_later-blue?style=flat)
By default, swift-book-epub generates a notices chapter containing attribution, licensing, trademark, and non-affiliation disclosures.

Use `--dangerously-skip-legal-notices` to omit this chapter:

```sh
swift-book-epub --dangerously-skip-legal-notices
```

> [!CAUTION]
> Omitting the legal notices chapter may remove attribution, licensing, trademark, and non-affiliation disclaimers that can be required for redistribution. Do not distribute or publish the output unless you have independently verified that all applicable legal obligations remain satisfied.

### Verbose logging &nbsp; ![Static Badge](https://img.shields.io/badge/v2.2_and_later-blue?style=flat)
Use `--verbose` to enable verbose logging output. This can be helpful for debugging or monitoring the build process.

```sh
swift-book-epub --verbose
```
