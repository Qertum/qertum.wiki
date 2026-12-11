> Documentation for Qertum **1.2.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Verify a Release

From 1.0.0, every Qertum release is signed. The container images carry a signature in each registry (Docker Hub, Quay and GHCR), and the release's `SHA256SUMS` file carries one in `SHA256SUMS.sigstore.json`. `SHA256SUMS` lists every other file of the release: the deploy bundle, the `qca` binaries, the SBOMs and the third-party notices. Earlier releases are not signed.

The public keys are in the `signing/` folder of the source repository: `qertum-release-primary.pub` signs releases, and `qertum-release-spare.pub` is kept offline in case the primary is lost. Both keys were generated inside a YubiKey and cannot be copied out of it. Signatures are also recorded in the public Sigstore transparency log.

## What you need

- [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 3.0 or later.
- The public key: `signing/qertum-release-primary.pub` from the source repository (the copy in a release's source archive is the same file).

## Check an image

```
cosign verify --key qertum-release-primary.pub qertum/qertum:<tag>
cosign verify --key qertum-release-primary.pub qertum/qertum-services:<tag>
```

Use the same command with `quay.io/qertum/...` or `ghcr.io/qertum/...` if you pull from there. A good result prints `The signatures were verified against the specified public key` and a JSON line naming the image digest. Pull by that digest (`qertum/qertum@sha256:...`) if you want to be sure you run exactly what was checked.

## Check an image's SBOM

From 1.2.0, each image also carries its software bill of materials (CycloneDX) as a signed attestation, so you can check what is inside an image straight from the registry:

```
cosign verify-attestation --key qertum-release-primary.pub --type cyclonedx qertum/qertum:<tag>
cosign verify-attestation --key qertum-release-primary.pub --type cyclonedx qertum/qertum-services:<tag>
```

A good result prints `Verification for ... The following checks were performed` and the attestation as JSON; its `predicate` is the SBOM, the same document as the release's `sbom-*.cdx.json` file. Earlier releases carry no attestation.

## Check the release files

Download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the files you need from the GitHub release into one folder, then:

```
cosign verify-blob --key qertum-release-primary.pub --bundle SHA256SUMS.sigstore.json SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The first command proves `SHA256SUMS` is the file we signed (it prints `Verified OK`). The second proves your downloads match it (`OK` for each file you have). On macOS use `shasum -a 256 --check --ignore-missing SHA256SUMS`. On Windows, compare `(Get-FileHash .\qca.exe -Algorithm SHA256).Hash` with the line for `qca.exe`.

## Match a release to its source

From 1.2.0, everything a release ships is built from the public source in this repository and names the commit it was built from: the release commit that the release tag points at on GitHub.

- **Images:** the image index carries the annotation `org.opencontainers.image.revision`. Read it with `docker buildx imagetools inspect --raw qertum/qertum:<tag>` (under `annotations`) and compare it with `git rev-parse <tag>^{commit}` in a clone of the repository.
- **`qca`:** `qca --version` prints `<tag>+<commit>`, with the same commit.
- **The running server:** the About page and `GET /v1/server-version` show the same revision.

That commit's tree holds everything the images are built from: the Dockerfiles in `deploy/`, the projects, `Directory.Packages.props` with every package version, and `nuget.config`, which names nuget.org as the only package source. You can build an image yourself from a checkout of the tag:

```
docker build -f deploy/single-container/Dockerfile --build-arg VERSION=<tag> --build-arg SOURCE_REVISION=<commit> -t my-qertum:<tag> .
```

Your build is not byte-for-byte identical to ours (file times and layer metadata differ), so compare what it does, not its digest. The SBOM lists every component of the published image and its version.

## When a check fails

- Try `qertum-release-spare.pub`: the release notes say when the spare key signed a release.
- Make sure the release is 1.0.0 or later.
- Otherwise do not use the download. Report it as described in the [security policy](https://github.com/Qertum/qertum/blob/main/SECURITY.md).

If a key is ever withdrawn, a GitHub security advisory and the release notes say so and name the releases it signed.
