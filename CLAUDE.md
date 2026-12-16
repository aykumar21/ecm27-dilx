# CLAUDE.md: Team DIL-X, ECM 2027 sim track (Team ID ECM-318)

## Goal
Build a policy for the Galbot `ChamberServiceTask` in Isaac Sim 6.0.1. Score = **sum over 20 automatic episodes, max 13 each (260)**. Ties are broken by less simulated time, then less wall-clock time. The policy ships as a Docker image running a gRPC client.
- **Deadline: 30 Dec 2026, 12:00 SGT (not extended).** To see a result before the deadline, the first submission must go in by **about 22 Dec**.
- **Only the LAST submission counts** (max 5 valid). Never submit something that scores worse locally than the previous one.
- The leaderboard (14 Dec) has five teams at 260/260, so a top-6 finish needs about 98%. Reliability on every stage matters.

## Read first
- `team/PLAN.md`: workstreams A–F and the timeline
- `team/setup/SETUP.md`: install, data, interface details
- `team/docs/ecm27_technical_primer.pdf`: physics, kinematics, scoring thresholds
- `README.md` and `docs/`: the organisers' docs (everything outside `team/` is upstream code)

## Repo rules
- Our code lives in `team/` only. Don't edit upstream files; sync with `git fetch upstream && git merge upstream/main`.
- Never commit data, checkpoints, `.venv/`, `.deps/`, `logs/` or `eval_result/` (see `.gitignore`).
- Commit as small, focused commits on `main` with clear messages.

## Hard rules from the organisers (Discord/website, up to 16 Dec)
- Runtime policy inputs: **cameras + proprioception only**. Simulator object poses, and object positions read from scene files, are forbidden at runtime (allowed offline for labels and local eval).
- **Allowed:** approximate positions from the demos as a *seed* for a camera search; demo arm motions (grasp approaches, wiping patterns) as references with targets adjusted from camera estimates; asset geometry; hybrid scripted + learned policies; MoE/model switching; own teleop demos; augmentation and re-rendering; public pretrained weights.
- **Randomisation in the sim eval:** only the robot base (±0.10 m, ±10° around (0.40, −0.85) m, yaw 90°) and the sponge (±5 cm). Boxes and chamber are fixed in sim, but keep camera-based estimation: boxes will move in the physical-robot stage.
- Only the **original scene** is scored, not the background scene. num_envs=1. **CPU physics**, so always run locally with CPU physics too.
- `eef_pos`/`eef_quat` are in the **world frame** (relative to the env origin, quaternion xyzw). Arm actions are EEF poses in the **robot root frame**. Legacy 20-D actions are accepted.
- **Wiping (6 pts = sponge pickup + 5 faces):** the detection rule is unpublished. Do real back-and-forth strokes on every face (floor, X−, X+, Y−, Y+) for several seconds each; never a single press-and-hold. Watch for the sponge slipping out of the gripper on wall contact.
- **Eval machine:** RTX 5090 32 GB (or equivalent) shared by the simulator and our container; **the container has no network access** (bundle all weights); no startup or per-step timeouts; limits are 15 min sim time and 300 min wall clock per episode.
- HDF5 demos are the authoritative data. Batch 2 HDF5 has no images; the LeRobot v3 copies of all 4 batches (incl. a repaired batch 2) are under `Roco_ChamberTask_LeRobot_v30/`.
- **Submission** (never do it without the user's explicit go-ahead): Docker archive in a private HF repo → give HF user `sgeaichallenge` read access → FormSG form with a .txt (HF repo link, archive filename, commit SHA, archive SHA256, CPU/RAM/GPU-memory needs) → post Team ID ECM-318 + repo + form response ID in #policy-containers-and-submission. Don't push to the submission repo while it's queued.

## Useful resources
- Official ACT baseline: HF model `sgeaichallenge/ecm27_sim_track` (3 cameras at 224×224 + 77-D state → 20-D action, chunk 100, trained on batch 1)
- Dataset: HF `sgeaichallenge/ecm2027_sim_data` (about 2.9 GB per episode; download selectively)
- Mock evaluator, no simulator needed: `PYTHONPATH=. python team/tools/mock_eval_server.py`
- Real evaluator: `team/setup/smoke_test_sim.sh` (wraps `scripts/run_eval_env.sh` under `xvfb-run`)
- 20-D legacy wheel actions → 19-D base: `team/policy/policy.py::legacy_wheels_to_base`

## Working on this machine
- Activate the env with `source .venv/bin/activate` (Python 3.12). Run long jobs (installs, simulator, training) inside `tmux`, with logs in `logs/`.
- Before downloading data, check `df -h`: the full dataset is about 1.5 TB.
- Submission: private HF repo with read access for `sgeaichallenge`, then the form.gov.sg link the organisers sent by email.
