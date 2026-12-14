# service-nvcsi-restcam

![license](https://img.shields.io/github/license/open-horizon-services/service-nvcsi-restcam)
![architecture](https://img.shields.io/badge/architecture-arm64-green)
![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-nvcsi-restcam)
![version](https://img.shields.io/badge/version-1.0.0-blue.svg)

## Description

A REST camera service for MIPI CSI cameras attached to an NVIDIA Jetson.
The container (`nvcsirestcam.py`, Flask on port 80) invokes the host's
`nvgstcapture-1.0` binary to capture a still image from the CSI camera and
serves it over HTTP `GET /`. It uses the same service name (`restcam`) as
the `fswebcam`-based [service-restcam](https://github.com/open-horizon-services/service-restcam)
so it can be used as a drop-in replacement on Jetsons. This repo contains
no `service.json`/`pattern.json`, so it is used as a local container (the
Makefile has no `publish-service`/`publish-pattern` targets).

## Prerequisites

- An NVIDIA Jetson with a MIPI CSI camera, plus Docker on the host.
- Host `nvgstcapture-1.0`, the NVIDIA Argus camera daemon socket
  (`/tmp/argus_socket`), and `/usr/lib/aarch64-linux-gnu` — all bind-mounted
  into the container by the `run`/`dev` targets (see the Makefile header).
- Optional, to publish/run through Open Horizon: a management hub and the
  `hzn` CLI. Local build/run below does not require them.

## Installation

```shell
git clone https://github.com/open-horizon-services/service-nvcsi-restcam.git
cd service-nvcsi-restcam
export DOCKER_HUB_ID=<your Docker Hub id>   # defaults to "ibmosquito" in the Makefile
make build                                  # builds Dockerfile.arm64 (ARCH=arm64 on Jetson/aarch64)
```

Only `Dockerfile.arm64` exists in this repo, matching the Jetson target.

## Usage

```shell
make run      # start container `restcam` on cam-net, host loopback 127.0.0.1:8888 -> container :80
make test     # curl http://localhost:8888/ > ./test.jpg
make timetest # retrieve 10 images back-to-back
make stop     # remove the running container
make clean    # remove container, image, and the cam-net network
make dev      # restart nvargus-daemon, then run interactively with this directory mounted at /outside
```

Other containers on the `cam-net` bridge network can reach the camera at
`http://restcam/` (container port 80).

## Advanced Details

Camera capture is configured with environment variables read by
`nvcsirestcam.py` (defaults in parentheses; pass via the `run`/`dev`
targets in the Makefile):

| Variable | Meaning | Default |
| --- | --- | --- |
| `CAM_SOURCE` | `nvgstcapture-1.0` `--camsrc` (0=v4l2, 1=csi, 2=videotest, 3=eglstream) | `1` |
| `CAM_ORIENTATION` | `--orientation` (0-3) | `0` |
| `CAM_RES` | `--image-res` resolution index (2-12) | `4` |

Makefile targets: `build`, `run`, `dev`, `test`, `timetest`, `stop`,
`clean`, plus the inlined `check-dockerhubid` guard. The Makefile is
self-contained: architecture comes from `hzn architecture` (falling back
to `uname -m`), with no external check/helper files.

## License

Apache-2.0 — see [LICENSE](LICENSE).

## Authors

Repository maintainers (see [MAINTAINERS.md](MAINTAINERS.md)):

| Name | GitHub | email |
| --- | --- | --- |
| Troy Fine | t-fine | <troy.fine@ibm.com> |
| John Walicki | johnwalicki | <walicki@us.ibm.com> |
