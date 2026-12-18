# SwiftHTML

[![CI](https://github.com/NVMNovem/swift-html/actions/workflows/ci.yml/badge.svg)](https://github.com/NVMNovem/swift-html/actions/workflows/ci.yml)
[![CI Swift Embedded](https://github.com/NVMNovem/swift-html/actions/workflows/ci-embedded.yml/badge.svg)](https://github.com/NVMNovem/swift-html/actions/workflows/ci-embedded.yml)
[![Swift 6.3+](https://img.shields.io/badge/Swift-6.3%2B-F05138?logo=swift&logoColor=white)](https://www.swift.org)
[![Platforms](https://img.shields.io/badge/platforms-macOS%2013%2B%20%7C%20iOS%2016%2B%20%7C%20tvOS%2016%2B%20%7C%20watchOS%209%2B%20%7C%20Linux-blue)](Package.swift)
[![Embedded Swift](https://img.shields.io/badge/Embedded%20Swift-Wasm-F05138?logo=swift&logoColor=white)](#embedded-swift)

Build HTML with a typed Swift result-builder DSL and render it to HTML text.

SwiftHTML exposes HTML elements as ordinary Swift structs (`HTML`, `Body`,
`Div`, `H1`, …). They lower into a concrete `HTMLNode` enum, which renderers
traverse without existentials, dynamic casts or reflection, so the package also
builds for Embedded Swift.

## Requirements

- Swift 6.3 or later (Swift 6 language mode)
- macOS 13+, iOS 16+, tvOS 16+, watchOS 9+, or Linux

## Installation

Add SwiftHTML to your `Package.swift` with Swift Package Manager. The package
has no tagged releases yet, so depend on the `main` branch:

```swift
dependencies: [
    .package(url: "https://github.com/NVMNovem/swift-html.git", branch: "main"),
],
targets: [
    .target(
        name: "MyTarget",
        dependencies: [
            .product(name: "SwiftHTML", package: "swift-html"),
        ]
    ),
]
```

## Usage

```swift
import SwiftHTML

let page = HTMLDocument {
    HTML(.lang("en")) {
        Head {
            Meta(.charset("UTF-8"))
            Title { "SwiftHTML" }
        }
        Body {
            H1(.id("title")) { "Hello" }
            P { "Welcome to SwiftHTML." }
        }
    }
}

let html = page.render()
// <!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><title>SwiftHTML</title></head><body><h1 id="title">Hello</h1><p>Welcome to SwiftHTML.</p></body></html>
```

Strings in a builder become escaped text. Use `RawText` to insert content
without escaping. Builders support `if`, `for` and optional content:

```swift
let items = ["One", "Two"]

let list = Div(.class("list")) {
    if showTitle { H2 { "Items" } }
    for item in items { P { item } }
}
```

### Rendering

```swift
let compact = list.render()
let pretty = list.render(prettyPrinted: true)

// Custom options or an explicit renderer
let renderer = HTMLStringRenderer(
    options: HTMLRenderOptions(prettyPrinted: true, indentation: "  ")
)
let output = renderer.render(list)

// Stable debug dump of the node tree
let dump = HTMLTreeDumpRenderer().render(list)
```

Custom renderers conform to `HTMLRendererProtocol` and consume the same
`HTMLNode` tree.

## Embedded Swift

SwiftHTML builds with the Embedded Swift SDK for WebAssembly. With a
Swift 6.3.3 toolchain and the matching
[Swift SDK for Wasm](https://www.swift.org/documentation/articles/wasm-getting-started.html)
installed:

```bash
swift build --swift-sdk swift-6.3.3-RELEASE_wasm-embedded
```

The [CI Swift Embedded](.github/workflows/ci-embedded.yml) workflow runs this
build on every push and pull request.

## Development

```bash
swift build
```

```bash
swift test
```

[CI](.github/workflows/ci.yml) builds and tests the package on Linux and macOS.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the DSL, the `HTMLNode` AST, the
renderers and the package boundary.
