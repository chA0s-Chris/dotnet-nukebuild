![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/chA0s-Chris/dotnet-nukebuild/ci.yml?branch=main&label=Build&style=for-the-badge)
![Docker Image Version](https://img.shields.io/docker/v/chaos/dotnet-nukebuild/latest?label=Current&style=for-the-badge)
![Docker Image Version](https://img.shields.io/docker/v/chaos/dotnet-nukebuild/10?label=SDK%2010%20(LTS)&style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/chA0s-Chris/dotnet-nukebuild?style=for-the-badge)
![Docker Image Size (latest semver)](https://img.shields.io/docker/image-size/chaos/dotnet-nukebuild/latest?style=for-the-badge)
![Docker Pulls](https://img.shields.io/docker/pulls/chaos/dotnet-nukebuild?style=for-the-badge)
![GitHub](https://img.shields.io/github/license/chA0s-Chris/dotnet-nukebuild?style=for-the-badge)

# dotnet-nukebuild

A Linux-based Docker image intended to use with CI/CD servers for building .NET Core applications.

The image is tagged for the current .NET releases and is based on the corresponding official .NET SDK (Ubuntu flavor). 

## Tags

| Tags       | Status | SDK      | Runtime | Base            |
|------------|--------|----------|---------|-----------------|
| 11, latest | STS    | 11.0.101 | 11.0.1  | Ubuntu Resolute |
| 10         | LTS    | 10.0.405 | 10.0.16 | Ubuntu Noble    |

## Additional software

* Docker CLI 29.10.1
* kubectl 1.37.3
* [nuke](https://nuke.build) 10.1.0 as global tool
* [Fallout](https://fallout.build) 10.5.0 as global tool
* Azure Artifacts Credential Provider
* docker pushrm 1.9.0 ([Docker Push Readme](https://github.com/christian-korneck/docker-pushrm))
* git 2.53.0
* git-lfs 3.8.1
* .NET Aspire SDK
* Node.js 24.23.0

## NUKE and Fallout

NUKE is no longer maintained. [Fallout](https://fallout.build), its hard-fork successor, is
installed next to it, so each repository can switch on its own schedule: run `nuke` for a build
project that references NUKE and `fallout` for one that references Fallout. To move a build over,
follow Fallout's
[migration guide from NUKE](https://github.com/Fallout-build/Fallout/blob/develop/docs/Migration/from-nuke.md).

## Get The Image

```bash
docker pull chaos/dotnet-nukebuild:latest
```

Or visit the [chaos/dotnet-nukebuild page](https://hub.docker.com/r/chaos/dotnet-nukebuild) on **docker hub**.

## Versioning

Since .NET 6 the major version of this image will always correspond to the .NET SDK version included.

## Preview/RC

There is currently no preview/RC version of .NET available.

## License

[MIT](https://github.com/chA0s-Chris/dotnet-cakebuild/blob/master/LICENSE)