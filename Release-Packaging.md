Use the _make-release.sh_ script to build target releases.

_make-release.sh_ now takes -**-platforms**, which accepts amd64, arm64 or both.

For example:

`````
scripts/make-release.sh v1.2 --build --platforms amd64    # amd64 only
scripts/make-release.sh v1.2 --build --platforms arm64    # arm64 only
scripts/make-release.sh v1.2 --build                      # both (default)
`````

The option limits both the --build buildx step and the images saved into the package. An amd64-only release contains only oktopus-images_amd64_*.tar.