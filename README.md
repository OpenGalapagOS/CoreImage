# CoreImage

**Image effects, image files and fast arithmetic for GalapagOS.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** · [한국어](docs/locales/README_ko.md)

> CoreImage is part of GalapagOS, an independent implementation. It is not affiliated with, endorsed
> by or sponsored by Apple Inc. See [Trademarks](#trademarks).

## What it is

Reading and writing PNG, JPEG and other image files, changing pictures with filters, and the arithmetic on
long rows of numbers that both need. This repository is for the three frameworks that do this.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS) is where the parts are put together and the
version of each is pinned.

## Status

Nothing is written yet. ImageIO comes first, with AppKit, which reads its images through it. The other two are written when an app calls for them.

## What it holds

| Part | What it does |
|---|---|
| ImageIO | reads and writes image files |
| CoreImage | filters, and putting several of them together |
| Accelerate | arithmetic on vectors, matrices and pictures |

## What it starts from

| Part | Source |
|---|---|
| ImageIO, CoreImage | written here. [WinObjC](https://github.com/microsoft/WinObjC) (MIT) has parts of both and is looked at first |
| Accelerate | [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) (BSD) for matrices. The rest is written here |

## Where it ends

- **None of the three knows AppKit or UIKit.** They stand below them, so both can use them.
- **CoreImage's classes are here alone.** The project AppKit's repository is a fork of has a few of them in its QuartzCore, which it does not build.
- **PDFKit is in AppKit's repository**, because what it shows is a view of AppKit's.
- **Accelerate uses nothing but the base.**

## Contributing

Work happens on the `develop` branch, and `main` gets it through a pull request. Open a pull request
against `develop`, with one logical change per commit and a test for every behaviour change.

## License

[Apache-2.0](LICENSE) for what is written here. OpenBLAS keeps its own.

## Trademarks

Apple and macOS are trademarks of Apple Inc., registered in the U.S. and other countries.
They are used here only to say what CoreImage is compatible with.
