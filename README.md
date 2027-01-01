
# MarschallOS

A couple of images for me to learn how immutable distros work and how to build them.

Currently there are four images.

| Name | Info | Stability |
| ------ | ---------- | ---------- |
| marschallos-gnome | Fedora Silverblue + Gnome Extensions + Default & Advanced & GNOME-specific Flatpaks | Stable
| marschallos-kde | Fedora Kinoite + Default & Advanced Flatpaks | Stable
| marschallos-budgie | Fedora Budgie Atomic + Default & Advanced Flatpaks | Stable
| marschallos-sway | Fedora Sway Atomic + custom sway config, wofi, waybar + Default Flatpaks  | not stable, lots of bugs


## Applications

Following flatpaks are included:

### Default Flatpaks

  - io.github.kolunmi.Bazaar (system-wide)
  - com.github.tchx84.Flatseal (system-wide)
  - com.bitwarden.desktop
  - org.signal.Signal
  - org.videolan.VLC
  - md.obsidian.Obsidian
  - org.localsend.localsend_app


### Advanced Flatpaks

  - com.valvesoftware.Steam
  - com.discordapp.Discord
  - com.visualstudio.code
  - com.ranfdev.DistroShelf
  - com.todoist.Todoist
  - io.podman_desktop.PodmanDesktop

## GNOME-specific Flatpaks

  - com.rafaelmardojai.Blanket
  - org.gnome.Podcasts
  - dev.geopjr.Tuba
  - org.gnome.Solanum
  - org.gnome.Snapshot





This image is built with [BlueBuild](https://blue-build.org/). 

### Installation

To rebase an existing atomic Fedora installation to the latest marschallOS, replace "kde" with "gnome", "sway" or "budgie" if you wish to use another image.

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/simkcn/marschallos-kde:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/simkcn/marschallos-kde:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```


The `latest` tag will automatically point to the latest build. That build will still always use the Fedora version specified in the given recipe, currently version 45.

### ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

### Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/simkcn/marschallos-kde:latest
```
