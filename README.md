# Overview

Docker Compose for Staker Console

Meant to be used with [central-proxy-docker](https://github.com/yorickdowne/central-proxy-docker) for traefik
and Prometheus remote write; use `:ext-network.yml` in `COMPOSE_FILE` inside `.env` in that case.

If you want the web port exposed locally, use `web-shared.yml` in `COMPOSE_FILE` inside `.env`.

## Quick Start

The `./scond` script can be used as a quick-start:

`./scond install` brings in docker-ce, if you don't have Docker installed already.

`cp default.env .env`

`nano .env` and adjust variables as needed, particularly `CL_NODE`

`./scond up`

## Changing networks or project ID

Use exactly one of `hoodi-network.yml`, `mainnet-network.yml` or `both-network.yml` in `COMPOSE_FILE` inside `.env`.

The AppKit project ID and the network URLs are built into the app. After changing any of them, or the network file, run
`docker compose build staker-console` and then `./scond up`.

nginx in the console container serves the app, and forwards `/api/hoodi/` and `/api/mainnet/` to `HOODI_API_URL` and
`MAINNET_API_URL` when the chosen network file uses them.

## Software update

To update the software, run `./scond update` and then `./scond up`

## Customization

`custom.yml` is not tracked by git and can be used to override anything in the provided yml files. If you use it,
add it to `COMPOSE_FILE` in `.env`

## Version

Staker Console Docker uses a semver scheme.

This is Staker Console Docker v1.0.0
