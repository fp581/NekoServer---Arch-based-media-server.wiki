<html><body>
<!--StartFragment--><div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">Part 1 — Hardware</h2><a id="user-content-part-1--hardware" class="anchor" aria-label="Permalink: Part 1 — Hardware" href="https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#part-1--hardware"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<markdown-accessiblity-table data-catalyst="">
Component | Role in this build
-- | --
Intel Core i5-13500 (LGA1700) | CPU with UHD 770 iGPU for hardware video transcoding  (Quick Sync). 14 cores (6P+8E), 65 W TDP. The i5-12500 is a fine cheaper  alternative on the same socket.
Intel stock cooler or tower cooler (be quiet! Pure Rock 2, Arctic Freezer 36) | Stock is adequate at idle and light transcoding loads. A  tower cooler is quieter and keeps temps in check during sustained  transcodes or in warm cupboards.
32 GB DDR4-3200 (or DDR5 if your board supports it) | TrueNAS, ZFS ARC cache, and all running containers. ECC RAM is nice but not required for a home NAS.
ASUS PRIME B760M-A WIFI (or any LGA1700 micro-ATX board with 2x M.2, iGPU output, and gigabit Ethernet) | Motherboard. B760 micro-ATX boards from ASUS / MSI / Gigabyte / ASRock are all reasonable.
Boot SSD: any 250–500 GB M.2 NVMe (e.g. WD Blue SN570 500 GB) | TrueNAS OS only — uses about 50 GB. Anything larger is just spare.
Apps SSD: 1 TB M.2 NVMe (e.g. Corsair T500, WD Black SN770) | Apps pool — app databases, transcode temp, incomplete  downloads. 1 TB gives headroom for Immich's database, transcode buffers,  and active downloads.
2x Seagate IronWolf 8 TB | tank mirror — media, photos, completed downloads,  backups. Size to your media library; 8–12 TB per drive is the typical  sweet spot for cost-per-TB.
be quiet! Pure Power 12 M 550 W (80+ Gold, modular) | Power supply. This build idles around 30–40 W and peaks  under 150 W — 550 W is plenty. Anything above 650 W is wasted money and  runs less efficiently at low load.
Case with at least one intake fan with airflow over the HDD cage | Two 24/7 HDDs in a closed cupboard need active airflow.  Fractal Design Pop Mini Air or Cooler Master NR200 are both good  micro-ATX options.
Wired Ethernet cable | Required — never use Wi-Fi for a NAS

</markdown-accessiblity-table>
<div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">Cable Connections</h3><a id="user-content-cable-connections" class="anchor" aria-label="Permalink: Cable Connections" href="https://github.com/fp581/TrueNAS-SCALE-Home-Media-Server/blob/main/guide.md#cable-connections"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<ul dir="auto">
<li>
<p dir="auto">Boot SSD → M.2 slot 1 on the motherboard (M.2 slot numbering is board-specific — check your manual)</p>
</li>
<li>
<p dir="auto">Apps SSD → M.2 slot 2</p>
</li>
<li>
<p dir="auto">IronWolf Drive 1 → SATA port 1</p>
</li>
<li>
<p dir="auto">IronWolf Drive 2 → SATA port 2</p>
</li>
<li>
<p dir="auto">Ethernet cable → motherboard ethernet port → your router or switch</p>
</li>
<li>
<p dir="auto">Keyboard and monitor → connect temporarily for first install only</p>
</li>
</ul>
<div class="markdown-alert markdown-alert-warning" dir="auto"><p class="markdown-alert-title" dir="auto"><svg data-component="Octicon" class="octicon octicon-alert mr-2" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg>Warning</p><p dir="auto">Always use a wired Ethernet cable. Wi-Fi causes mysterious transfer failures and timeouts that are very hard to diagnose.</p>
</div>
<div class="markdown-alert markdown-alert-note" dir="auto"><p class="markdown-alert-title" dir="auto"><svg data-component="Octicon" class="octicon octicon-info mr-2" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg>Note</p><p dir="auto"><strong>You don't have to copy this build exactly.</strong>
The parts above are a tested, attainable starting point. What actually matters:</p>
<ul dir="auto">
<li><strong>Intel CPU with iGPU</strong> (Quick Sync) for hardware video transcoding. AMD works too if you handle GPU passthrough yourself.</li>
<li><strong>Two SSDs</strong> — one boot (small, anything ≥ 250 GB), one apps (1 TB recommended for headroom).</li>
<li><strong>Two HDDs of equal capacity</strong> for the tank mirror. Match capacity exactly; different sizes will waste space.</li>
<li><strong>Active airflow over the HDD cage</strong> if the NAS lives in a cabinet or cupboard. HDDs over 40 °C have meaningfully shorter lifespan.</li>
</ul>
<p dir="auto">The catch: BIOS instructions in Part 2 reference a 
specific motherboard's option layout. If you use a different board, the 
option names (Intel VT, IOMMU, ASPM, Primary Display) are usually 
similar but may live in different menus.</p>
</div>
<div class="markdown-alert markdown-alert-note" dir="auto"><p class="markdown-alert-title" dir="auto"><svg data-component="Octicon" class="octicon octicon-info mr-2" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg>Note</p><p dir="auto"><strong>Author's original build — for reference</strong>
The first version of this guide was built around an Intel Core Ultra 5 
225 (Arrow Lake) on a MAXSUN iCraft B860M CROSS PRO (LGA1851) 
motherboard. That build still works; the catch is that the in-tree 
graphics driver in TrueNAS 25.10's kernel may not yet recognise the 
Arrow Lake iGPU device ID on every revision, in which case it needs the <code>i915.force_probe</code> / <code>xe.force_probe</code> Kernel Args workaround documented in Part 4. The LGA1700 build above does not need any of that.</p>
</div><!--EndFragment-->
</body>
</html>