# Published debug symbols

One OCI artifact per ELF build-id, tagged with the build-id (lowercase hex), in:

- `ghcr.io/orbylis/debuginfo/rpm`: the Orbylis RPMs, pushed by `orbylis/packages`
- `ghcr.io/orbylis/debuginfo/flatpak`: the Orbylis Flatpak apps, pushed by `orbylis/flatpak-remote`

`artifactType` is `application/vnd.orbylis.debuginfo.v1`. Layers:

| Media type | Contents |
| --- | --- |
| `application/vnd.orbylis.debuginfo.elf.v1+zstd` | the split debug file (or the dwz alternate file) |
| `application/vnd.orbylis.debuginfo.executable.v1+zstd` | the stripped binary as shipped; absent for dwz files |
| `application/vnd.orbylis.debuginfo.sources.v1.tar+zstd` | the sources; members are absolute paths without the leading `/` |
| `application/vnd.orbylis.debuginfo.signature.v1+pgp` | an OpenPGP signed message holding the statement below |

The statement:

```json
{"type": "orbylis-debuginfo", "build_id": "<hex>",
 "layers": [{"role": "debuginfo", "digest": "sha256:<hex>", "size": 123}]}
```

A reader accepts an artifact only when the signature verifies against a trusted key, `build_id` is the one asked for,
and every blob it serves matches the digest in the statement. The manifest itself is not trusted.
