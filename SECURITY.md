# Svaris Security Policy & Distribution Integrity

## Protected Chunked Distribution
This public repository (**`svaris-music`**) distributes **hardened, chunked, minified, and obfuscated production runtimes** alongside signed/obfuscated native releases.

- **No raw TypeScript, TSX, or Dart source files** are published here.
- **Zero browser or server source maps (`.map`)** are shipped.
- **API runtime chunks** are code-split, minified, and protected with multi-layer control-flow and RC4 string-table obfuscation.
- **Native Android builds (`.apk`)** are compiled to AOT ARM/x64 machine code with Dart symbol obfuscation (`--obfuscate`) and R8 shrinking.
- Every distributed chunk is indexed in `runtime/manifest.sha256` so runtime integrity can be verified prior to execution.

## Verifying Integrity
Before running any release binary or runtime chunk, verify SHA-256 checksums against the published `SHA256SUMS.txt` attached to each GitHub Release and `runtime/manifest.sha256`.

## Reporting a Vulnerability
Please report security issues privately via GitHub Security Advisories on this repository instead of opening a public issue.
