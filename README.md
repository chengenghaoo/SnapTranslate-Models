# SnapTranslate Models

This repository distributes offline translation model packages for [SnapTranslate](https://github.com/chengenghaoo/SnapTranslate).

Model archives are published as **GitHub Release assets**, not committed to Git history. This keeps the repository lightweight and lets the application download versioned packages over HTTPS.

## Current base models

| Direction | Upstream model | Pinned revision | Package asset | Size | SHA-256 | License |
|---|---|---|---|---:|---|---|
| Chinese → English | [Helsinki-NLP/opus-mt-zh-en](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en) | `cf109095479db38d6df799875e34039d4938aaa6` | `zh-en.zip` | 360,661,940 bytes | `fa5dd70d5987297711407f23cbb4498e8f801d4add6083f5f8f3a9576695f27b` | CC-BY-4.0 |
| English → Chinese | [Helsinki-NLP/opus-mt-en-zh](https://huggingface.co/Helsinki-NLP/opus-mt-en-zh) | `f262679c3e5af05c48745d6dc6c21b3a538cf1b7` | `en-zh.zip` | 361,272,495 bytes | `bb85f8e708f3dca42fc7d6ebe52757518e45f2147951d6072ce828ab7adaad23` | Apache-2.0 |

These are converted CTranslate2 INT8 packages for CPU inference. The archives include package metadata and upstream license/model notices.

## Releases

The first model release has not yet been published. Once published, attach both ZIP files to the release:

- `zh-en.zip`
- `en-zh.zip`

Do not upload model ZIPs through ordinary Git commits or Git LFS. The application will use the release asset URLs and verify each archive using the SHA-256 values above before installation.

## Licensing

Each model retains its own upstream license and notices inside its package. Review the corresponding upstream model card and included notice files before redistributing or modifying a package.

- Chinese → English: CC-BY-4.0
- English → Chinese: Apache-2.0

## Compatibility

Packages are built for SnapTranslate's CTranslate2 translation provider. Keep the model ID, translation direction, pinned upstream revision, package metadata, and SHA-256 synchronized with the model catalog in the main SnapTranslate repository.
