# Requirements
- docker: Docker version 24.0.7, build afdd53b
- python: 3.10.13

## Installation

### Linux

To install Docker into development environments as non-interactively, run the following:

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh ./get-docker.sh
```

## Usage

To build the image:

```sh
docker build -t vitaa .
```

To run the sidecar container:

```sh
docker run --name vitaa -v config.json:/app/config.json -v out:/app/out --rm vitaa
```
