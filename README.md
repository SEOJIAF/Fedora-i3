CONFIG
Exact files under ~/.config. These are the truth.
Versioned. Diffable. Portable.

PACKAGES
Reproducibility, not backup.

Generate Fedora list:

rpm -qa --qf "%{NAME}\n" | sort > packages/fedora.txt


Generate Flatpak list:

flatpak list --app --columns=application | sort > packages/flatpak.txt


Restore:

sudo dnf install $(cat packages/fedora.txt)
flatpak install $(cat packages/flatpak.txt)


SCRIPTS
Glue. Zero magic.

Example install-packages.sh:

#!/bin/sh
sudo dnf install $(cat packages/fedora.txt)


SYSTEM
Small, explicit things that don’t belong in .config.

What this gives you:

• New machine → identical environment in minutes
• Migration experiments without fear
• Clean diff between X11 and Wayland configs
• No snowflake system state
• No guessing what you changed

What this is NOT:

• Not a backup
• Not a snapshot
• Not a replacement for snapper

Final model:

• snapper → rollback
• git → intent
• package lists → parity

That combination is stable, auditable, and future-proof.
