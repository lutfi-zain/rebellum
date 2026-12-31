# Referensi token dan komponen Doop

[Beranda](../README.md) · [Panduan desain](../DESIGN.md) · [Canvas](https://doop.lutfizain.my.id/c/mH5DS84HL6)

Inventaris **[LOCKED] 31 Desember 2026** berdasarkan SOT halaman [06 · Rebellum / Workspace](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU): **139 token** (+4 dipromosikan dari fallback halaman 06), **25 nilai khusus tema gelap**, dan **40 master komponen** (+12 komponen baru dari halaman 06). Gunakan nama token sebagai variabel CSS agar perubahan tema ikut diterapkan.

## Komponen (40 master)

### Primitif bersama & helper dokumen (16)

| Master | ID komponen | Kontrak |
| --- | --- | --- |
| [Button](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=eJSV5pHf7E) | `cd1fwxaw0v` | `Button(tone: primary\|secondary\|ghost\|danger = primary, state: rest\|hover\|focus\|pressed\|disabled = rest, label: text) slots: icon` |
| [IconButton](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=WBozuksebY) | `cs2p4enndc` | `IconButton(state: rest\|hover\|focus\|pressed\|disabled = rest, label: text) slots: icon` |
| [NavItem](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Zlqo3Y0Zyk) | `cwgo7jxz21` | `NavItem(selected: false\|true = false, state: rest\|hover\|focus\|pressed\|disabled = rest, label: text)` |
| [Avatar](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=7cHZvlgga9) | `cwfdc3lxlw` | `Avatar(size: md\|sm\|lg = md, photo: image)` |
| [Status](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=qYxRGJlhKV) | `cj111ug7ez` | `Status(tone: paid\|due\|late\|draft = paid, label: text)` |
| [InputField](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5cDRmuN6gJ) | `cfsfy5l76a` | `InputField(state: rest\|hover\|focus\|pressed\|disabled\|error = rest, label: text, error: text)` (rev 3, `type="text"`, placeholder `Enter value...`) |
| [Checkbox](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=O11389CQkw) | `c19uezvhzs` | `Checkbox(state: rest\|hover\|focus\|pressed\|disabled = rest, label: text)` |
| [Select](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=JXnSTlRsjo) | `cfktypg9dp` | `Select(state: rest\|hover\|focus\|pressed\|disabled = rest, label: text)` |
| [SearchField](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=afQxD73lL4) | `c5h0k3y6n7` | `SearchField()` (rev 2, placeholder `Search work, RB keys, branches...`) |
| [Toast](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=6JBH6KXigF) | `c29x3gaj2x` | `Toast(tone: success\|error = success, state: rest\|hover\|focus\|pressed\|disabled = rest, message: text)` |
| [Skeleton](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=b_p6YPeVzz) | `clakjlsfti` | `Skeleton()` |
| [Lockup](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=7MgkX86NRR) | `cck20ixslv` | `Lockup()` |
| [EmptyState](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=4UMRhseiEO) | `ce9vvp5kms` | `EmptyState(title: text, hint: text)` |
| [Metric](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=gnCyIl4OTq) | `coza823l8a` | `Metric(tint: lemon\|fog\|sage\|paper = lemon, trace: wave\|bars\|stripe = wave, label: text, value: text, delta: text)` |
| [DocHeading](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_SlkKxOKqb) | `cc0q17wvpa` | `DocHeading(section: text, title: text, note: text)` |
| [Panel](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=NrWEGqoNXj) | `cx2haqyqcf` | `Panel(tint: surface\|fog\|sage\|lemon\|quiet = surface, title: text) slots: content` |

### Domain Rebellum Workspace (16, termasuk 12 master baru v2.0)

| Master | ID komponen | Kontrak | Kode usulan |
| --- | --- | --- | --- |
| [WorkspaceBar](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5wA3AWdVe-) | `cnswmca7r6` | `WorkspaceBar() slots: brand, views, team` (override SOT halaman 06: switcher di kiri, 5 tab + `Code`, Settings + Avatar di kanan) | `src/components/ui/workspace-bar.tsx` |
| [WorkItem](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=LyMfvtUKrz) | `c85irl5hvu` | `WorkItem(ref: text, title: text)` | `src/components/ui/work-item.tsx` |
| [ScheduleBar](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=HkREQldl05) | `cjbs96smoz` | `ScheduleBar(tone: fog\|sage\|lemon\|alert\|soft = fog, label: text)` | `src/components/ui/schedule-bar.tsx` |
| [BoardTask](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5x1bVj9KUY) | `cdt0rq1qsw` | `BoardTask() slots: item, info, owner` | `src/components/ui/board-task.tsx` |
| [WorkTypeChip](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Hlzx8kmqtz) | `c3afgtos7a` | `WorkTypeChip(tone: key\|project\|epic\|story\|subtask = key, label: text)` | `src/components/ui/work-type-chip.tsx` |
| [EnvStatus](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=T5lQxWmGKI) | `cl38b8nvdj` | `EnvStatus(tone: deployed\|deploying\|pending\|no-pr\|unverified\|rolled-back = deployed, label: text)` | `src/components/ui/env-status.tsx` |
| [OvertimeBadge](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=OSolBClc1h) | `ccojkyxbj5` | `OvertimeBadge(tone: overtime\|projection\|unallocated\|within = overtime, label: text)` | `src/components/ui/overtime-badge.tsx` |
| [FilterChip](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=EurKvpumjy) | `c2yethwhxq` | `FilterChip(state: rest\|hover\|active\|focus = rest, prefix: text, label: text)` | `src/components/ui/filter-chip.tsx` |
| [TabStrip](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=x1tJ2Jrl8N) | `chtyqf0r2x` | `TabStrip(first: text, second: text)` | `src/components/ui/tab-strip.tsx` |
| [PopoverSelect](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=PlPLBZsMg-) | `cpko7g0y7w` | `PopoverSelect(state: rest\|hover\|open\|focus\|disabled = rest, label: text)` | `src/components/ui/popover-select.tsx` |
| [DateRangeTrigger](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=rjq_nAnrVy) | `cdployh9vq` | `DateRangeTrigger(state: rest\|hover\|open\|focus\|disabled = rest, range: text)` | `src/components/ui/date-range-trigger.tsx` |
| [ProgressBar](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=aA9-NZiAit) | `c66ojb38sz` | `ProgressBar(tone: normal\|done\|over = normal, label: text, value: text)` | `src/components/ui/progress-bar.tsx` |
| [AlertBar](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=fRYLu7NHSQ) | `c7f8baze2u` | `AlertBar(tone: danger\|info\|warning\|success = danger, message: text)` | `src/components/ui/alert-bar.tsx` |
| [CapacitySlider](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=INLU9wjlzM) | `c24v44xakp` | `CapacitySlider(tone: normal\|over = over, title: text, readout: text)` | `src/components/ui/capacity-slider.tsx` |
| [CodeBranchRow](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=7a43qWxxfF) | `clv5mtcb31` | `CodeBranchRow(state: rest\|hover = rest, branch: text, meta: text, task: text) slots: key, status` (rev 2) | `src/components/ui/code-branch-row.tsx` |
| [CommitRow](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5Ug9cHyYVo) | `cg1qwbc8kg` | `CommitRow(sha: text, message: text, meta: text) slots: key` (rev 2) | `src/components/ui/commit-row.tsx` |

### Arsip kompatibilitas commerce (8, khusus halaman `05 · Screens` bagian atas)

| Master | ID komponen | Kontrak |
| --- | --- | --- |
| [DayPlot](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=RpWh_fBmDJ) | `cst9btc55t` | `DayPlot()` |
| [CashFlow](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=SC1OFjfdqk) | `cdrvz2sjx0` | `CashFlow(income: text, expected: text)` |
| [InvoiceRow](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=H4zyw89xxI) | `c57gkqsjrh` | `InvoiceRow(view: row\|card = row, client: text, meta: text, amount: text) slots: portrait, status` |
| [FollowUp](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=84hz_jU3Tn) | `ca16l6jkd4` | `FollowUp(client: text, meta: text, detail: text)` |
| [AppHeader](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=cnXSy0IKIE) | `cu08zosatn` | `AppHeader() slots: links` |
| [Customer](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=huxYCiQHD2) | `c0eeoj8kfj` | `Customer(name: text, history: text) slots: portrait` |
| [OrderMix](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=J-2AnmRLZa) | `cpb5zmrhow` | `OrderMix()` |
| [Ledger](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=itTFP9ZWoB) | `cwo9fmrqdr` | `Ledger()` |

## Token (139)

### Warna (63)

| Token | Light | Dark | OKLCH Light | OKLCH Dark |
| --- | --- | --- | --- | --- |
| `--color-ground` | `#EEF0F4` | `#15191F` | `oklch(0.9548 0.0058 264.5)` | `oklch(0.2120 0.0134 258.4)` |
| `--color-surface` | `#FFFFFF` | `#212730` | `oklch(1.0000 0.0000 0.0)` | `oklch(0.2708 0.0189 258.4)` |
| `--color-ink` | `#19202C` | `#F6F7F9` | `oklch(0.2424 0.0253 261.1)` | `oklch(0.9759 0.0029 264.5)` |
| `--color-muted` | `#515D70` | `#B8C3D4` | `oklch(0.4754 0.0343 259.5)` | `oklch(0.8140 0.0268 259.0)` |
| `--color-line` | `#D7DBE2` | `#404956` | `oklch(0.8904 0.0105 261.8)` | `oklch(0.4024 0.0249 257.5)` |
| `--color-control` | `#798292` | `#929EB1` | `oklch(0.6047 0.0266 262.0)` | `oklch(0.6960 0.0311 259.6)` |
| `--color-soft` | `#E4E8EF` | `#303845` | `oklch(0.9300 0.0104 261.8)` | `oklch(0.3387 0.0254 260.1)` |
| `--color-primary` | `#19202C` | `#F6F7F9` | `oklch(0.2424 0.0253 261.1)` | `oklch(0.9759 0.0029 264.5)` |
| `--color-inverse` | `#FFFFFF` | `#19202C` | `oklch(1.0000 0.0000 0.0)` | `oklch(0.2424 0.0253 261.1)` |
| `--color-hover` | `#344158` | `#DCE3ED` | `oklch(0.3740 0.0433 261.6)` | `oklch(0.9134 0.0156 257.2)` |
| `--color-pressed` | `#0D1119` | `#C2CDDA` | `oklch(0.1774 0.0178 264.0)` | `oklch(0.8438 0.0218 252.5)` |
| `--color-lemon` | `#F4F3A7` | `#474725` | `oklch(0.9476 0.0959 107.5)` | `oklch(0.3890 0.0518 108.6)` |
| `--color-fog` | `#DCE6F0` | `#283C51` | `oklch(0.9203 0.0174 248.0)` | `oklch(0.3490 0.0450 250.4)` |
| `--color-sage` | `#D2E4CF` | `#2B4437` | `oklch(0.8997 0.0341 141.2)` | `oklch(0.3618 0.0384 161.0)` |
| `--color-accent` | `#F25425` | `#FF835C` | `oklch(0.6552 0.2021 36.2)` | `oklch(0.7426 0.1605 38.1)` |
| `--color-danger` | `#AD3512` | `#FFAC91` | `oklch(0.5040 0.1620 35.7)` | `oklch(0.8186 0.1052 38.8)` |
| `--color-alert` | `#FFE6DC` | `#4B2B24` | `oklch(0.9425 0.0307 43.1)` | `oklch(0.3277 0.0496 33.1)` |
| `--color-success` | `#265D3B` | `#A4E7BA` | `oklch(0.4313 0.0814 154.0)` | `oklch(0.8711 0.0919 154.7)` |
| `--color-positive` | `#D7EBD9` | `#253F31` | `oklch(0.9203 0.0321 148.2)` | `oklch(0.3418 0.0406 159.7)` |
| `--color-info` | `#345889` | `#B4D4FF` | `oklch(0.4572 0.0907 256.5)` | `oklch(0.8612 0.0692 255.9)` |
| `--color-pending` | `#DFEAFB` | `#2B405C` | `oklch(0.9339 0.0259 259.0)` | `oklch(0.3672 0.0555 255.9)` |
| `--color-focus` | `#214EBB` | `#99C3FF` | `oklch(0.4635 0.1791 263.8)` | `oklch(0.8093 0.0966 257.3)` |
| `--color-plot` | `#5579AD` | `#A5C9FF` | `oklch(0.5714 0.0907 257.5)` | `oklch(0.8290 0.0857 258.3)` |
| `--color-shadow` | `#19202C12` | `#00000000` | `oklch(0.2424 0.0253 261.1 / 0.0706)` | `oklch(0.0000 0.0000 0.0 / 0.0000)` |
| `--color-ring` | `#00000000` | `#424C59` | `oklch(0.0000 0.0000 0.0 / 0.0000)` | `oklch(0.4127 0.0254 255.1)` |
| `--color-paper` | `#FFFFFF` | - | `oklch(1.0000 0.0000 0.0)` | - |
| `--color-charcoal` | `#19202C` | - | `oklch(0.2424 0.0253 261.1)` | - |
| `--color-orange` | `#F25425` | - | `oklch(0.6552 0.2021 36.2)` | - |
| `--color-slate-50` | `#F6F7F9` | - | `oklch(0.9759 0.0029 264.5)` | - |
| `--color-slate-100` | `#E4E8EF` | - | `oklch(0.9300 0.0104 261.8)` | - |
| `--color-slate-200` | `#C7CEDA` | - | `oklch(0.8496 0.0183 261.3)` | - |
| `--color-slate-400` | `#929EB1` | - | `oklch(0.6960 0.0311 259.6)` | - |
| `--color-slate-500` | `#515D70` | - | `oklch(0.4754 0.0343 259.5)` | - |
| `--color-slate-700` | `#344158` | - | `oklch(0.3740 0.0433 261.6)` | - |
| `--color-slate-900` | `#19202C` | - | `oklch(0.2424 0.0253 261.1)` | - |
| `--color-citrus-50` | `#FFFEE8` | - | `oklch(0.9920 0.0287 104.8)` | - |
| `--color-citrus-100` | `#F4F3A7` | - | `oklch(0.9476 0.0959 107.5)` | - |
| `--color-citrus-200` | `#DFDC65` | - | `oklch(0.8736 0.1410 107.7)` | - |
| `--color-citrus-400` | `#A19C26` | - | `oklch(0.6763 0.1326 107.0)` | - |
| `--color-citrus-500` | `#706B13` | - | `oklch(0.5165 0.1030 106.0)` | - |
| `--color-citrus-700` | `#49460E` | - | `oklch(0.3856 0.0738 106.3)` | - |
| `--color-citrus-900` | `#302F0B` | - | `oklch(0.2977 0.0534 107.7)` | - |
| `--color-mist-50` | `#F0F6FD` | - | `oklch(0.9706 0.0114 252.1)` | - |
| `--color-mist-100` | `#DCE6F0` | - | `oklch(0.9203 0.0174 248.0)` | - |
| `--color-mist-200` | `#B6CCE3` | - | `oklch(0.8361 0.0402 249.5)` | - |
| `--color-mist-400` | `#7E9FC9` | - | `oklch(0.6935 0.0722 254.7)` | - |
| `--color-mist-500` | `#5579AD` | - | `oklch(0.5714 0.0907 257.5)` | - |
| `--color-mist-700` | `#345889` | - | `oklch(0.4572 0.0907 256.5)` | - |
| `--color-mist-900` | `#223959` | - | `oklch(0.3420 0.0636 256.9)` | - |
| `--color-leaf-50` | `#F0F8ED` | - | `oklch(0.9701 0.0168 137.0)` | - |
| `--color-leaf-100` | `#D2E4CF` | - | `oklch(0.8997 0.0341 141.2)` | - |
| `--color-leaf-200` | `#A9CDAA` | - | `oklch(0.8126 0.0619 145.7)` | - |
| `--color-leaf-400` | `#76A980` | - | `oklch(0.6874 0.0809 149.9)` | - |
| `--color-leaf-500` | `#49784E` | - | `oklch(0.5271 0.0832 146.8)` | - |
| `--color-leaf-700` | `#265D3B` | - | `oklch(0.4313 0.0814 154.0)` | - |
| `--color-leaf-900` | `#183B26` | - | `oklch(0.3194 0.0557 155.2)` | - |
| `--color-ember-50` | `#FFF3EE` | - | `oklch(0.9722 0.0146 44.2)` | - |
| `--color-ember-100` | `#FFE6DC` | - | `oklch(0.9425 0.0307 43.1)` | - |
| `--color-ember-200` | `#FFAC91` | - | `oklch(0.8186 0.1052 38.8)` | - |
| `--color-ember-400` | `#FF835C` | - | `oklch(0.7426 0.1605 38.1)` | - |
| `--color-ember-500` | `#F25425` | - | `oklch(0.6552 0.2021 36.2)` | - |
| `--color-ember-700` | `#AD3512` | - | `oklch(0.5040 0.1620 35.7)` | - |
| `--color-ember-900` | `#74260F` | - | `oklch(0.3843 0.1148 36.4)` | - |

### Radius (12, `*` dipromosikan dari SOT halaman 06)

`--radius-4`, `--radius-8`, `--radius-10 *`, `--radius-12`, `--radius-14 *`, `--radius-16`, `--radius-20`, `--radius-24`, `--radius-28`, `--radius-32`, `--radius-40`, `--radius-999`.

### Jarak (22), Breakpoint (3 + SOT), Tipografi

- Jarak: `--spacing-2` sampai `--spacing-96` (kelipatan 4 px utama, 2 px optis).
- Breakpoint: `--breakpoint-640`, `--breakpoint-960`, `--breakpoint-1280` + media query responsif aplikasi `390px`, `720px`, `721px` di halaman 06 SOT.
- Font: `--font-sans` (`"Instrument Sans", sans-serif`), `--font-body` (`"IBM Plex Sans", sans-serif`), `--font-mono` (`"IBM Plex Mono", monospace`).
- Bobot: `--font-weight-400`, `500`, `600`, `700`.
- Ukuran (20): `--text-11`..`--text-16`, **`--text-17 *`** (`17px`), `--text-18`, `--text-20`, `--text-22`, `--text-24`, `--text-28`, `--text-32`, `--text-36`, `--text-40`, `--text-48`, `--text-56`, `--text-64`, `--text-80`, `--text-96`.
- Leading (5): `--leading-1`, `11` (`1.1`), `12` (`1.2`), `14` (`1.4`), `15` (`1.5`).
- Tracking (7): `--tracking-n0055`, `--tracking-n004`, `--tracking-n0025`, `--tracking-n001`, `--tracking-0`, **`--tracking-004 *`** (`0.04em`), `--tracking-006`.

## Papan sistem desain & paritas terverifikasi (2026-12-31)

| Papan | ID | Ukuran akhir (fitted) | Status |
| --- | --- | --- | --- |
| [00 · System index](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=FPMzOvVFsK) | `FPMzOvVFsK` | `1600 x 900` | Verified (`ovX=False`, `unexp=0`) |
| [01.1 · Palette, type & corners](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=phzsG8fAZm) | `phzsG8fAZm` | `1440 x 1010` | Verified (`ovX=False`, `unexp=0`) |
| [01.2 · Color roles & contrast](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_-D4a1n0UA) | `_-D4a1n0UA` | `1440 x 1170` | Verified (`ovX=False`, `unexp=0`) |
| [01.3 · Layout & motion](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=YDYPqtDdNg) | `YDYPqtDdNg` | `1440 x 1005` | Verified (`ovX=False`, `unexp=0`) |
| [02.1 · Symbols, marks & media](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=q3xskjaFHF) | `q3xskjaFHF` | `1440 x 735` | Verified (`ovX=False`, `unexp=0`) |
| [03.1 · Component gallery](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=A2h82WeB4x) | `A2h82WeB4x` | `1440 x 1815` | Verified (`ovX=False`, `unexp=0`) |
| [03.2 · Interaction states](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=bdePcymOGj) | `bdePcymOGj` | `1520 x 1030` | Verified (`ovX=False`, `unexp=0`) |
| [03.3 · Anatomy & accessibility](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=LELEKCzV7u) | `LELEKCzV7u` | `1440 x 970` | Verified (`ovX=False`, `unexp=0`) |
| [03.4 · Usage guidelines](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=ZZ5HcnxCSx) | `ZZ5HcnxCSx` | `1440 x 810` | Verified (`ovX=False`, `unexp=0`) |
| [04.1 · Loading, feedback & recovery](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Pr7ifnL7Pm) | `Pr7ifnL7Pm` | `1440 x 1040` | Verified (`ovX=False`, `unexp=0`) |
| [05 · Team capacity / 1440 / Light](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=zLWugYZ5ZN) | `zLWugYZ5ZN` | `1440 x 830` | Verified (`ovX=False`, `unexp=0`) |
| [05 · Team capacity / 1440 / Dark](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=jh28qI7POV) | `jh28qI7POV` | `1440 x 830` | Verified (`ovX=False`, `unexp=0`) |
| [05 · Team capacity / 390 / Light](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Ucwyh0z15j) | `Ucwyh0z15j` | `390 x 1030` | Verified (`ovX=False`, `unexp=0`, stress OK) |
| [05 · Team capacity / 390 / Dark](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_rtyyvLYDb) | `_rtyyvLYDb` | `390 x 1030` | Verified (`ovX=False`, `unexp=0`) |
| [05 · Code & Log / 1440 / Light](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=ohg0vdyGyu) | `ohg0vdyGyu` | `1440 x 635` | Verified (`ovX=False`, `unexp=0`) |
| [05 · Code & Log / 1440 / Dark](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5DYFy88EhB) | `5DYFy88EhB` | `1440 x 635` | Verified (`ovX=False`, `unexp=0`) |

Lihat log lengkap verifikasi dan aturan migrasi di [.factory/research/02.md](../.factory/research/02.md).
