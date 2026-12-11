# CallBot Distribution

Public, immutable prebuilt macOS artifacts for the Cortex App Store CallBot product.

Each `callbot-v<version>` release contains:

- `CallBot-arm64.zip`
- `callbot-release.json`, which binds the release tag, CallBot source commit, bundle identity, archive size, and SHA-256

The channel is intentionally credential-free: it does not require Developer ID signing, Apple notarization, or Apple account secrets. Cortex accepts only this fixed repository and the official CallBot bundle identity, verifies the exact manifest and arm64 native payload, and removes quarantine only after verification. End users do not need the CallBot source tree, npm, Swift, or Xcode.

Source code and the release workflow live in the private CallBot source repository; this repository is only the public binary distribution channel.
