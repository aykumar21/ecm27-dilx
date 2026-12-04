# CLAUDE.md: Team DIL-X, ECM 2027 sim track (Team ID ECM-318)

## Goal
Build a policy for the Galbot `ChamberServiceTask` in Isaac Sim 6.0.1 and maximise the **mean score over 20 automatic episodes** (0–13 each). The policy ships as a Docker image running a gRPC client. **Deadline: 30 Dec 2026, 12:00 SGT. Only the LAST submission counts (max 5 scored).** Never submit a policy that scores worse locally than the previous one.

## Read first
- `team/PLAN.md`: workstreams A–F and the timeline
- `team/setup/SETUP.md`: install, data, interface details
- `team/docs/ecm27_technical_primer.pdf`: physics, kinematics, scoring thresholds
- `README.md` and `docs/`: the organisers' docs (everything outside `team/` is upstream code)

## Repo rules
- Our code lives in `team/` only. Don't edit upstream files; sync with `git fetch upstream && git merge upstream/main`.
- Never commit data, checkpoints, `.venv/`, `.deps/`, `logs/` or `eval_result/` (see `.gitignore`).
- Commit as small, focused commits on `main` with clear messages.

## Hard rules from the organisers (Discord, up to 30 Nov)
- Runtime policy inputs: **cameras + proprioception only**. Simulator object poses are forbidden at runtime (allowed offline for labels and local eval). Object shapes from the assets are OK; their positions from the scene files are not.
- `eef_pos`/`eef_quat` are in the **world frame** (relative to the env origin, quaternion xyzw). Arm actions are EEF poses in the **robot root frame**.
- Evaluation uses **CPU physics**, so always run locally with CPU physics too.
- The official runs randomise the robot base (±0.10 m, ±10°), the sponge, **and slightly the boxes and chamber**. Never hard-code object positions.
- Hybrid scripted + learned policies are allowed; public pretrained weights are allowed.
- HDF5 demos are the authoritative data; `galbot.zip` LeRobot copies are deprecated. Batch 2 HDF5 has no images (re-render, or use the repaired LeRobot v3 copy once confirmed).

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
