# Desktop Pet releases

Installers for Desktop Pet, a cartoon pet that lives along the bottom of the Windows desktop. Windows 10 and 11 only.

- **New PC:** download `Desktop-Pet-Setup-<version>.exe` from the [latest release](https://github.com/Jacobstambaugh/desktop-pet-releases/releases/latest) and run it.
  - The installer isn't code-signed, so Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.
  - With Smart App Control **On**, Windows blocks it and offers no way past.
- **Already installed (version 1.1.0 or later):** nothing to do. Desktop Pet checks this page a few times a day, downloads a new version in the background, and installs it while you're away from the PC.

## For the maintainer

- Releases come from the private code repo with `npm run release`. Each needs three files: the installer, its `.blockmap` and `latest.yml`.
- Keep this repo public. Installed copies can't download from a private repo.
- Don't change the files of a release that's already out. Installed copies refuse a download whose checksum doesn't match `latest.yml`.
