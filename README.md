# Hello, direct nono pack

This demo uses a `package.json` manifest and a single nono profile in [packs/hello](packs/hello). GitHub Actions signs those files and publishes the same signed pack in two places. The repository folder includes the committed `.nono-pack.bundle`. The release asset includes the manifest, profile, and bundle in one archive.

## Pull and verify

Use a nono build that includes direct packs. The [CLI preview release](https://github.com/SequeI/nono-demo/releases/tag/cli-preview) provides the Linux ARM64 build used by this workflow. On other platforms, build the direct-packs CLI from the nono checkout.

```bash
repo=SequeI/nono-demo
issuer=https://token.actions.githubusercontent.com
signer="https://github.com/$repo/.github/workflows/publish-pack.yml@refs/heads/main"

# From the repository folder
nono pull --from "https://github.com/$repo/tree/main/packs/hello" \
  --as hello-folder --issuer "$issuer" --signer "$signer"

# From a release archive
nono pull --from "https://github.com/$repo/releases/latest/download/hello.tar.gz" \
  --as hello-release --issuer "$issuer" --signer "$signer"

nono pack verify @pack/hello-folder
nono pack verify @pack/hello-release
nono run --profile @pack/hello-release -- /usr/bin/true
```

You can also pull a checkout with `nono pull --from ./packs/hello --as hello-local --issuer "$issuer" --signer "$signer"`. To pin a specific release, use its versioned asset URL. The [first signed release](https://github.com/SequeI/nono-demo/releases/tag/hello-v0.1.0-1) includes `hello.tar.gz`. Run from a project directory of your choice. The example profile gives the sandbox read access to that working directory.

## Publish your own pack

1. Copy the two files from `packs/hello`. Give the pack a name and set the profile artifact's `install_as` to the same name. Add each file you want to ship to the manifest.
2. Run `nono pack sign ./packs/hello --keyless` in a GitHub Actions job with `id-token: write`. The [example workflow](.github/workflows/publish-pack.yml) uses `contents: write` to commit the bundle and upload the release. Its CLI download is pinned to the preview binary's SHA-256 digest.
3. Commit `.nono-pack.bundle` beside the files for folder installs. For release installs, upload a `.tar.gz` containing the manifest, declared files, and bundle. Use an uploaded release asset for the pack.
4. Give consumers the URL, expected OIDC issuer, and workflow identity. Update the repository and workflow path in the signer string when you copy this example. The example signs on `main`.

For local authoring with a key, run `nono trust keygen --id personal`, then `nono pack sign ./packs/hello --key personal`. Export the public key with `nono trust export-key --id personal --pem > publisher.pem` and pull with `--public-key publisher.pem`.
