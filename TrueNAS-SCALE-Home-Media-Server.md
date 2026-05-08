TrueNAS SCALE Home Media Server

Final Edition — Complete Beginner-Friendly Build

ZFS · Real-Debrid · Tailscale · Self-Healing · Remote Access

Jellyfin · Navidrome · Immich · Sonarr · Radarr · Lidarr · Bazarr · Seerr

Important

This guide is now reference documentation.

Use the script-first workflow in README.md for the actual install files. In particular, do not copy the historical docker-compose.yml block in Part 6 for a new setup; the generated /mnt/apps/scripts/docker-compose.yml from install.sh is the maintained version. This guide remains useful for hardware choices, TrueNAS UI context, and first-time app setup screens.

Note

🎯 What you will have when you finish this guide

🎬 Movies and TV — open Seerr on your phone, tap Request. The movie plays in Jellyfin within 2 minutes via Real-Debrid, and downloads locally in the background. 🎵 Music — your own private Spotify. Add an artist once in Lidarr, get every album downloaded and available in Symfonium or Substreamer on your phone. 📷 Photos — your phone photos back up automatically when on WiFi. Search by face, object, or date. Works like Google Photos but on your own drives. 🌍 Remote access — all apps reachable from anywhere via Tailscale. No port forwarding. No domain name. No monthly cost beyond the NAS itself. 🛡️ Self-healing — ZFS snapshots, nightly config backups, virus scanning, health checks. Resilient to drive failure and accidental mistakes. 📱 Plays on phone, Apple TV, Samsung, Android TV, Fire TV, Roku, Chromecast, and any web browser.

Note

How to use this guide

1. Read one part at a time. Do only the steps in that part. 2. Do not skip ahead unless the guide tells you to. 3. If a step says "in the TrueNAS Shell" — click the >_ icon in the top-right corner of the TrueNAS web page. A black command window opens. 4. If a step says "in the TrueNAS web page" — that means clicking buttons in your browser. 5. Every code block is safe to copy and paste in full. Do not retype — paste. 6. If you feel unsure, stop and re-read the step before pressing anything. Slow is safe.
Contents

    [Part 0 — Understand What You Are Building](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-0--understand-what-you-are-building)
    [Part 1 — Hardware](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-1--hardware)
    [Part 2 — Install TrueNAS Community Edition](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-2--install-truenas-community-edition)
    [Part 3 — Create Storage Pools](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-3--create-storage-pools)
    [Part 4 — Create Datasets and Folders](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-4--create-datasets-and-folders)
    [Part 5 — Remote Access: Tailscale First](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-5--remote-access-tailscale-first)
    [Part 6 — The Docker Stack](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-6--the-docker-stack)
    [Part 7 — ZFS Snapshots](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-7--zfs-snapshots)
    [Part 8 — Maintenance Scripts](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-8--maintenance-scripts)
    [Part 9 — First-Time App Setup](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-9--first-time-app-setup)
    [Part 10 — Phone and TV App Setup](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-10--phone-and-tv-app-setup)
    [Part 11 — How Everything Works Together](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-11--how-everything-works-together)
    [Part 12 — Optional Webhook Alerts](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-12--optional-webhook-alerts)
    [Part 13 — Real-Debrid + Zurg + rclone (Phase 2)](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-13--real-debrid--zurg--rclone-phase-2)
    [Part 14 — Monthly Update Process](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-14--monthly-update-process)
    [Part 15 — Recovery Scenarios](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-15--recovery-scenarios)
    [Part 16 — Troubleshooting](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-16--troubleshooting)
    [Part 17 — Changing Settings](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-17--changing-settings)
    [Part 18 — Quick Reference](https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-18--quick-reference)