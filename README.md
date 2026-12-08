# nomad-north
Repository to build jupyterhub image for NORTH.

## Images and releases

[docker-publish.yml](.github/workflows/docker-publish.yml) builds two images,
`ghcr.io/fairmat-nfdi/nomad-north` and `ghcr.io/fairmat-nfdi/nomad-north-k8s`:

| trigger | image tag |
|---|---|
| push to `develop` | `develop` |
| push to `release/X.Y.Z` | `X.Y.Z-rc` |
| PR to `main` | built, not pushed |
| tag `vX.Y.Z` on `main` | `X.Y.Z` (via release.yml) |

Pushing a `vX.Y.Z` tag on `main` runs [release.yml](.github/workflows/release.yml):
it checks that the tag is on `main`, publishes and signs the `X.Y.Z` images and
then creates the GitHub release `vX.Y.Z`. It is safe to re-run: the images are
pushed again and an existing release is left as it is.
