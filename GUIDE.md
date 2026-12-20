# The Low-Maintenance Home Media Server

*A practical, AI-assisted setup guide for home movies, TV, music and authorized downloads | December 2026*

> **LEGAL USE ONLY:** This guide is for public-domain, open-licensed, personally created or otherwise lawfully authorized media. Download and share only material you have permission to distribute or receive. A VPN does not make unauthorized downloading legal. You are responsible for compliance with applicable laws and license terms.

## Start here: create your own AI project

1. Create a new project in your AI assistant called Home Media Server. Keep the project private and use it for all setup, decisions, configuration notes and troubleshooting.

2. Give your AI the link to this repository and ask it to follow this guide. It should read this entire file, including Section 9. If the AI cannot access GitHub, download this Markdown guide and attach it to the project.

3. Use a computer-connected AI or coding agent if you want hands-free installation. A chat-only assistant can create the guide and explain the work, but cannot execute or verify server commands without access.

Example of all you need to say:

Use this guide to create my personalized interactive local home media server setup: https://github.com/riverist/home-media-server-guide

4. Open the local guide, answer remaining questions, review the recommended architecture and approve setup. Return to this same project whenever you need help, rather than starting a new conversation with no history.

## 1. What we're building

Imagine a private streaming service for your household. You choose a legitimate media file, [torrent](https://bittorrent.org/beps/bep_0003.html) or [magnet link](https://bittorrent.org/beps/bep_0009.html), add it from a browser, and walk away. A computer in your house downloads it, organizes it and puts it into [Jellyfin](https://jellyfin.org/). Your television, phone and laptop can browse and play the new item. The computer you used to submit the link can be turned off.

This is a blueprint informed by several weeks of real-world server troubleshooting. The individual technologies are established; the simplified combination below is a proposed new installation, not a claim that it has already been tested on your computer. Your setup assistant must verify the whole chain before calling it finished. Download, distribute and share only content you have the rights or permission to use. [BitTorrent](https://bittorrent.org/beps/bep_0003.html) is a transport, not a source of permission.

### How it works

1. Your phone or PC opens the server's private download page and adds an authorized link or torrent file.

2. [qBittorrent](https://www.qbittorrent.org/) downloads to an isolated working folder on the server itself.

3. A small local organizer examines completed jobs, matches the media, preserves subtitles and publishes it to the appropriate library.

4. Jellyfin detects or scans the new files, retrieves metadata and displays the item in the correct library.

5. The organizer confirms publication, safely removes redundant staging data according to your retention settings, and reports any exceptions.

6. A lightweight monitor checks capacity, storage mounts, VPN (if used), the download client, organizer and Jellyfin. The system restarts ordinary failed services and tells you about problems it cannot recover from.

The goal is not literally zero maintenance. A drive can fail; a provider can require new credentials; a torrent may have no peers; a film can be mislabeled. The goal is that normal days need no administration, and uncommon failures produce one clear explanation rather than a cascade of other failures.

### What you need to get started

- A computer you can leave running, a working Ethernet connection and adequate power.
- Identified system and media storage, verified independent backups of existing data, and a spare USB installer if changing the OS.
- A regular computer or phone to control the server and at least one actual playback device.
- A password manager, access to your home router for DHCP reservation if necessary, and an AI assistant that can actually operate a connected computer. Optional: a compatible commercial VPN account, a [Tailscale](https://tailscale.com/) account, and subtitle-provider credentials.
- A private place to preserve the configuration and recovery instructions. No permanent paid subscription to Jellyfin is required.

## 2. Before installing anything: the setup questionnaire

Give the following questions to your AI setup assistant. It should inspect the machine and network itself wherever it has access, fill in answers it can discover, then ask you only for unresolved decisions. Do not decide on a server platform until this inventory is complete.

### A. Hardware and operating system

- What computer(s) do you have available? Manufacturer and exact model, processor, RAM, graphics hardware, internal SSD/HDD model and usable capacity.
- Is one machine spare and available 24/7? Does it have a functional display or an external monitor, Ethernet, adequate cooling and reliable power?
- What operating system and version is installed now? Is this computer used for work, school, gaming or anything that cannot be interrupted?
- Can the server boot without a screen, keyboard or interactive sign-in? Can it restart after a power failure? Is sleep disabled when on AC? Is a UPS available?
- Which disks are safe to use or erase? Which contain documents, pictures, game saves, existing media or an operating system that must be preserved? Are there encryption or recovery keys? Have independent backups been verified?
- Are you willing to install a new OS on a dedicated drive, or must the machine remain Windows/macOS? Can the AI actually execute commands on it?

### B. Storage and library

- List every internal, external and network drive: manufacturer, capacity, filesystem, connection (NVMe/SATA/USB/NAS), free space and intended role.
- Where are the movies, shows, music and other existing media today? Are there duplicates, alternate cuts, embedded/external subtitles, partial downloads or important custom tags and playlists?
- Roughly how many titles/albums are there? How quickly will they grow? Do you want Blu-ray-quality HD, 4K HDR, or mostly smaller 1080p copies?
- What is the largest single file or collection you expect to add? How many large downloads should be allowed at once? Do you intend to retain completed source files for sharing, or only as long as needed under the applicable sharing rules?
- Is replacing an existing lower-quality copy acceptable? Would you keep theatrical and director's cuts separately? Who should approve ambiguous matches?
- How much space can be reserved for backup and temporary data? Which files are irreplaceable? Where will the separate physical backup live?

### C. Internet, router and VPN

- What router/mesh/ISP equipment do you have? Is Ethernet available at the server location? What LAN speed and measured internet download/upload rates do you get there?
- Are there existing router USB shares, NAS folders, SMB mounts, port forwards, guest networks or firewalls? Do any other household services rely on them?
- Do you have a commercial VPN already? Which provider, plan, supported Linux configuration and protocol? Does it allow your intended lawful P2P use? Is it required for your privacy preferences, and can the provider authenticate a headless device without your daily login?
- Does the VPN need to protect only the download client, or is there another reason to tunnel the entire host? (For this server, protecting only that client is the simpler default.)
- Do you want playback away from home? If so, which people and devices need access? Can they install a private network app? Are their accounts separate?
- Which devices should be able to administer the server, as distinct from those allowed to stream? Is a second trusted local management computer available?

### D. What you want to watch and hear

- What exact TV models, streaming sticks, phones, tablets and computers will be players? Which OS and Jellyfin app do they support?
- How many simultaneous streams? Primarily at home or also elsewhere? Do you want 4K HDR/Dolby Vision, surround sound or lossless music? Identify your receiver/soundbar if applicable.
- Do you prefer English subtitles automatically on? Forced or full subtitles, accessibility captions, preferred audio languages? Do you already have a legitimate subtitle-provider account?
- Which library types matter: movies, television, music, family videos, audiobooks? Are poster art, music artwork, lyrics and watched history important?

### E. Automation, budget and access

- Is the goal manual selection of a link followed by automatic import, or manually adding files you already own? Do you want both? Do not assume automated web searching or downloading is wanted.
- How much are you willing to spend, if anything, on hardware, drives, electricity, UPS or optional services? Start with what you already own.
- Who will be responsible for the occasional approval, disk replacement or credential renewal? Where should a genuine failure notification go? Do you want daily summaries or only actionable errors?
- Do you have a password manager? Can the AI work on a connected LAN computer and securely authenticate to the server? Is a private [Git](https://git-scm.com/) repository available for sanitized configuration and maintenance notes?
- Are other services planned (home automation, games, photos or backups)? This determines whether virtualization is justified.

Once answered, the assistant should give you a one-page inventory, recommended architecture, storage budget, what it will install, what it will not touch, and the specific approvals it needs. A missing detail should not stop independent work.

## 3. What I would build from scratch

### The recommended starting point

One dedicated, wired computer running [Debian](https://www.debian.org/) stable (or another currently supported Linux distribution the owner already knows). Run Jellyfin, a headless qBittorrent server and, only if needed, an isolated VPN using containers managed by [Docker Compose](https://docs.docker.com/compose/). Tailscale is optional for private remote playback. Keep the organizer and monitoring small and local. Use native packages instead if these provide the same verified isolation and easier maintenance on your machine.

A container is a packaged application with its own dependencies; Compose describes the applications and their settings in a reproducible configuration file. It is not a separate virtual computer for every app.

- An ordinary 64-bit spare PC can be enough for a small household. As a planning starting point, 8 GB RAM is reasonable for light use; 16 GB gives more margin. Existing working hardware should be tested before buying anything.
- A 250–500 GB SSD is a reasonable starting system/data-config drive. Put the OS, application settings and bounded transcoding cache here, not the whole movie collection.
- Use a directly attached data disk with enough room for the library AND in-progress downloads. A 4–8 TB disk is a useful starting example for an expanding movie library, not a requirement. Size it from the questionnaire. A good existing disk may be all you need.
- Prefer a modern integrated GPU that supports the codecs your clients need if transcoding is likely. A recent Intel system with Quick Sync is one reasonable candidate; AMD and other GPUs can also work with supported acceleration. Exact codecs, drivers and HDR handling matter more than brand. See [Jellyfin hardware selection](https://jellyfin.org/docs/general/administration/hardware-selection/) and [hardware acceleration](https://jellyfin.org/docs/general/administration/hardware-acceleration/).
- Keep a separate backup device for settings, databases and irreplaceable media. A second partition, a hardlink, a snapshot on the same drive, or RAID alone is not a backup.

### Why not copy the original multi-VM setup?

A media-only server does not need a hypervisor, Windows desktop, router file share, separate download VM, separate Jellyfin VM and inter-VM transfer service. Each new network hop and storage boundary is another failure point. A single Linux host with service-level separation is simpler to install, repair, back up and reboot. Its limitation is that a host or disk failure still affects everything on that host; protect the data and test recovery.

If the existing host already runs [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) for home automation or game servers, keep it rather than needlessly rebuild it. Consider one dedicated media guest with a locally mounted/passed-through data disk, not separate guests for every media task. Keep existing services separate. Proxmox is useful for deliberate VM isolation and backup management, but requires more administration and recovery paths. [Proxmox documentation](https://pve.proxmox.com/pve-docs/).

Already own a NAS with a well-supported app/container platform? Use it if hardware playback and the storage paths pass the tests. If Windows must remain, install supported native services on the always-on machine and give the downloader a dedicated local disk and proven application-specific network policy; Docker Desktop/WSL introduces more moving parts. Do not make the daily-use desktop a required participant.

### Storage layout: one data filesystem for the pipeline

Example (the assistant will select your actual disk and mount paths):

/srv/media-data/downloads/working

/srv/media-data/downloads/completed

/srv/media-data/import-review

/srv/media-data/library/movies

/srv/media-data/library/shows

/srv/media-data/library/music

A separate folder on the system SSD, such as /srv/media-config, holds service settings, state, import receipts, logs and configuration. Put a bounded transcode cache there or on another sufficiently fast disk.

Use a Linux-native filesystem such as ext4 for a dedicated Linux data drive. Do not reformat a disk that contains data you have not independently backed up. Imported legacy NTFS drives can be read-only until verified and migrated. Use stable disk identifiers (UUIDs), not names that change when USB devices are reconnected. If a drive is missing, the media services must refuse to write to an empty mountpoint on the system disk.

Mount the same data root as a single consistent path in the relevant download/import processes, so moving from Working to Completed and publishing compatible files does not become a full second copy. Jellyfin sees only the library folders, never the working, review or staging folder. Keep its video libraries read-only where possible; explicitly allow only the minimum writable subtitle/art paths if that functionality is needed.

If data must cross filesystems, expect a copy. Write into an unscanned temporary destination, verify size and SHA-256, then publish by rename on the destination filesystem. Only then consider the source disposable. Where torrents must continue to share data, hardlinks on the same filesystem can avoid the extra physical copy; never modify a hardlinked source's audio tags or other contents in place. Check actual space use and mount boundaries during the pilot.

### Size the data disk for the worst normal day

For illustration: 2.0 TB existing media + 1.0 TB planned growth + 300 GB concurrent downloads and review + 20% operating headroom requires about 4.1 TB usable (3.3 divided by 0.8). A 5 TB or larger marketed disk is a sensible candidate for this example; use actual usable capacity. Separately budget config/cache/log space and independent backups.

Do not admit a download just because the disk is above a fixed warning threshold. Reserve the remaining bytes of all admitted jobs, potential cross-filesystem copies, review/rollback needs and safety margin. A sensible default is a 15–20% reserve with an absolute floor sized for the machine. Queue or pause jobs before they consume the last space, rather than recover from a full disk. If the size is unknown before metadata loads, admit only metadata discovery within a bounded reservation, then assess the real size.

## 4. Step-by-step installation

These are the checkpoints a human should recognize. The setup assistant should handle command execution, configuration and repeated testing after initial secure access. Do not blindly paste generic commands that format disks or overwrite existing services.

### Step 1 — Prepare the physical server

You: connect the server to power and Ethernet, connect the intended data and backup drives, and establish a usable local console. Identify any irreplaceable disks or data. Approve an OS installation only after the assistant identifies the exact target by model, serial and capacity and verifies backups; never guess based on drive letters.

Assistant: inspect the existing hardware, SMART information where available, available capacity and network. If Linux is not already installed and a clean installation is approved, prepare and verify the installer. Use [Debian's official downloads](https://www.debian.org/download) and [installation manual](https://www.debian.org/releases/stable/installmanual). Enable SSH (using [OpenSSH](https://www.openssh.org/)) during installation if appropriate, and use the console at first to establish a trusted host identity.

Set the hostname, DHCP reservation on the router, timezone, automatic boot after power loss if supported, no sleep on AC, and a non-admin everyday account. After reboot, confirm that the server boots headless and reaches the LAN. Test a clean shutdown. If using a laptop, consider battery condition, safe ventilation and lid behavior.

Done when: your server is reachable with the daily-use PC disconnected, and its intended data disk is identified and persistently mounted.

### Step 2 — Establish management access before installing apps

You: authorize the AI to work on the connected local computer or server. Enter credentials yourself through the provider or local secure prompt when genuinely required. Save them in a password manager, not in chat. Keep a working recovery account and console option.

Assistant: provision a scoped SSH key, verify and pin the host key over a trusted first connection, test command access, and document which account controls what. Prefer separate credentials for SSH, download controls, Jellyfin admin, everyday viewers and optional VPN. Reuse a known verified connection rather than repeatedly asking the owner to sign in. Keep the AI's access scoped; Docker admin and unrestricted sudo are powerful privileges, not ordinary app permissions.

Create a private configuration repository with a README, inventory, configuration templates, bootstrap script, service versions, test results and recovery steps. Store actual secrets in a protected local secret store or appropriately permissioned files; exclude them from Git and logs. Put a copy of the recovery instructions somewhere accessible if the server fails.

Done when: the assistant can reconnect independently, knows how to recover from a failed connection, and you have a clear way to revoke access.

### Step 3 — Prepare disks and install the application platform

Assistant: if approved, partition/format only the intended empty data drive and mount it by UUID. Create the agreed folders, separate service accounts, working permissions and mount guards. Verify reading, writing, renaming and recovery after mount loss. Make storage and media access permanent; do not depend on a manually mapped Windows drive, router USB share, guest desktop session or user login.

Install the supported Docker Engine and Compose plugin using [Docker's Debian installation guide](https://docs.docker.com/engine/install/debian/) and [Compose docs](https://docs.docker.com/compose/). If choosing native services, install their maintained Linux packages instead. Enable startup, configure reasonable resource limits, bounded logging and named persistent config volumes.

Create a version-pinned Compose configuration from the current provider instructions; do not rely on untested rolling updates. Install Jellyfin from its [official container guide](https://jellyfin.org/docs/general/installation/container/) and qBittorrent from the maintained [LinuxServer container guide](https://docs.linuxserver.io/images/docker-qbittorrent/) (a third-party image) or use the supported native package. Record the exact versions and compatibility, so the configuration can be reproduced later.

Make mount checks a prerequisite of service startup and implement runtime mount-loss protection. For containers, make the mount-aware startup mechanism authoritative, so a Docker restart policy cannot accidentally start services on a missing data disk. Test this rather than merely checking configuration.

Done when: both services start with persistent configuration and only the intended media paths are visible. Test read/write permissions as the real service users.

### Step 4 — Protect download traffic, if you require a VPN

A commercial VPN and Tailscale serve different purposes. The commercial VPN is optional for lawful download privacy; Tailscale is for your own devices to reach one another. Never place Jellyfin, the entire Linux host, SSH or Tailscale behind a download-only VPN by default. A download outage should not prevent local playback or management.

If you already subscribe to a suitable provider, consider the [Gluetun VPN container](https://github.com/qdm12/gluetun-wiki/blob/main/setup/connect-a-container-to-gluetun.md) inside the same Compose stack. It provides a dedicated VPN network for the download client and [connection health monitoring](https://github.com/qdm12/gluetun-wiki/blob/main/faq/healthcheck.md). Check whether your provider and protocol are supported; e.g. [NordVPN](https://nordvpn.com/) ([provider instructions](https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/nordvpn.md)). This is a proposed simplification, not a guarantee of compatibility with every VPN account or router.

You: sign in once via the legitimate provider workflow and supply any required service credentials through a protected local mechanism. If you don't want a VPN, tell the assistant explicitly.

Assistant: ensure any required VPN scope is isolated, the firewall blocks non-VPN download egress (including DNS and IPv6 as applicable), and no service silently falls back to the internet. Use the provider-specific documentation and test it. Avoid unnecessary LAN exceptions; publish only the authenticated management port on the intended private interface. [Docker port publishing guidance](https://docs.docker.com/engine/network/port-publishing/).

Done when: an official authorized test torrent transfers, a controlled VPN interruption stops protected egress without affecting Jellyfin, and reconnection works without a new user login. Independently check routing and DNS, not just a green icon. If this test fails, leave the affected downloading disabled and fix the configuration; do not weaken privacy protection to get a transfer started.

### Step 5 — Configure one browser interface, initially the standard qBittorrent WebUI

Use the normal authenticated qBittorrent WebUI, not a custom page that depends on Jellyfin, a client PC, a periodically generated HTML file or a hypervisor maintenance agent. Start with its existing columns for progress, speed, date added and ETA. Sort newest first. Bookmark the LAN address on the owner's devices. Give any optional dashboard its own server-side route and independent health status.

Configure Working and Completed paths under the same data mount. Set categories for movies, shows, music and general files. Set sensible simultaneous job limits and a retention/sharing policy consistent with the source's terms; don't force-start jobs that should obey queue limits. Keep its queue and resume state persistent.

Use the current version's authenticated [WebUI API](https://github.com/qbittorrent/qBittorrent/wiki/WebUI-API-%28qBittorrent-5.0%29) for automation. The standard WebUI and API save unnecessary custom frontend work. Never expose the admin UI to the public internet, turn off authentication, or forward its port through the router.

You: open the bookmark, log in, and choose a known authorized test torrent from the [Debian downloads page](https://www.debian.org/distrib/). A Debian ISO is not a movie: it belongs in the general category. The assistant can also add a known test torrent using its safe API access.

Assistant: verify supported link syntax, capacity checks, live queue, completion, restart persistence and control access from the home LAN. The built-in UI has no guarantee of the custom capacity-admission behavior we want; implement the guard at the actual submission/resume paths, not just a decorative banner. If needed, a small authenticated intake form adds category, status, admission and review controls while the underlying WebUI remains private to the owner. If the native UI can bypass reservations, enforce a conservative queue/disk guard and clearly distinguish advanced controls.

Done when: you can add a legitimate test job and watch it progress from your browser, even with the daily-use PC switched off and Jellyfin stopped.

### Step 6 — Configure Jellyfin and verify playback first

You: pick a name for your media server and create the first admin login. Create a separate normal viewing account for each person. Give users access only to the libraries they need.

Assistant: use the Jellyfin setup wizard to add Movies, Shows, Music and optional Home Videos as distinct library types pointed only at their final folders. Enable real-time library monitoring where supported and schedule a regular reconciliation scan. Confirm the real server's paths and permissions, not the path the laptop happens to see.

Install the right [Jellyfin client](https://jellyfin.org/downloads/) for each TV, streaming stick, phone or PC. A client plays files; the server hosts them. Example LAN address: http://<server-address>:8096. The assistant should supply your actual working local URL and make shortcuts.

In each user's subtitle preferences choose a preferred language and desired behavior. Keep embedded subtitles and matching external files. Optionally enable official [Jellyfin plugins](https://jellyfin.org/docs/general/server/plugins/) for missing subtitles, artwork or lyrics. Use one plugin at a time, verify compatibility and file permissions, and back up prior to changes. Provider quotas or client support can limit results. Do not give Jellyfin broad delete/write rights merely to fetch subtitles.

Test a known-good 1080p video and your most demanding 4K HDR content with actual client devices. If it buffers, inspect Jellyfin's playback details for Direct Play versus transcoding. Measure local/network playback and whether subtitle burn-in or unsupported audio/video is triggering conversion. Use supported hardware acceleration only after verification; prefer a compatible client before buying a GPU. A 4K file is not automatically a better playback experience.

Done when: the exact files play from the real TVs and phones at home, with subtitles, correctly identified titles, and no dependency on the download client or commercial VPN.

### Step 7 — Make completion and library publishing automatic

This is the piece most likely to be overlooked. qBittorrent reaching 100% is not the same as a movie appearing in Jellyfin.

Use one small reliable organizer process rather than a chat agent constantly polling. qBittorrent offers a [completion hook](https://github.com/qbittorrent/qBittorrent/wiki/External-programs-How-to), but hooks can be missed. A periodic reconciliation every few minutes should also inspect persisted completed jobs and unfinished imports. Route both through the same worker with one job lock and a durable import ledger. Record torrent/file identity, paths, size, content hash where needed, timestamps, match confidence, publication result and cleanup status. Never pass an untrusted filename into a shell command; parse file lists as data.

The preferred user flow is one authorized link plus a category. For an ambiguous title the organizer asks for title/year or an external ID, rather than making a guess. Fully automatic movie/TV metadata matching cannot be guaranteed, and music release matching can be particularly difficult. First evaluate [FileBot](https://www.filebot.net/) as an established, licensed movie/TV renaming and matching engine for files you already have; it has a CLI and Jellyfin-oriented naming schemes. For a music-heavy collection, consider [beets](https://beets.io/) for tag-based organization and duplicate/incomplete-album auditing. Test on disposable copies, confirm current license terms and use only confident matching. Neither product, by itself, proves safe end-to-end import or cleanup. Prefer an existing matcher plus a tiny local worker for orchestration, receipts and reconciliation over reinventing format recognition and metadata databases. If these tools cannot meet the requirements, implement only the missing parts below with tests. Do not install a large stack of additional services just because they exist.

Import procedure (for the assistant to automate):

- Confirm the client reports the completed files and the relevant job is no longer being modified. Never modify active/partial content or force rechecks of unrelated jobs. Check disk reservations and that the intended destination mount really exists.
- Identify only regular media and approved sidecars. Reject untrusted executables, symlinks, links outside the intended directories, ambiguous nested paths and suspicious archives. Do not run anything from a download.
- Match movie title/year and, when available, a verified IMDb/TMDB ID. For TV match series and episode/season, not just a season name. For music use artist, album, release identity, disc/track number and tags. Do not invent metadata.
- Adopt Jellyfin naming: Movie Name (2020)/Movie Name (2020).mkv and Movie Name (2020).en.srt; Series Name (2020)/Season 01/Series Name - S01E01.mkv; Artist/Album (2020)/01 - Track.flac. Preserve actual extensions and sidecars. See [Movies](https://jellyfin.org/docs/general/server/media/movies/), [TV shows](https://jellyfin.org/docs/general/server/media/shows/) and [Music](https://jellyfin.org/docs/general/server/media/music/).
- Avoid duplicate files. Identical content may be consolidated after byte/hash verification. Same title alone is not proof. Distinct cuts, editions, different languages and alternate albums need intentional choices. Compare duration, resolution, mastering, codec, quality, audio/subtitle tracks and playback compatibility before replacing an existing edition. Do not assume a larger file is better.
- Publish a whole validated item atomically when possible. If copying, verify source and destination before moving into the scanned folder. Use temporary destination directories outside the monitored library, an atomic same-filesystem rename and no overwrite. If sharing must continue, use verified hardlinks on the same filesystem when appropriate.
- Wait for Jellyfin's monitoring to index the expected item. If it doesn't, retry a supported targeted refresh; otherwise schedule a library scan. Verify the item appears in the correct library with title/year/episode count and expected file/track details. Use a scoped account or other supported read-only method for inventory checking, not an unrestricted admin credential.
- Only after verification, apply the owner's source retention policy. Remove completed torrent entries through the client API when eligible and unlink only exact verified redundant files; remove newly empty folders inside the approved staging root. Keep ambiguous or failed items in Review. Never delete the only copy, overwrite blindly, or remove active / unverified content.
- If a larger or superior edition is approved, preserve the old version temporarily outside the library, test the replacement including subtitles, then retire the old copy under the owner's retention policy. Retain a rollback manifest.

For music, use consistent embedded tags and art; inspect cue sheets and different editions rather than interpreting every one-track album as incomplete. [MusicBrainz Picard](https://picard.musicbrainz.org/) can help with release-specific tagging. Keep original audio safe; only automate confident matches.

Done when: a legal media test item appears in Jellyfin within a reasonable window after completion without a chat agent, you can play it, its subtitle is available, and the receipt identifies all files and any remaining staging data. Run the same job twice: the second run must not duplicate or delete the library copy.

### Step 8 — Private access away from home (optional)

Install [Tailscale](https://tailscale.com/download) on the server and authorized personal devices. It creates a private network between your devices; it is separate from a commercial download VPN. Do not enable public Funnel or router port forwarding for Jellyfin or admin services.

You: approve the initial identity/account sign-in and invite only intended family members. Each person joins the correct existing private network and gets their own non-admin Jellyfin user.

Assistant: configure least-privilege [Tailscale grants](https://tailscale.com/docs/features/access-control/grants) so household viewers can only reach Jellyfin. Only owners/admin devices should reach download controls or SSH. Do not leave the default all-to-all policy in place. If private HTTPS is desired, use [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) directly on the host for Jellyfin, and keep download-control access independent. Set boot startup, document reauthentication/key expiry and test grants. Don't route local playback/control through Tailscale by default.

Done when: a non-admin user opens Jellyfin on cellular (Wi-Fi off) and actually plays a video, and the same account is denied access to management. Test local playback with Tailscale disconnected. Test download controls with Jellyfin and Tailscale stopped, then restore them.

## 5. Keep it running without babysitting

Boot startup and crash recovery are different things. An enabled service may still hang while its process is alive. Compose [restart policies](https://docs.docker.com/engine/containers/start-containers-automatically) restart exited containers; they do not, by themselves, repair unhealthy running processes. Compose [startup ordering](https://docs.docker.com/compose/how-tos/startup-order) is useful, but runtime storage and connectivity checks are still necessary.

Set up one lightweight local monitoring/reconciliation job. It must run on the server itself, not a desktop or AI conversation, and have no dependency on Jellyfin being available to report incidents. Monitor:

- Host uptime, memory/disk pressure, unexpected errors, actual mounted disk identity, device health where available, space on each filesystem, free-space reservations, backup last-success time.
- Download-client API health and queue; VPN health (if required) independently from the client. Report queued, waiting for metadata, checking files, actively transferring, paused, completed and imported as different states. An ETA of unknown is legitimate.
- Organizer last success, stuck imports, review items, missing sidecars, receipts not yet reclaimed, and lag between completion and Jellyfin indexing.
- Jellyfin service health, local playback path and active streams. Private remote path health separately when enabled.

Policy: restart only the failed component after multiple consecutive failures, with timeouts, backoff and a limit on retries. For Jellyfin, check active streams before nonurgent restart. For the downloader, preserve queue/resume data and let active writes settle when possible. For a missing/failed destination, stop admissions and imports safely rather than writing into the wrong disk. Never disable a safety control to clear an alert. A host reboot is a last resort, not the first troubleshooting step. If recovery fails, send one clear alert with the actual condition, what was tried, and the exact action needed. Don't notify for routine successful checks.

Keep the system patched, but update deliberately: automatic security patches where appropriate; version-pin application containers; do not silently auto-upgrade everything nightly. Back up settings before changing a service, schedule app upgrades for quiet times, verify the real entry point and rollback if needed. Review available storage and backup health weekly or send an exception alert. Set automated backups for Jellyfin settings/database, download configuration/resume data, importer ledger and the sanitized project repo. Use the official [Jellyfin backup and restore guide](https://jellyfin.org/docs/general/administration/backup-and-restore/) and a separate backup target; verify a restore. Maintain independent backup copies of irreplaceable media.

## 6. What went wrong in our original setup, and how this design avoids it

These are real categories from the original home-server experience. Some were reproduced and fixed; others were only observed or narrowed down. The revised system intentionally removes unnecessary components instead of reproducing every workaround.

- Router-attached media and Windows share dependency: playback stuttered and regular file transfers depended on a desktop and network shares. A dedicated wired host with directly attached media avoids that path. Ethernet, GPU, codec and client tests still matter.
- Repeated full-disk crises: the desktop filled, then the small guest staging disk filled even while the bulk drive had plenty of capacity. Size the real data filesystem and reserve bytes across jobs. No tiny guest staging disk by default.
- Duplicate storage during completion: separate container bind mounts caused full copies during Working-to-Completed moves. Use one common mount, test rename behavior, and use verified cleanup receipts. Distinguish physical disk space from guest or logical allocation.
- [Samba](https://www.samba.org/) intermittently failed to create even tiny directories; direct disk writes passed. A test-share workaround succeeded, but it did not conclusively explain all later resume-data stalls. Remove SMB from the download and import path; use SMB only if needed for manual browsing.
- VPN/client protocol mismatch and DNS: the VPN changed protocols, leaving the client bound to an inactive interface. Later, the protected guest could not reach its usual DNS path. Keep downloader network policy stable, validate DNS and fail-closed behavior; make other services independent.
- Peer discovery and queues: some jobs had no peers or stalled waiting for metadata; others were checking local data rather than transferring. A listing's seed number was not proof of live connectivity. Preserve valid source metadata, show actual client status, distinguish network, storage and swarm failures, and use an official known-good test to isolate system faults. Do not promise arbitrary download speed.
- Files moved outside the client's knowledge caused missing resume paths; completed jobs continued sharing or left unnecessary folders. Use authenticated client state and a verified stop/remove/retention workflow, not blind file moves. Do not delete anything still needed by the client.
- Finished files weren't visible: some lived outside the indexed library, others needed refresh; empty season folders and missing music paths were misleading. Verify destination AND library entry AND playback. Never consider a successful copy "done."
- Wrong metadata: similarly named titles were mistaken for different movies, and a sequel was missing while another cut appeared twice; artist-name permutations and two-track album duplicates appeared. Match on stable IDs plus title/year, episode and edition; review conflicts rather than consolidate by name alone.
- Subtitle and album-art problems: files weren't always named consistently, subtitles sometimes existed but were not indexed or enabled per user, plugin coverage/quotas varied, album art was missing and cues looked like missing tracks. Preserve tags and sidecars, configure per-profile playback, validate actual tracks and use compatible plugins. Do not assume cover art or captions can always be fetched.
- Plugin install caused an outage due to ownership/permissions. Use documented installation, version checks, a small test and a verified rollback. Restart only when idle.
- Access cascades: a browser control page originally depended on a snapshot updater, Jellyfin proxy, private network and a desktop session; some links spun or failed. Keep LAN functions native and independent; optional remote access is a separate entry point. Do not strip legitimate data from submitted links or rely on an external listing scraper.
- Guest maintenance agents sometimes hung while the VMs themselves were still functioning. One hang reproduced with a non-ASCII command; additional memory was also allocated, but an OOM was not established. Use normal SSH/service controls with explicit timeouts instead of relying on a hypervisor guest-agent execution mechanism. If a hypervisor is necessary, retain a separate verified management/recovery route.
- Restart after failure was not the same as restart after boot: a private gateway stayed off after a VM reboot, and a process could still run while its maintenance interface had hung. Test boot, recovery, health checks and dependency separation rather than just setting auto-start toggles.
- Authentication setbacks: repeated sign-ins, expired sessions, mismatched accounts, inaccurate instructions and certificate warnings cost time. Establish secure headless access, credential references and known host identity before installing. Give the owner a single precise action only when necessary; maintain a private non-secret runbook.
- Source disk/repo loss risk: a previous local project/catalog was not found after a drive changed roles. Before repurposing any drive, inventory and verify backup, including configs, media catalogs and repositories. Keep the repo current and recovery-tested.

## 7. Acceptance tests: do not declare success without these

Have the assistant run each on your actual server and record PASS, FAIL or NOT TESTED with evidence. Use only authorized test content. [Blender's Big Buck Bunny download](https://peach.blender.org/download/) is an open-movie sample; a legal Debian torrent can test the download network separately. If an official test movie torrent is unavailable, create a controlled torrent of an open-licensed or your own test clip, using a separate authorized test seeder, or test torrent transport and media import independently and label the remaining live integration test.

- Fresh install: reboot server; data mounts, application settings, download UI, organizer, monitoring, Jellyfin and optional remote access return without user login.
- End-to-end import: add a test movie through the actual UI; verify completed → organized → indexed → played. Time the delay, not just the copy. Repeat for a test TV episode and a tagged music album if needed.
- Duplicate and mismatch test: import same data twice, test two titles with the same name and different years, and test a distinct cut. Correct matches consolidate safely; ambiguity stops at Review.
- Interrupted import: stop the organizer midway on disposable test media, restart and reconcile. No corrupted final file, no duplicate, no lost source. Check receipt and cleanup.
- Capacity test: simulate a low-space threshold safely (do not fill the live disk) and a job bigger than remaining space. New admission blocks, existing data remains, owner sees why, queue resumes only when safe.
- Missing data drive: controlled test without removing an actively written disk. Startup or publication fails safely, never writes to system drive. Restore mount and reconcile. No accidental library deletion from scanning an empty path.
- VPN failure, if used: controlled interruption while downloading official test data; confirm protected egress stops and unrelated LAN services still work. Restore and verify recovery and DNS. If unavailable, mark the test failed and do not claim a protected connection.
- Playback: one real 1080p and, if desired, representative 4K HDR, sound and subtitles on each primary device. Identify direct play versus transcode; test two simultaneous streams if relevant.
- Access: shutdown daily-use PC; keep local playing/control working. Stop Jellyfin briefly when idle: controls remain available. Disconnect optional remote network: LAN still works. Test remote cellular playback and deny viewers admin access; verify no public admin ports.
- Recovery: restart only the affected app during a disposable test, verify monitoring reports it and it returns. Back up configuration and restore into an isolated test location. Verify no plaintext credentials were exported or committed.

If a test isn't run, say so explicitly. Don't confuse a green service icon, file count, or a successful install command with proof of the user's actual workflow.

## 8. Everyday use after setup

1. Open your saved Downloads bookmark; add an authorized magnet or torrent file and choose the correct media category.

2. Check the live progress bar, date and ETA. If it says Paused, Waiting for metadata, Checking, or Review, use that status rather than guessing that everything is down.

3. When the status says Imported, open Jellyfin and enjoy the media. You should not have to manually rename, transfer or force a scan every time.

4. If the importer asks for a title or edition choice, verify it before proceeding. If storage, account, backup or service health needs attention, the monitor should describe one specific action.

Keep these bookmarks: Jellyfin LAN; Downloads LAN; optional private Jellyfin remote address; server health/review page; private runbook; password manager. Keep the download and playback apps separate. Record the actual addresses in your handover, not in a public guide.

## 9. AI implementation instructions (reference only)

### Build the interactive local setup guide first

Create a browser-based setup wizard on my computer (a local HTML/CSS/JavaScript app, or a small local service only if needed). Save its source and non-secret project state locally. Open it for me using a localhost address or a local file. Do not publish my setup or require a public hosting account. If you cannot create/run files on my machine, deliver a downloadable self-contained guide and clearly explain the access limitation.

Organize the wizard into: Welcome and legal-use acknowledgement; hardware and storage discovery; network/router and remote access; VPN choice and compatibility; playback devices and media preferences; backup and retention; recommended design with alternatives and cost; prerequisites; installation steps; verification; and everyday use/recovery. Ask all relevant questions from Section 2, with conditional follow-ups based on my answers. Offer Not sure and explain how to find an answer; prefill facts you actually inspected and label anything assumed.

Provide progress and a persistent checklist with Not started, In progress, Waiting for me, Verified and Failed/Not tested states. Include direct official links and specific next actions, commands only where relevant, expected results, evidence from checks, troubleshooting, and a way to export a sanitized setup summary. Track the actual hardware, disk roles and software versions. Make it easy to save, resume, revise earlier choices, and see why the recommendation changed. Support desktop and phone-sized browser screens.

Do not store passwords, API keys, VPN credentials or recovery keys in the guide, project transcript, browser storage or repository. Use the appropriate secure sign-in or local secret store. Never execute shell commands from a webpage or treat a checklist click as permission for destructive changes. Keep installation and privileged operations under the connected AI or administrator's explicit control. Do not expose download controls or the wizard to the public Internet.

After the wizard has collected the required facts, select the safest practical architecture, present the proposed changes and verify prerequisites. Ask the owner only for decisions or physical/secure authorization steps you cannot perform. Then continue the approved installation and tests, update the local guide as each check passes or fails, and finish with a simplified daily-use view and recovery checklist.

I want to build and own a reliable, private home media server for content I am authorized to use. Use this guide as the design brief. My day-to-day target is: add a legitimate link in a browser, choose a category, and the media is downloaded, organized, indexed and ready in Jellyfin without a manual transfer or chat agent.

Begin by asking the comprehensive questionnaire in Section 2. Inspect my actual hardware, disks, OS, router/network, current media, client devices, VPN and plans; infer or discover answers where possible, and ask me only for what you cannot safely determine. Then report the architecture choice and why it is simpler than credible alternatives. Reuse working hardware and existing services. Do not install or format anything until you identify the exact disks and data to preserve and check that I authorize destructive actions.

Prefer one dedicated server with a direct-attached data filesystem. Use a supported native or Compose setup that fits my equipment. Choose local authenticated management independent of the library and remote access. If I require a commercial VPN, isolate it to the downloader and verify fail-closed behavior; no unprotected fallback. Use a reproducible, documented deployment. Keep backup copies, secure credentials, and separate privilege scopes. Do not expose the admin interface publicly or place credentials in chat or Git.

Perform the reversible technical work autonomously using actual computer access. Where a physical connection, secure login, account creation or destructive decision requires me, give one precise step and continue other work. If access fails, try known verified routes and safe alternatives before asking; never simulate execution. Test each stage with authorized test data before importing valuable media. Implement the idempotent importer, capacity reservations, completion reconciliation, review/rollback, health checks, self-start and bounded recovery described in Sections 4–5. Use the simplest maintainable existing tools that meet our requirements; explain any custom code and why it is necessary.

Run the acceptance tests in Section 7 and document actual results. Do not declare it done until the complete browser-to-Jellyfin workflow has been tested with the daily-use computer disconnected, normal operation resumes after reboot, and the viewer and administrator permissions work as agreed. Record anything not tested or blocked instead of overstating reliability.

At handover provide a simple start page or bookmarks, one-page daily-use instructions, service/port and disk inventory, private config repo with exact versions and commit ID, backup/restore instructions, credential references (not secrets), and a short list of exceptions. Ask me for input only when required; keep status updates short. Keep the system as hands-off as practical and document every verified change.
