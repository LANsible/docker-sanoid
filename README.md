# docker-sanoid

Minimal Alpine-based container image with [sanoid and syncoid](https://github.com/jimsalterjrs/sanoid) for ZFS snapshot management and replication.

## Image

```
lansible/sanoid
```

Built on every push via GitHub Actions. Renovate keeps the Alpine base and sanoid version up to date.

## Usage

The container needs access to the host's ZFS device, so run it privileged (or pass `/dev/zfs`):

```sh
docker run --rm --privileged \
  -v /etc/sanoid/sanoid.conf:/etc/sanoid/sanoid.conf:ro \
  lansible/sanoid sanoid --cron
```

Syncoid works the same way. Mount SSH keys for remote replication:

```sh
docker run --rm --privileged \
  -v ~/.ssh:/root/.ssh:ro \
  lansible/sanoid syncoid pool/data user@backup:pool/data
```

`sanoid.defaults.conf` ships in `/etc/sanoid/`. Provide your own `sanoid.conf` there.
