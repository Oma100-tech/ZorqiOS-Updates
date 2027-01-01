# ZorqiOS Updates

The public update channel for Zorqi Desktop on ZorqiOS.

Open **Settings → Updates** and choose **Check for updates**. Read the release notes, save your work and confirm installation. Restart when prompted. The updater checks the signature against the public key installed with your system.

For offline use, download `stable.zup` from this repository and select **Open update file** in Updates. The same checks run before installation.

## ZorqiOS 7.0 (07)

[Download the 7.0 upgrade for ZorqiOS 06](https://raw.githubusercontent.com/Oma100-tech/ZorqiOS-Updates/main/7.0/ZorqiOS-7.0-from-06.zip)

This ZIP adds Settings updates, desktop tools, a stopwatch and scheduled wallpapers to an installed 64-bit ZorqiOS 06 desktop. Take a VM snapshot first. Extract the ZIP, open Linux Shell inside the extracted ZorqiOS-7.0 folder and run `sudo bash update.sh`. Confirm with **y** and restart when complete. Open **Settings → Updates** to get 07.1.

SHA-256 `a406fde471f237410ac9b49ed860ab9dffbeef0a4274a9cb4d55b8b4bd7fcfda`

For 04 or 05 use the 07 update disc. A fresh installation requires the bootable ISO.

This channel updates Zorqi Desktop components. Use the Debian package manager for operating system packages and security updates.
