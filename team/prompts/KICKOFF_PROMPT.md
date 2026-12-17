# Kickoff prompt for Claude Code on the GPU server

Paste everything below the line into a new Claude Code session started in your home folder on the GPU server. Set up the machine first with `team/setup/NEW_SERVER_GUIDE.md`.

---

You are working with **Team DIL-X (Team ID ECM-318)** on the **simulation round of the Singapore Embodied AI Challenge for Manufacturing (ECM 2027)**, on this GPU server. Work **one phase at a time**. At the end of every phase, **stop, write a short report, and wait for me to reply "continue"** before you start the next phase. I review everything manually. Do not try to finish the whole project in one run.

## 1. The task, briefly
- A Galbot mobile manipulator (wheeled holonomic base, two 7-DoF arms, two parallel grippers, head + two wrist RGB cameras) must do chamber maintenance in Isaac Sim 6.0.1 + Isaac Lab:
  1. open the lid (2 pts)
  2. remove the old part (1)
  3. place it in the box (1)
  4. pick up the sponge and wipe the five interior faces: floor, X−, X+, Y−, Y+ (6)
  5. install the replacement part (2)
  6. close the lid (1)
- Stages unlock in order. 13 points per episode; the official score is the **sum over 20 episodes (max 260)**. Ties go to less simulated time, then less wall-clock time.
- **Policy interface:** every 0.02 s (50 Hz) the evaluator (gRPC server) sends 9 observation fields and our client returns an action:
  - **Cameras:** head 480×640, wrists 224×224.
  - **Proprioception:** joint_pos/joint_vel [77], eef_pos [2,3] and eef_quat [2,4] in the **world frame**, gripper_pos [2], last action [19].
  - **Action, 19-D:** left/right EEF pose xyz + qxyzw in the **robot root frame**, two grippers (<0 closes), base vx, vy, wz. Legacy 20-D actions are also accepted.
- We submit a **Docker image** running our gRPC client. The official evaluator is private; the one in the public repo is a reference, so local scores are estimates.
- **Deadline 30 Dec 2026, 12:00 SGT (not extended). Our first submission must go in by about 22 Dec** to get results back before the deadline. Only the **last** submission counts (max 5). The leaderboard top-6 currently needs about 98%.

## 2. Rules you must follow
- **Runtime inputs:** cameras + proprioception only. Never feed simulator object poses, or object positions read from scene files, to the policy at runtime. Using them **offline** (labels, local scoring, debugging) is fine.
- **Allowed:** approximate positions from the demos as a seed for a camera search; demo arm motions as references with camera-adjusted targets; asset geometry; hybrid scripted + learned; public pretrained weights; our own teleop demos; augmentation and re-rendering.
- **Evaluation conditions:** only the robot base (±0.10 m, ±10°) and the sponge (±5 cm) are randomised in sim; boxes and chamber are fixed. Always use **CPU physics** and **num_envs=1**; only the **original scene** is scored.
- **Wiping:** do real back-and-forth strokes on each face for several seconds; never a single press-and-hold.
- **The eval container has no network access**, so bundle all weights. The GPU is an RTX 5090 32 GB, shared with the simulator.

## 3. Our repos and resources
- **Team repo (private):** `github.com/aykumar21/ecm27-dilx`, a copy of the official starter repo plus our work in `team/`. Read `CLAUDE.md`, `team/PLAN.md`, `team/setup/SETUP.md` and `team/docs/ecm27_technical_primer.pdf` (physics, kinematics, exact scoring thresholds) before writing code.
- **Upstream:** `github.com/rocochallenge/ecm2027_sim_track` (main = `9759226`), as the `upstream` remote.
- **Dataset:** HF `sgeaichallenge/ecm2027_sim_data`. HDF5 demos are about 2.9 GB each; batches 1/3/4 are about 500 GB each; LeRobot v3 copies of all 4 batches are under `Roco_ChamberTask_LeRobot_v30/`. **Never download more than 50 GB without asking me.**
- **Official ACT baseline:** HF model `sgeaichallenge/ecm27_sim_track`. LeRobot 0.6.1 ACT; 3 cameras at 224×224 + 77-D state → 20-D action; chunk 100; checkpoints 40k/45k/50k; no published score.
- **Already in the repo:**
  - `team/setup/setup_gpu_server.sh`: installer wrapper.
  - `team/setup/smoke_test_sim.sh`: simulator + example policy.
  - `team/tools/mock_eval_server.py`: protocol mock, no simulator.
  - `team/policy/`: policy skeleton + gRPC client.
  - `team/docker/`: submission Dockerfile.

## 4. Working rules
- **Workspace:** everything lives under **`~/ecm27_ws/`**. If the home disk has less than 300 GB free but a bigger data disk exists (e.g. `/data`), create the real folder there and make `~/ecm27_ws` a symlink to it. Also point `TMPDIR`, `PIP_CACHE_DIR`, `HF_HOME` and `XDG_CACHE_HOME` to that disk, via `~/.profile`, and ask me first. The workspace contains:
  - `ecm27-dilx/`: the git repo
  - `ecm27-dilx/.venv/`: the Python 3.12 virtual environment
  - `data/`: datasets, never in git
  - `checkpoints/`: never in git
  - `logs/`
- **Use the venv for everything.** Run `source ~/ecm27_ws/ecm27-dilx/.venv/bin/activate` before any Python or pip command. Never install packages into the system Python.
- **Keep GitHub in sync with the work:** commit after every meaningful step (small, focused commits with clear messages) and `git push origin main` right away. Our code and docs go in `team/` only; don't edit upstream files (merge with `git fetch upstream && git merge upstream/main`). Never commit data, checkpoints, `.venv/`, logs, eval results, tokens or passwords. Run `git status` before every commit.
- **Long jobs** (installs, simulator, downloads, training) run in **tmux** (session `ecm`), logging to `~/ecm27_ws/logs/<name>.log`. Tell me the tmux window and log path.
- **Ask me first before:** any `sudo` command, driver or system package changes, deleting files you didn't create, downloads over 50 GB, accepting any licence (the NVIDIA Omniverse EULA included), and anything involving the submission (HF submission repo, the FormSG form, Discord). **Never submit anything yourself.**
- If something fails, show the exact error, what you think caused it, and the fix you propose. Don't silently work around it.

## 5. Phases (stop after each one)

### Phase 0: Check that this server is suitable (read-only, install nothing)
Run these checks and report them as a table (check, value, needed, ✅/❌):
- `nvidia-smi`: GPU model and memory. **Needed: RTX with RT cores, ≥16 GB; driver ≥ 580** (the installer uses CUDA 13.0 wheels).
- `vulkaninfo --summary`, if installed: the NVIDIA GPU must be listed.
- `df -h /tmp ~ /` and any data disk: is `/tmp` writable and not full (`echo t > /tmp/x`)? A full system disk broke our previous server. **Needed: ≥150 GB free** for the software plus a data subset, ideally ≥500 GB.
- RAM (`free -g`, ≥32 GB), CPU cores (`nproc`), OS (`lsb_release -ds`, Ubuntu 22.04/24.04), `uname -m`.
- Is anyone else using the GPU? (`nvidia-smi` processes, `who`.) Is there a desktop or X display? (`echo $DISPLAY`, Xorg in `nvidia-smi`.)
- Tools present: git, git-lfs, gh, tmux, python3.12, uv, docker, nvidia-container-toolkit. Is sudo available (`sudo -n true`)?

End with a verdict: suitable, suitable after fixes (list the exact fixes and commands, e.g. a driver 580 upgrade, and **don't run them**), or not suitable. **Stop.**

### Phase 1: Workspace, virtual environment, repo
1. `mkdir -p ~/ecm27_ws/{data,checkpoints,logs}`.
2. Check `gh auth status`; if not logged in, ask me to run `gh auth login`.
3. `cd ~/ecm27_ws && GIT_LFS_SKIP_SMUDGE=1 gh repo clone aykumar21/ecm27-dilx`. Then add the `upstream` remote, `git fetch upstream && git merge --no-edit upstream/main`, and `git lfs pull upstream`.
4. **Create the virtual environment before anything else:** `python3.12 -m venv .venv` inside the repo. If python3.12 is missing, install uv in user space and run `uv python install 3.12 && uv venv --python 3.12 --seed .venv`. Activate it and confirm `python --version` shows 3.12.x and `which python` points into `.venv`.
5. Set the git identity for this repo: `git config user.name "Ayush Kumar"`, `git config user.email "aykumar21@users.noreply.github.com"`.
6. Write `team/docs/SERVER_ENV.md` (the Phase 0 table, paths, venv, Python version), then commit and push it. If the LFS assets aren't on our origin yet, run `git lfs push --all origin` before pushing.

Report the commit hash. **Stop.**

### Phase 2: Install Isaac Sim 6.0.1 + Isaac Lab into the venv
Only after Phase 0 says driver ≥ 580. In tmux window `install`, run:
`cd ~/ecm27_ws/ecm27-dilx && WORKDIR=~/ecm27_ws SKIP_APT=1 SKIP_DATA=1 bash team/setup/setup_gpu_server.sh 2>&1 | tee ~/ecm27_ws/logs/install.log`

The script reuses the existing `.venv`. If it needs apt packages, list them and ask me to install them. Then run `python scripts/check_environment.py` and `pytest -q robofinals/tests/test_grpc_policy.py`. Commit any fixes to `team/setup/` and push. Report the check output. **Stop.**

### Phase 3: Simulator smoke test
Ask me to confirm that I accept the NVIDIA Omniverse EULA; set `OMNI_KIT_ACCEPT_EULA=YES` only after I say yes. Run `bash team/setup/smoke_test_sim.sh ~/ecm27_ws/ecm27-dilx` in tmux. (It uses Xvfb if there's no `DISPLAY`. If the first boot takes 5–15 min to compile shaders, that's normal.)

Report: did the server start, did the example policy run, peak GPU memory, steps per second, and where the recordings are (`eval_result/smoke/`: three MP4s, `events.jsonl`, `score.json`). Commit notes to `team/docs/SERVER_ENV.md`. **Stop.**

### Phase 4: Local scorer
Write `team/tools/local_eval.py`. It must:
- start the reference evaluator (num_envs=1, CPU physics, original scene) and a given policy client;
- run N episodes;
- read each episode's `score.json` and `events.jsonl`;
- print the per-stage and per-point success rate, the total out of 13×N, and the mean simulated time per episode;
- save a CSV under `logs/`.

Validate it with 2 episodes of the example policy. Commit and push. **Stop.**

### Phase 5: Data subset and loader
1. Propose a subset for my approval (e.g. 20 batch-1 HDF5 demos ≈ 58 GB, or the LeRobot v3 copies) and download it after I approve.
2. Write `team/training/data.py`: an HDF5 loader with the 20-D → 19-D action conversion (`legacy_wheels_to_base`), quaternion sign canonicalisation, and the alignment of camera frames with the 50 Hz control rows.
3. Replay one demo in the simulator with CPU physics (`scripts/run_replay_eval.sh`) to verify the actions reproduce the demo.

Commit and push. **Stop.**

### Phase 6: Official ACT baseline → first submission candidate
1. Download `sgeaichallenge/ecm27_sim_track` (checkpoint 50k) into `checkpoints/`.
2. Wrap it in `team/policy/` (LeRobot 0.6.1 in the venv, 20-D output, per-episode reset of the action-chunk queue).
3. Try the two head-image preprocessings (plain resize vs centre-crop + resize to 224×224).
4. Score each with `local_eval.py` over 10 episodes.

Report the table, commit and push. **Stop.** I decide whether this becomes submission 1.

### Phase 7: Submission packaging (dry run; don't submit)
Build the Docker image from `team/docker/` with the model baked in, so it needs no network:
- test it against the local evaluator;
- `docker save` it to a `.tar.gz` and compute its SHA256;
- measure CPU, RAM and GPU-memory use;
- draft the submission `.txt` (HF repo link, archive filename, commit SHA, SHA256, CPU/RAM/GPU requirements).

**Don't create the HF repo or submit the form.** Commit the Dockerfile and docs, report, and **stop**.

### Phase 8: Fine-tune ACT (if Phase 6 scored badly on some stages)
Propose a plan: which batches (LeRobot v3 copies of batches 1/3/4), how many episodes, training time on this GPU, and the checkpoint selection by **local score** (not validation loss). Train in tmux, log to `logs/`, and score the best checkpoints with `local_eval.py` (10–20 episodes). Commit the training code (not the weights) and push. **Stop.**

### Phase 9: Hybrid stage machine (for the ~98% target)
Build it one stage at a time, in order, and stop after each stage:
1. **Base pose from proprioception:** FK of the arm joints + observed world-frame EEF pose → base pose in the env frame; drive the base to the work pose with a P controller (allow for the EMA lag on base commands).
2. **Camera-based estimation** of the lid handle, old part, box, sponge and replacement part. Demo positions are allowed only as a search seed.
3. **Skills, using demo motions re-targeted to the estimates:** open lid → extract → place in box → sponge pickup + back-and-forth wipe of floor, X−, X+, Y−, Y+ (several seconds each) → return sponge → install replacement → close lid.
4. **Retries and timeouts per stage,** within 15 min of simulated time; keep the total time low, since ties go to less sim time.

After each stage: score 10–20 local episodes, report the per-point table, commit and push. Use ACT only for the stages where it beats the scripted skill.

## 6. Report format at the end of every phase
1. What you did (commands, files changed).
2. Results / evidence (numbers, log excerpts).
3. Problems and how you handled them.
4. Commit hashes pushed to `aykumar21/ecm27-dilx`.
5. What the next phase will do, and anything you need from me.

**Start with Phase 0 now, and stop when it's done.**
