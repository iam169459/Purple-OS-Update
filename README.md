# Purple-OS-Update

The official OTA update channel for Purple OS. This repository holds
everything the in-kernel update manager and app store download:
the update manifest, the next kernel, and the app store catalog.

## Layout

```
manifest.txt            version:/url:/size:/sha256: for the latest kernel
manifest-test.txt       same payload, bumped version for OTA testing
kernel-0.9.0.elf        the current update payload (kernel ELF, sha256-verified)
kernel-0.8.0.elf        previous payload, kept for rollback/testing
apps/catalog.txt        app store listing (one line per app)
apps/hello.elf          installable apps
apps/primes.elf
```

The repo root is the mirror docroot: the shipped `manifest.txt` points
at `kernel-0.9.0.elf` via `raw.githack.com` (which serves this repo's
`main` branch over plain HTTP), and the app store joins the manifest's
directory with `/apps/...`.

## How the OS consumes this

The update manager lives in the kernel (`kernel/update.c` in
[iam169459/Purple-OS](https://github.com/iam169459/Purple-OS)). At boot
it fetches `manifest.txt`, compares versions, and downloads +
sha256-verifies the payload into the inactive A/B slot. `update install`
applies it; a bad kernel is rolled back automatically.

Purple OS only speaks plain HTTP today (no TLS), so GitHub's HTTPS
serving cannot be used directly from the kernel. Clone this repo and
serve it with the included mirror server:

```
git clone https://github.com/iam169459/Purple-OS-Update
python3 scripts/mirror.py 8017 Purple-OS-Update
```

(`scripts/mirror.py` ships with Purple OS and supports the HTTP Range
requests the downloader uses.)

- **Under QEMU** (user-mode networking): the host is `10.0.2.2`. The
  shipped `manifest.txt` points at `raw.githack.com` (needs internet);
  to update from a local mirror instead, override the source first:

  ```
  update source http://10.0.2.2:8017/manifest.txt
  update check
  update install
  reboot
  ```

- **On real hardware**: the guest and the mirror share your LAN, so edit
  the `url:` line in `manifest.txt` to your mirror host, or run
  `update source http://<mirror-host>:8017/manifest.txt` on the machine —
  the payload URL must stay plain `http://`.

The chosen source is saved in PurpleFS (`/etc/update-source`) and
survives reboots.

## Publishing an update

1. Build Purple OS (`make` in the Purple-OS repo) and bump
   `PURPLE_VERSION_STR` in `kernel/update.h`.
2. Copy the new `build/kernel.elf` here as `kernel-<version>.elf`,
   then update `manifest.txt` (`version:`, `url:`, `size:`, `sha256:`).
3. Add or update apps under `apps/` and list them in
   `apps/catalog.txt`.
4. Commit and push to `main` — mirrors just `git pull` to pick it up.
