## Requirements

- [Docker (version 24.0.7, build afdd53b, or above)](https://docs.docker.com/engine/install/)

## Installation

### Windows

Follow the instructions on https://docs.docker.com/desktop/install/windows-install/.

### Linux

To install Docker into development environments as non-interactively, run the following:

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh ./get-docker.sh
```

### Mac

Follow the instructions on https://docs.docker.com/desktop/install/mac-install/.

## Usage

To build the image:

```
docker build -t vitaa .
```

To run the sidecar container:

```
docker run --name vitaa -v config.json:/app/config.json -v out:/app/out --rm vitaa
```
