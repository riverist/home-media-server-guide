# The Low-Maintenance Home Media Server

A practical, AI-assisted guide to building a private [Jellyfin](https://jellyfin.org/) media server that organizes **lawfully authorized** downloads automatically and keeps working without a daily-use computer.

The goal is a hands-free media pipeline: paste an authorized [magnet link](https://bittorrent.org/beps/bep_0009.html) or [torrent file](https://bittorrent.org/beps/bep_0003.html) into a private browser-based download page and walk away. Your home server downloads the file with [qBittorrent](https://www.qbittorrent.org/), identifies and names it, preserves subtitles, moves it into the appropriate library, and makes it available in Jellyfin for streaming on a TV, phone or computer. No manual file transfers or renaming, and your everyday PC can be switched off. Only exceptions that need your judgment should interrupt the workflow.

> **Legal use only:** Download and share only material you have the legal right or permission to receive and distribute. A VPN does not make unauthorized downloading legal. This project does not recommend or provide unauthorized sources.

## Start here

1. Create a new, private project in your AI assistant named **Home Media Server**.
2. Give it this message:

   > Use this guide to create my personalized, interactive local home media server setup: https://github.com/riverist/home-media-server-guide

   Your AI should read [GUIDE.md](GUIDE.md) in full, including the questionnaire and AI implementation instructions. If it cannot access the repository, download the guide and attach it to your project.
3. Open the interactive setup guide your AI creates locally. Answer the remaining hardware, storage, network, VPN, playback and budget questions. Review its recommendations and approve the actual installation.
4. Keep using that project for setup, verification, maintenance and troubleshooting.

A computer-connected AI or coding agent is best for hands-free work. A chat-only assistant can plan and generate files but cannot install or verify software on your server without access.

## What's inside the guide?

- A comprehensive setup questionnaire, with alternatives for different hardware, storage, operating systems and networks.
- A proposed maintainable baseline: dedicated [Debian Linux](https://www.debian.org/) host, direct-attached storage, independent services and optional private remote access.
- Step-by-step installation and safety prerequisites, with official documentation links.
- Download completion, media organization, subtitles, metadata, storage reservation, safe cleanup and Jellyfin indexing.
- Automatic startup and recovery, independent control and monitoring, backups, and end-to-end acceptance tests.
- Practical lessons learned from an actual home-server setup.
- Instructions for the AI to create a **private local interactive wizard**, persist progress, keep secrets out of project files, and verify the result.

## Read the full guide

**[Open the complete setup guide →](GUIDE.md)**

This is a design and implementation guide, not a universal installer or a claim that the recommended new architecture has already been tested on your equipment. The AI should adapt it to actual inventory, obtain necessary approvals, and verify the setup on the actual server.

Keep your own deployment configuration, credentials and private network information in a separate private project. Do not commit them here or include them in issue reports.
