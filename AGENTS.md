# Agent instructions

- Preserve the XMLDSIG format, algorithms, and SubjectPublicKeyInfo PEM public-key format unless a breaking format change is explicitly requested; cover changes with interoperability tests.
- Preserve the library's existing public-signing key material when renaming its file; keep only the public key in the repository.
- Build and test from the repository root with `dotnet build` and `dotnet test`; TUnit requires Microsoft.Testing.Platform, selected by `global.json`.
