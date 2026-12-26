# Living Brain Lab v1.1

by **Zyphullen** · 100% offline continual-learning AI sandbox in a single HTML file.

🚀 **Live demo:** https://zyphullen.github.io/living-brain-lab/

💻 **Run offline:** download `index.html` and open it in your browser. No install, no internet needed.

![Living Brain Lab v1.1 — Next 5 selected](screenshots/v11-next5-selected.png)

## 🧠 What it does

1. 🧬 Trains permanent **≤ 1 MB** neural brains right in your browser.
2. 📚 Learns **20 real bundled datasets**, plus a live **21st skill (Penguins)**, wave after wave.
3. ♾️ Never replaces or resets the model — the same brain keeps growing and learning.

## 🧬 v1.1 Clean Engine

1. 🧩 **Clean inputs:** **`80`** inputs = **`64`** features + **`16`** dataset signatures → **`0%`** input-slot collisions (v1.0: `5.2%`).
2. 📏 **Train-only scaling** on every tabular skill.
3. 🔒 **Strict `65/15/20` Train / Val / Locked-Test split** with `0` overlap — the RL Self-Coach only reads **Val**, Cold Exams score on the **Locked Test**.
4. 📊 **Honest live metrics:** Live Recent Forgetting · Last-10-Exam Avg · Retention Reliability · Twin A / Twin B / Combined / RanPAC breakdown · INT8 check across all 20/21 skills.
5. ⚡ **`1.32×–1.46×` faster** Chrome training than v1.0.
6. 🆕 **5 new v1.1 contenders `#36–#40`**, all **`980 KB < 1 MB`**.
7. 🐧 **Zero-reset live Skill #21 (Penguins)** injection at `S3 R1` on `#39` and `#40`.

## 🏆 v1.1 Real 16.4-Minute PC Benchmark (Locked Test · 5 cores · 215 steps/s)

1. 🥇 **`#36 v1.1 Clean Champion`:** **`87.0%` peak** · `86.5%` Last-10-Exam Avg · `85.9%` latest · `3.0%` live forgetting · `Iris 97%` · `Wine 97%` · `Seeds 100%`.
2. 🧮 **`#37 v1.1 Clean RanPAC`:** **`86.5%` peak** · lowest live forgetting **`2.1%`** · `1.0×` RanPAC (zero duplicate buildup) · **`99.5%`** INT8 match.
3. 🐧 **`#39 v1.1 + Live Skill #21`:** Penguins auto-injected at `S3 R1` (`60,000` steps) with **zero weight reset** (identical weight hashes) · `0.0% → 94.2%` · **`86.4%` peak** (`20/21`).
4. 🐧 **`#40 v1.1 Full Stack`:** Penguins auto-injected at `S3 R1` (`60,000` steps) with **zero weight reset** (identical weight hashes) · `0.0% → 95.7%` · **`86.5%` peak** (`20/21`).
5. ⚠️ **Honest caveat:** `Glass` (`53–70%`) is the one skill still under `70%`, keeping every brain 1 skill short of `20/20` / `21/21`.

![Living Brain Lab v1.1 — training active](screenshots/v11-training-active.png)

## 🌙 v1.0 Overnight Endurance Milestone

1. ⏱️ **`#35 v1.0 Zyphullen Champion`** ran **`269.3 min`** (`4.5 h` · `3,596` waves · `1,078,715` steps · `947.4 KB`) with zero collapse.
2. 🎯 **Peak `84.9%` (`20/20`)** at `S22 R16` — `4` straight `20/20`s.
3. 🛡️ Still holding **`83.4%` (`19/20`)** at `S36 R19` · `0.8%` dead neurons · lifetime avg forgetting `3.9%`.

## 🔍 What we discovered (`v0.1 → v1.1`)

1. 🧠 **Permanent ≤ 1 MB brains + Protected Core RanPAC** (`v0.1–v0.5`) — a fixed-size brain that keeps learning without being replaced.
2. 🐢 **Slow-Trunk + Cooled Twists + Sqrt Class-Balanced Replay** (`v0.5–v0.6`) — first `20/20` at `82.5%`; Twin Bridge OFF beat ON.
3. 🗂️ **20 real offline datasets + Multi-Core Web Workers + Permanent IndexedDB Vault** (`v0.7`) — more skills, faster training, brains saved forever.
4. 🗜️ **INT8 Steady EMA + 32-wide Bottleneck compression** (`v0.8`) — cut forgetting in half.
5. 🎮 **Tabular RL Self-Coach + light bottleneck weight decay** (`v0.9`) — first Steady `20/20` at `S2 R16`, tamed weight norm and cut dead neurons 5×.
6. 🏆 **Single combined Champion** (`#35 v1.0 Zyphullen Champion`) — `82.7%` peak Cold Exam, `4.4%` forgetting; overnight `84.9%` (`20/20`).
7. 🧬 **v1.1 Clean Engine** — `0%` input clashes + strict Locked Test → `87.0%` peak and live Skill #21 with zero reset.

## 📚 The 20 skills + live Skill #21

1. 🌸 Iris · 🍷 Wine · 🔢 Digits 0–4 · 🔢 Digits 5–9 · 📱 SMS
2. 👕 Fashion · 🎗️ Cancer · 🔷 Glass · 📡 Ionosphere · 🔊 Sonar
3. ⚖️ Balance · 🦠 Ecoli · ➗ Maths · 💬 Q&A · ❤️ Heart
4. 🩺 Diabetes · 🌾 Seeds · 🚙 Vehicle · 🧬 Parkinsons · 🦴 Spine
5. 🐧 **Skill #21 Penguins** — hidden until `S3 R1`, then injected live with zero reset (`#39`, `#40`).

## 🕹️ How to use

1. 📂 Open the live demo or `index.html`.
2. 🎯 `🎯 Next 5 (#36–#40)` is pre-selected and paused on load.
3. ▶️ Press **▶ Start Training**.
4. 📋 Press **Copy Records** to copy the results.

## ⚖️ Honest scope

1. 🔬 A small-scale continual learning research sandbox on classic tabular, tiny-vision and intent datasets.
2. 🚫 Not an LLM, and not runaway recursive self-improvement.
3. 📶 Cold Exams are held-out tests on unseen rows; 100% accuracy on noisy real-world data is not realistic.

---

Made by **Zyphullen** ❤️
