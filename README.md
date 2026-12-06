# selkies-layers

Prebuilt, patched kwin for the LinuxServer.io KDE images (webtop `*-kde`,
kali-linux).

Images live at `ghcr.io/linuxserver/selkies-layers`.

## Layers

| Layer | Contents | Distros |
| --- | --- | --- |
| `kwin` | patched `libkwin.so.6.*` and the kwin `screencast.so` plugin, built from the distro's own kwin source package so it matches the packaged version. The patches keep per-output `kde_output_device_v2` globals and nested virtual outputs working for multi-monitor, and on kwin 6.8 let a GPU-less nested kwin render on llvmpipe into memfds and present them to the host over `wl_shm` | alpine, arch, fedora, ubuntu, kali |

Every file inside a layer image sits at its final path, so downstream usage is
a single copy:

```dockerfile
# Dockerfile (amd64)
COPY --from=ghcr.io/linuxserver/selkies-layers:amd64-alpine325-kwin / /

# Dockerfile.aarch64
COPY --from=ghcr.io/linuxserver/selkies-layers:arm64v8-alpine325-kwin / /
```

## Tags

Per layer three tags are pushed:

```
ghcr.io/linuxserver/selkies-layers:amd64-alpine325-kwin
ghcr.io/linuxserver/selkies-layers:arm64v8-alpine325-kwin
ghcr.io/linuxserver/selkies-layers:alpine325-kwin        # multi-arch manifest
```

Current bases:

| distro | version | tag base |
| --- | --- | --- |
| alpine | 3.24 | `alpine324` |
| alpine | 3.25 | `alpine325` |
| arch | arch | `arch` |
| ubuntu | resolute | `ubunturesolute` |
| fedora | 44 | `fedora44` |
| fedora | 45 | `fedora45` |
| kali | kali | `kali` |

A distro can list several versions in `bases.yml` (`alpine: ["3.24", "3.25"]`)
to publish both while consumers move from one release to the next. Each version
gets its own tag base and its own `patches/<distro>/<version>/` tree; the
Dockerfile takes the version from `DISTRO_VERSION`. Alpine 3.24 ships kwin 6.6
and Alpine 3.25 ships kwin 6.8, so their kwin patch sets differ. Fedora 44 and
45 ship the same kwin, so their patch trees are identical copies.

## Building locally

```
./build.sh alpine325 kwin              # native arch, loads into local docker
                                       # (multi-version distros are named by tag base)
./build.sh fedora45 kwin arm64         # cross build via qemu
./build.sh arch kwin amd64 --push      # push the arch tag
python3 scripts/matrix.py              # print the full matrix as JSON
```
