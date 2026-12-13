---
locale: en
studyId: secure-keys
kind: project
order: 5
title: 'Secure Keys: Build-Time Secrets for iOS'
description: A Ruby CLI that encrypts API keys into an iOS app on every Xcode build, reading them from Keychain locally or environment variables in CI, so they never live in the repository.
organization: Independent open source
role: Project author
period: Open-source engineering
tags: [Ruby, Swift, Xcode, CI/CD]
result: '0'
resultLabel: secret names, plaintext values or whole AES keys found by the stripped-binary leak test
visual: secure-keys
repository: https://github.com/derian-cordoba/secure-keys
---

## The problem

An iOS app often needs client-side keys: analytics, maps, public API keys. Committing them to the repository exposes them to everyone with access to the code, and setting them up by hand on every machine and CI runner is hard to reproduce.

Secure Keys moves those values out of the repository and into the build. Version 1 generated an XCFramework. While hardening it, I measured what a compiled framework actually hid: the key names were readable with `strings`, and the AES key sat next to the ciphertext. Version 2 replaces that approach.

## How it works

`secure-keys source install --target MyApp` adds a Run Script phase that runs first on every build. It reads the list of secret names and their values from macOS Keychain locally, or from environment variables in CI. Then it writes a git-ignored Swift file that is compiled straight into the app target; there is no framework to link and nothing to import.

Each secret is sealed with its own AES-256-GCM key. The key is stored as two random XOR shares at opposite ends of the generated file, and secrets are static properties of a caseless enum, because enum case names stay readable in a stripped binary. A `KeyPath`-based helper, `key(for: \.apiKey)`, makes a misspelled name a compile error.

An opt-in redacted mode wraps each secret in a type that prints as `<redacted>`. With `--strict`, printing, interpolating or logging a secret fails the build through deprecated overloads and `-Werror DeprecatedDeclaration`. A lint command flags secrets passed to `print` or `Logger` calls, and named environments map Xcode build configurations to separate secret sets. Distribution covers RubyGems and Homebrew.

## Try the generation workflow

On macOS with Ruby 3.3+ and Xcode installed, this example generates the Swift source without an Xcode project. It uses an illustrative API origin and a demo value, so it needs no real credentials and does not write to Keychain.

```sh
gem install secure-keys
SECURE_KEYS_IDENTIFIER=apiOrigin,analyticsKey \
APIORIGIN=https://example.invalid ANALYTICSKEY=demo-analytics-key \
secure-keys source --ci --output SecureKeys.swift
```

Compile the generated file with your code and read the values:

```swift
let apiOrigin = SecureKeys.apiOrigin
let analyticsKey = key(for: \.analyticsKey) // Swift 6.1+
```

In an app, `secure-keys source install --target MyApp` runs the same generation on every build. This is a usage example based on the [pinned v2.0.1 documentation](https://github.com/derian-cordoba/secure-keys/blob/80413bac07070ef096305d2df519f272b4afcbd5/README.md), checked against the released CLI, not a captured build transcript. The portfolio itself runs no Ruby or Swift commands.

## Decisions and boundaries

**Measure before trusting.** The redesign started from inspecting compiled output rather than assuming encryption was enough. A leak test now compiles the generated file with `swiftc -O`, strips the binary, and fails if a name, plaintext value or whole key appears.

**Generate per build, not per release.** A Run Script phase keeps the generated file out of git and gives every build fresh keys. The XCFramework mode still works in 2.0 with a deprecation warning, so existing users can migrate on their own schedule.

**Make leaks a compiler problem.** Most real leaks come from a debug print or a log line. Redacted and strict modes push that check into the type system instead of relying on code review.

**Keep the safe path explicit.** Keys listed as `server_only`, and values that look like live production credentials, are refused unless the user opts in.

## Security scope

Encrypted values embedded in a client application remain recoverable by a sufficiently capable attacker, for example by hooking decryption at runtime on a jailbroken device. Secure Keys raises the cost of static extraction; it does not turn an iOS application into a secure vault or replace server-side secret management.

Keys that must remain confidential, such as payment or admin credentials, belong on a trusted backend. The project's value is keeping secrets out of the repository, automating the build, and making accidental leaks visible, with that client-side boundary understood.

## Evidence

The public repository at [v2.0.1](https://github.com/derian-cordoba/secure-keys/tree/80413bac07070ef096305d2df519f272b4afcbd5) documents installation, build-phase generation, redacted mode and environment management, and includes the [binary leak test](https://github.com/derian-cordoba/secure-keys/blob/80413bac07070ef096305d2df519f272b4afcbd5/spec/generation/binary_leak_spec.rb). An [interactive guide](https://derian-cordoba.github.io/secure-keys/) walks through the generated file. No production adoption or security certification is claimed here.
