# Multi-platform image assemble

A GitHub Action that combines per-platform images, pushed by digest by
separate build jobs, into one multi-platform image and tags it via
`docker buildx imagetools create`. It downloads the digest artifacts of the
current workflow run, logs in to the registry and creates every tag in a
single step. Transient registry errors are retried: a failed login once after
30 seconds, a failed assemble up to twice with growing pauses.

It replaces the `assemble` job pattern duplicated across this account's
image repositories (e.g.
[its-me/image-workflow](https://github.com/its-me/image-workflow)'s
`workflow.yaml`), and pairs with
[its-me/action.image.mirror](https://github.com/its-me/action.image.mirror),
which copies the result to other registries.

It needs no Docker daemon or buildx builder, so it runs on `ubuntu-slim`.

## Usage

Each build job pushes its platform image by digest and uploads the digest
as an empty file named after it (without the `sha256:` prefix):

```yaml
build:
  # ... matrix over platforms ...
  steps:
    # ...
    - name: Build and push by digest
      id: build
      uses: docker/build-push-action@v7
      with:
        platforms: ${{ matrix.platform }}
        outputs: type=image,name=ghcr.io/its-me/workflow,push-by-digest=true,name-canonical=true,push=true

    - name: Export digest
      env:
        DIGEST: ${{ steps.build.outputs.digest }}
      run: |
        mkdir -p /tmp/digests
        touch "/tmp/digests/${DIGEST#sha256:}"

    - name: Upload digest
      uses: actions/upload-artifact@v7
      with:
        name: digest-${{ env.PLATFORM_PAIR }}
        path: /tmp/digests/*
        if-no-files-found: error
        retention-days: 1

assemble:
  name: Assemble in GHCR
  needs: build
  runs-on: ubuntu-slim
  permissions:
    contents: read
    packages: write
  steps:
    - uses: its-me/action.image.assemble@v1
      with:
        image: ghcr.io/its-me/workflow
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        pattern: digest-*
        tags: 1.2.3 latest
```

`actions/download-artifact` only lists the first 1000 artifacts of a run, so
in larger runs a pattern can silently miss platforms and publish an
incomplete image. Pass the platforms and the artifact name prefix instead:
each digest artifact (`<prefix>-<platform with / replaced by ->`) is then
fetched by its exact name through the API, retried on transient errors, and
a missing one fails the step. The job needs `actions: read` for this:

```yaml
assemble:
  needs: [resolve-platforms, build]
  runs-on: ubuntu-slim
  permissions:
    contents: read
    packages: write
    actions: read
  steps:
    - uses: its-me/action.image.assemble@v1
      with:
        image: ghcr.io/its-me/python
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        prefix: base-digest
        platforms: ${{ join(fromJSON(needs.resolve-platforms.outputs.matrix).include.*.platform, ' ') }}
        tags: ${{ inputs.tags }}
```

## Inputs

| Name           | Description | Default |
| -------------- | ----------- | ------- |
| `image`        | Image repository the per-platform images were pushed to by digest and the tags are created in, e.g. `ghcr.io/its-me/workflow`. The registry to log in to is derived from the first path segment: it's treated as a hostname (and logged in to) when it contains a `.` or `:` or is `localhost`, otherwise the image is assumed to be on Docker Hub. | _(none)_ |
| `username`     | Username for logging in to the registry. | _(none)_ |
| `password`     | Password or token for logging in to the registry. | _(none)_ |
| `tags`         | Whitespace-separated list of tag names to create. | _(none)_ |
| `pattern`      | Glob pattern of the digest artifacts to download from the current workflow run, e.g. `digest-*`. Only the first 1000 artifacts of a run are considered. Set either `pattern` or `platforms`. | `''` |
| `platforms`    | Whitespace-separated list of platforms, e.g. `linux/amd64 linux/arm64`, whose digest artifacts `<prefix>-<platform with / replaced by ->` are downloaded by exact name. Requires `prefix` and `actions: read`. Set either `pattern` or `platforms`. | `''` |
| `prefix`       | Name prefix of the digest artifacts downloaded for `platforms`, e.g. `digest`. | `''` |
| `github-token` | Token used to download the digest artifacts for `platforms`. | `${{ github.token }}` |

## Outputs

| Name     | Description |
| -------- | ----------- |
| `digest` | Digest of the assembled multi-platform image. |

## License

[MIT](LICENSE)
