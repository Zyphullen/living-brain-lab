# Changelog — Living Brain Lab

by **Zyphullen**

## v1.1 — Clean Engine 🧬

1. 🧩 **Clean inputs:** `80` inputs = `64` features + `16` dataset signatures → **`0%`** input-slot collisions (v1.0: `5.2%`) · train-only scaling.
2. 🔒 **Strict `65/15/20` Train / Val / Locked-Test split** — RL Self-Coach reads **Val** only, Cold Exams use the **Locked Test**.
3. 📊 **Honest live metrics:** Live Recent Forgetting · Last-10-Exam Avg · Retention Reliability · Twin A / Twin B / Combined / RanPAC breakdown · INT8 check across all 20/21 skills.
4. ⚡ **`1.32×–1.46×` faster** Chrome training.
5. 🆕 **5 new v1.1 contenders `#36–#40`**, all `980 KB < 1 MB` · 1-click `🎯 Next 5 (#36–#40)`.
6. 🐧 **Zero-reset live Skill #21 (Penguins)** injection at `S3 R1` (`#39`, `#40`).
7. 🏆 **16.4-min PC benchmark (Locked Test, 5 cores, 215 steps/s):** `#36` **`87.0%` peak** (`86.5%` Last-10 Avg, `85.9%` latest, `3.0%` live forgetting) · `#37` `86.5%` peak, lowest live forgetting `2.1%`, `99.5%` INT8 match.
8. 🐧 **Live Penguins:** `#39` `0.0% → 94.2%` (peak `86.4%`, `20/21`) · `#40` `0.0% → 95.7%` (peak `86.5%`, `20/21`) · identical weight hashes before and after injection.
9. ⚠️ **Honest caveat:** `Glass` (`53–70%`) is still the one skill under `70%`.

## v1.0 — Zyphullen Champion 🏆

1. 🏆 **`#35 v1.0 Zyphullen Champion`** — one permanent brain combining every proven winner from `v0.1 → v0.9`.
2. ▶️ **1-click `🏆 Train Champion (#35)`** — pre-selected and paused on load.
3. 🧭 **Tuned RL Self-Coach** — exploration annealed `0.50 → 0.25` on long runs.
4. 📋 **`=== v1.0 Champion Summary ===`** added to `Copy Records`.
5. 🎯 **Result:** `82.7%` peak Cold Exam (`19/20`) at `S3 R18` in 22.6 min · `4.4%` forgetting · `947.3 KB`.
6. 🌙 **Overnight endurance:** `269.3 min` (`4.5 h` · `3,596` waves · `1,078,715` steps · `947.4 KB`) with zero collapse · peak **`84.9%` (`20/20`)** at `S22 R16` (`4` straight `20/20`s) · holding `83.4%` (`19/20`) at `S36 R19` · `0.8%` dead neurons · lifetime avg forgetting `3.9%`.

## v0.9 — RL Self-Coach 🎮

1. 🎮 Tabular RL Self-Coach picks Drill / Cool / Push / Sync / Balanced each wave.
2. 🪶 Light weight decay (`1e-4`) on the bottleneck.
3. ✅ First Steady `20/20` at `S2 R16`.
4. 📉 Tamed weight norm and cut dead neurons 5×.

## v0.8 — Compression & Seed 🗜️

1. 🗜️ INT8 Steady EMA twins (stored as INT8).
2. 🔻 32-wide Bottleneck between hidden and answers.
3. 🎲 Training seed setting.
4. 🛡️ Cut forgetting in half.

## v0.7 — 20 Skills, Multi-Core & Vault 🗂️

1. 📚 Staged 20 curriculum (`5 → 10 → 15 → 20` skills).
2. 🆕 6 new datasets: Heart, Diabetes, Seeds, Vehicle, Parkinsons, Spine.
3. ⚙️ Multi-Core Web Workers engine.
4. 💾 Permanent IndexedDB Vault keeps every brain across versions.

## v0.6 — Slow-Trunk, Cooled Twists & Replay 🐢

1. 🐢 Slow-Trunk learning.
2. ❄️ Cooled Twists.
3. ⚖️ Sqrt Class-Balanced Replay.
4. 🎯 First `20/20` at `82.5%`.
5. 🔌 Twin Bridge OFF beat ON.

## v0.5 — Growing Core-Protected Brain 🌱

1. 🌱 Zero-damage growth of the hidden layers.
2. 🛡️ Protected core memory for old skills.

## v0.1–v0.4 — Permanent ≤ 1 MB Brains 🧠

1. 🧠 Permanent brains capped at `≤ 1 MB`, never replaced.
2. 👯 Equal Twin halves inside every brain.
3. 🧮 Protected Core RanPAC exact memory layer.
4. 📈 Climb from a `54%` naive baseline to `80.7%` with the RanPAC Hybrid.
