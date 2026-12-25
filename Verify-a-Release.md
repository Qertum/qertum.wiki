> Development documentation, ahead of the releases. Newest release: **1.2.0**. See [Versions](Versions) for the documentation of a release.

# Verify a Release

From 1.0.0, every Qertum release is signed. The container images carry a signature in each registry (Docker Hub, Quay and GHCR), and the release's `SHA256SUMS` file carries one in `SHA256SUMS.sigstore.json`. `SHA256SUMS` lists every other file of the release: the deploy bundle, the `qca` binaries, the SBOMs and the third-party notices. Earlier releases are not signed.

The public keys are in the `signing/` folder of the source repository: `qertum-release-primary.pub` signs releases, and `qertum-release-spare.pub` is kept offline in case the primary is lost. Both keys were generated inside a YubiKey and cannot be copied out of it.

From 1.3.0, each signature carries a timestamp from an independent timestamp authority (DigiCert, or GlobalSign when DigiCert cannot answer) that proves when it was made, and the signatures are not recorded in a transparency log. Releases before 1.3.0 were recorded in the public Sigstore transparency log instead and use shorter commands: see [Releases before 1.3.0](#releases-before-130).

## What you need

- [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 3.0 or later.
- The public key: `signing/qertum-release-primary.pub` from the source repository (the copy in a release's source archive is the same file).
- The timestamp authorities' certificates: `signing/trusted_root.json` from the same folder.

## Check an image

```
cosign verify --key qertum-release-primary.pub --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog qertum/qertum:<tag>
cosign verify --key qertum-release-primary.pub --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog qertum/qertum-services:<tag>
```

Use the same command with `quay.io/qertum/...` or `ghcr.io/qertum/...` if you pull from there. A good result prints `The signatures were verified against the specified public key` and a JSON line naming the image digest. Pull by that digest (`qertum/qertum@sha256:...`) if you want to be sure you run exactly what was checked.

## Check an image's SBOM

From 1.2.0, each image also carries its software bill of materials (CycloneDX) as a signed attestation, so you can check what is inside an image straight from the registry:

```
cosign verify-attestation --key qertum-release-primary.pub --type cyclonedx --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog qertum/qertum:<tag>
cosign verify-attestation --key qertum-release-primary.pub --type cyclonedx --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog qertum/qertum-services:<tag>
```

A good result prints `Verification for ... The following checks were performed` and the attestation as JSON; its `predicate` is the SBOM, the same document as the release's `sbom-*.cdx.json` file. Earlier releases carry no attestation.

## Check an image's build provenance

From 1.3.0, each image also carries a signed statement of how it was built, in the [SLSA provenance](https://slsa.dev/spec/v1.0/provenance) v1 format. It is the same statement in all three registries:

```
cosign verify-attestation --key qertum-release-primary.pub --type slsaprovenance1 --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog qertum/qertum:<tag> | jq -r .payload | base64 -d | jq .predicate
```

Use `qertum/qertum-services:<tag>` for the other image. cosign checks the signature and that the statement belongs to this image. Then compare the content yourself:

- `externalParameters.version` is the release you pulled.
- `resolvedDependencies` starts with the public source and its `gitCommit`. It must equal `git rev-parse <tag>^{commit}` in a clone of the repository.
- The other entries are the base images and the location database, each with its SHA-256, as named in the Dockerfile of that commit.

What it does not prove: we build on our own release machine and sign with our own key, so this is our signed statement, not the finding of an independent build service, and we claim no SLSA level. The Ubuntu packages installed during the build are not listed; the [SBOM](#check-an-images-sbom) names them with their versions.

### Release builder

The `builder.id` in the statement points here. It means the Qertum release process: the publisher's own machines, building the public source of the release commit with Docker Buildx.

### Build type v1

The `buildType` in the statement points here. One image index is built from `dockerfile` in `source` at the listed commit, for every entry in `platforms`, with `buildArgs` passed as Docker build arguments.

## Check the release files

Download `SHA256SUMS`, `SHA256SUMS.sigstore.json` and the files you need from the GitHub release into one folder, then:

```
cosign verify-blob --key qertum-release-primary.pub --trusted-root trusted_root.json \
  --use-signed-timestamps --insecure-ignore-tlog --bundle SHA256SUMS.sigstore.json SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The first command proves `SHA256SUMS` is the file we signed (it prints `Verified OK`). The second proves your downloads match it (`OK` for each file you have). On macOS use `shasum -a 256 --check --ignore-missing SHA256SUMS`. On Windows, compare `(Get-FileHash .\qca.exe -Algorithm SHA256).Hash` with the line for `qca.exe`.

## What the flags mean

- `--trusted-root trusted_root.json` names the timestamp authorities whose timestamps count: only the two we use, not Sigstore's public services.
- `--use-signed-timestamps` requires a valid timestamp from one of them. It proves the signature existed at that time, so a signature made later with a stolen or withdrawn key cannot pass as an earlier one.
- `--insecure-ignore-tlog` tells cosign not to look for an entry in a transparency log, because there is none. The word "insecure" is cosign's: the signature is still checked against our published key exactly as before, and the timestamp takes the log's place as the proof of time.

Why no log: the public Sigstore log was unavailable for about five hours on a release day, and each retry of the upload needed the signing key's PIN and touch again. Now the key signs once, offline, and the timestamp is added afterwards.

## Releases before 1.3.0

These releases carry entries in the public Sigstore transparency log and Sigstore's own timestamps, which `trusted_root.json` does not list. Verify them with the key alone:

```
cosign verify --key qertum-release-primary.pub qertum/qertum:<tag>
cosign verify-attestation --key qertum-release-primary.pub --type cyclonedx qertum/qertum:<tag>
cosign verify-blob --key qertum-release-primary.pub --bundle SHA256SUMS.sigstore.json SHA256SUMS
```

(the attestation exists from 1.2.0). cosign then checks the log entry online.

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
- Make sure the release is 1.0.0 or later, and use the [older commands](#releases-before-130) for releases before 1.3.0.
- Take `trusted_root.json` from the current `main` branch: a timestamp authority that changed its certificate after your copy was taken adds an entry there.
- Otherwise do not use the download. Report it as described in the [security policy](https://github.com/Qertum/qertum/blob/main/SECURITY.md).

If a key is ever withdrawn, a GitHub security advisory and the release notes say so and name the releases it signed.
