# CityLightAI

**Camera-based adaptive traffic recommendations with verifiable decision records on Solana Devnet.**

**Browser edition:** open the [CityLightAI website](https://amirmurat.github.io/CityLightAI/), run real YOLOX analysis on the reference or your own short video, inspect the recommendations, and optionally publish evidence through Phantom/Solflare on Devnet. No Python installation, cloud VM or private publisher key is required by the website. See [browser usage, limitations and deployment](docs/BROWSER.md).

## Demo Day · кратко по-русски

CityLightAI — адаптивный светофор с проверяемым журналом решений в Solana. Камера (YOLOX в браузере) считает очередь на подходах A и B, контроллер с правилами безопасности рекомендует, кому дать зелёный, а отпечаток (SHA-256) каждого решения записывается программой `citylight_audit` в Solana Devnet. Изменить или удалить запись нельзя даже нам.

| Критерий Demo Day | Где это в проекте |
|---|---|
| Идея и актуальность | Пробки в Алматы; решения «умного» светофора должен уметь проверить город, водители, суд |
| Техническая реализация | Сайт с анализом видео в браузере, подключение Phantom/Solflare, публикация и проверка в Devnet; программа на Rust + Anchor (`programs/citylight_audit`) |
| Применение Web3 | Журнал решений на PDA, цепочка хешей, проверка публикатора; блок **Try to fake it** — подменить данные и увидеть, что Solana их отвергает |
| GitHub и документация | Этот README, `docs/` (архитектура, данные, симуляция), тесты Python и TypeScript |
| Live demo | [amirmurat.github.io/CityLightAI](https://amirmurat.github.io/CityLightAI/): 1 · See the queue → 2 · Understand the decision → 3 · Check on Solana → Try to fake it |

**Как показать Web3 за 30 секунд:** в блоке «Try to fake it» выбрать решение #1 → «Verify against Solana» (хеш совпадает с хешем, прочитанным из Devnet) → «Change the data (B +5 cars)» → снова «Verify against Solana» → «Rejected».

### Start the browser edition locally

```sh
pnpm install --frozen-lockfile
node scripts/prepare-browser.mjs
pnpm dev
```

Choose a video up to 30 seconds / 100 MB and draw two approach regions before analysis. Video stays on your device. Model download is about 36 MB; speed depends on your device. Browser results have their own evidence hashes and must be published separately from the reference receipts. A browser wallet with test SOL is required only for new Devnet publication. Controller tests cover the TypeScript port against the saved Python run.

CityLightAI observes two visible approaches in a licensed intersection video, detects/tracks vehicles, estimates stopped queues, recommends bounded signal phases, and commits decision evidence to an authorization-enforcing Solana program. The dashboard explains the recommendation and links to actual receipt accounts.

This MVP processes prerecorded video and replays computed detections. It does not control physical traffic infrastructure. The signal timings are accelerated demonstration values. No citywide reduction in congestion, waiting time, fuel use or emissions is claimed.

## What works

- YOLOX-S inference on the source video using OpenCV DNN on CPU; enlarged road crops improve small-vehicle visibility.
- Timestamped IoU tracks, visible stopped-vehicle estimates, manually calibrated approach regions.
- A deterministic controller with bounded green, yellow/all-red transitions, maximum service wait, demand smoothing and stale-input fallback.
- React operator dashboard with synchronized video/detections, queues, recommendations and explanations.
- Rust/Anchor run registry and append-only receipt instructions. Program checks publisher authorization, sequence and previous commitment.
- Independent TypeScript verification from Devnet RPC, including evidence hash, account owner/discriminator, expected operator, approved policy and receipt chain.
- Local inference-to-publication job; RPC failure leaves recommendations available and publication explicitly pending. Publication can be retried without creating duplicate receipts.

## Run locally

The browser edition is the default free deployment. The older Python backend remains available for local reproduction; it is not required by GitHub Pages.

The operator workspace now includes a phase timeline, playback speed, detection overlays, full-run JSON export and browser SHA-256 verification. Browser verification compares evidence against the saved receipt hash; use the CLI for a fresh RPC verification.

For teammates recording the demonstration, the shared GitHub Pages version starts with a replay of the original processed run and actual Devnet records. The browser edition also supports new on-device inference and optional wallet publication. See [browser instructions](docs/BROWSER.md).

Requires Python 3.12, Node.js 22+ and pnpm. Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.lock.txt
pnpm install --frozen-lockfile
.\scripts\download-assets.ps1
.\scripts\restore-demo.ps1
pnpm build
.\.venv\Scripts\python.exe -m uvicorn backend.app:app --host 127.0.0.1 --port 8000
```

For the older backend UI, set `$env:VITE_BROWSER_MODE='false'` before the build or frontend development command. Open http://127.0.0.1:8000 after a backend-mode build. For frontend development, run `pnpm dev` in a second terminal and open http://127.0.0.1:5173; in backend mode Vite proxies `/api` to Python.

Downloaded assets are excluded from Git and must be fetched on a fresh clone. The downloader verifies SHA-256 against the pinned source files. Model and video details are in [data provenance](docs/DATA.md).

### Generate observations

```powershell
.\.venv\Scripts\python.exe -m backend.process
```

Or click **Run detection & publish**. CPU processing is substantially slower than video playback on the current machine. The dashboard labels output as computed replay; a 9.2-second clip is not a real-time camera deployment. Do not interpret missing detections as certainty that a road is empty.

### Solana

Program: `AbgBg2HV8yVGUmtuZKUpifxitbhWwQ1qgrH4m158LSUx` on Devnet. [Explorer](https://explorer.solana.com/address/AbgBg2HV8yVGUmtuZKUpifxitbhWwQ1qgrH4m158LSUx?cluster=devnet).

```powershell
pnpm chain wallet
pnpm chain balance
pnpm chain publish
pnpm chain verify
pnpm chain negative
```

The configured demo operator public key is in `data/program.json`. Publishing requires its development-only keypair in `.secrets/publisher.json` (or `CITYLIGHT_KEYPAIR`). The current local keypair is excluded from Git. A fresh clone must use its own operator key and explicitly update the trust configuration, or obtain the demo key through a private team handoff. Never publish private keys.

For another Devnet RPC, set `SOLANA_RPC_URL`. Mutation commands check the Devnet genesis hash and reject other networks. Only test SOL is needed; do not send mainnet assets. Account storage and deployment consume test SOL, so the operator needs faucet funds. For deployment with a local Linux/WSL toolchain, use Anchor 0.31.1 and `anchor build`/`anchor deploy`; the initial implementation was built/deployed through Solana Playground. After building in Playground, ensure the generated interface reflects `register_run` and `record_decision` before deployment. See [architecture](docs/ARCHITECTURE.md).

## Validate

```powershell
.\.venv\Scripts\python.exe -m pytest -q
pnpm test:chain
pnpm build
pnpm chain verify
pnpm chain negative
python -m backend.benchmark
```

Controller tests exercise severe imbalance over time, clearance durations, conflicting-green prevention, stale data and monotonic timestamps. Serialization tests check Python/TypeScript compatibility and tamper detection. RPC verification reads actual program-owned accounts. Negative on-chain tests verify unauthorized publishers, wrong sequence and broken previous commitments using transaction simulation; they do not imply a real exploit was broadcast.

The dashboard also shows a reproducible simplified closed-loop queue comparison against two fixed timing targets. It uses identical synthetic arrivals, ten seeds and the same controller constraints; it includes unfinished vehicles in waiting. It is separate from the camera clip and not a calibrated traffic simulator. Overload exposes a capacity limit, rather than a claim of universal adaptive improvement. See [benchmark protocol](docs/BENCHMARK.md) and raw trials in `data/benchmark.json`.

## Demo script (under three minutes)

1. Play the reference clip. Show actual vehicle boxes and the two approach regions.
2. Seek to about 2 seconds: the stopped queue at B becomes visible to the estimator.
3. Use **Understand the decision** to seek to 5.1 seconds: explain the transition through yellow/all-red to a B-green recommendation and its bounded duration. Approach A/B labels appear directly on the video.
4. Open the corresponding finalized receipt in Explorer and the downloadable evidence bundle.
5. Run `pnpm chain verify` to read the chain independently; demonstrate rejection of an altered evidence bundle and unauthorized publisher.
6. Explain that video cannot respond to a recommended signal. Traffic-effectiveness comparison requires a separate closed-loop simulation or supervised pilot.

The model's class scores are detection scores, not probabilities that a traffic-control decision is correct. Camera truth, coverage, actual signal application, and municipal demand for a public ledger remain separate validation questions.

## Scope and next step

Two visible incoming regions, one video, one virtual two-phase controller, one Devnet audit trail. Pedestrian phases, turn movements, unseen approaches, bus priority, citywide coordination and proprietary GPS APIs are outside this MVP.

Next: annotate additional clips, improve tracking/camera-motion handling, benchmark perception, compare against fixed-time/actuated baselines in SUMO with identical demand and seeds, and interview municipal operators. Then shadow mode, signal-engineer-approved plans and supervised hardware integration. Survey responses describe reported pain in a small sample; they are not measured traffic improvements or purchase commitments.

## License

Project code: MIT. YOLOX model: Apache-2.0. Reference footage: Pexels License, credited separately. AI-assisted development is disclosed in [implementation notes](docs/IMPLEMENTATION.md).
