<html><body>
<!--StartFragment--><p dir="auto">Before touching any hardware, understand the complete picture. This is a
server that sits silently at home, giving you the experience of
Netflix + Spotify + Google Photos — but on your own hardware, under your
own control.</p>
<div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">The Three Storage Layers</h3><a id="user-content-the-three-storage-layers" class="anchor" aria-label="Permalink: The Three Storage Layers" href="https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#the-three-storage-layers"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<markdown-accessiblity-table data-catalyst="">
Layer | Device | Pool / Path | Purpose
-- | -- | -- | --
Operating system | SSD 1 | TrueNAS boot device | TrueNAS SCALE only — nothing else
App data | SSD 2 | apps pool (/mnt/apps/) | App databases, configs, transcode temp, incomplete downloads — fast random I/O
Main storage | 2x 8 TB IronWolf | tank mirror (/mnt/tank/) | Media, photos, completed downloads, backups — large and redundant

</markdown-accessiblity-table>
<div class="markdown-alert markdown-alert-important" dir="auto"><p class="markdown-alert-title" dir="auto"><svg data-component="Octicon" class="octicon octicon-report mr-2" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg>Important</p><p dir="auto"><strong>Lidarr's automation depends on the indexers you have access to.</strong></p>
<ul dir="auto">
<li><strong>Private trackers</strong> (Redacted, Orpheus, etc.) — 
invitation-only. Excellent music coverage, complete discographies, 
lossless rips, accurate metadata. This is what Lidarr was designed for 
and what the Music Pipeline in Part 11 assumes.</li>
<li><strong>Public trackers</strong> (1337x, RuTracker, etc.) — open to 
anyone. Coverage is spotty, especially for niche artists, deep 
catalogue, and lossless. Lidarr will still work but will miss a lot and 
pull worse-quality rips. You will hand-import more than you'd like.</li>
</ul>
<p dir="auto">If you do not have access to a private music tracker, 
Lidarr is still useful as a library manager (file naming, metadata, 
tagging, monitoring for new releases) — just expect more manual work on 
the acquisition side. Setting expectations now will save frustration in 
Part 9.</p>
</div><!--EndFragment-->
</body>
</html>