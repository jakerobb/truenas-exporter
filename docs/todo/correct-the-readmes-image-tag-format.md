# Correct the README's image tag format

The last line of [README.md](../../README.md#building) says that each image pushed to Docker Hub is "tagged `latest`
and `YYYYMMDD`". The publish workflow tags each one with a UTC timestamp down to the second:
[`docker-publish.yml`](../../.github/workflows/docker-publish.yml) runs `date -u +%Y%m%d%H%M%S`, so tags look like
`20261226045322`. Someone pinning a version from the README looks for a tag that doesn't exist.

The other Go repos already say this correctly. nut-relay's README, for example, says "Each publish is tagged `latest`
and with its own UTC timestamp, `YYYYMMDDHHMMSS`".

## Fix

Change the sentence to say that each publish is tagged `latest` and with its own UTC timestamp, `YYYYMMDDHHMMSS`, with
an example tag.

## Check

`grep -n "YYYYMMDD\b" README.md` finds nothing, and the README's tag format matches the `date` format in
`docker-publish.yml`.
