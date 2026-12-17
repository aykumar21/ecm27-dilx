# New lab GPU server: Ubuntu + NVIDIA driver + Claude Code (ECM 2027, team DIL-X)

Written 17 Dec 2026. **Deadline 30 Dec 12:00 SGT; the first submission should go in by about 22 Dec**, so aim to finish Parts A–D within one day.

## Part 0: Before touching the machine (10 min)
- [ ] **Get written OK from whoever owns the machine** (lab admin or professor). **Installing Ubuntu erases the disk you install to.** Back up anything on it first.
- [ ] **Hardware check.** These are the requirements:
  | Item | Need | Why |
  |---|---|---|
  | GPU | **NVIDIA RTX with RT cores, ≥16 GB** (RTX 4080/4090/5080/5090, A5000/A6000, L40S). **Not** GTX, A100, H100 or V100 | Isaac Sim renders the cameras with ray tracing |
  | RAM | ≥32 GB (64 GB better) | Isaac Sim + CPU physics + training |
  | Disk | ≥500 GB free SSD for the OS + software (+1–2 TB if possible for data) | Isaac Sim ~40 GB, venvs ~30 GB, demos ~3 GB each |
  | CPU | ≥8 cores | The evaluator uses **CPU physics** |
  | Network | Campus LAN/Wi-Fi with internet | pip, Hugging Face and GitHub downloads |
- [ ] **What to bring:** a USB stick (≥8 GB), a monitor + keyboard for the install, and the machine's IP or hostname on the campus network.
- [ ] **If the machine already runs Ubuntu 22.04/24.04,** skip Part A and start at Part B: check the driver and disk space.

## Part A: Install Ubuntu 24.04 LTS (about 45 min)
Use **Ubuntu 24.04 LTS Desktop** (Isaac Sim 6 supports 22.04 and 24.04; 22.04 support is being phased out). The desktop edition gives you an X display, which the simulator's window mode can use.

1. **Make the USB installer** on your Windows PC:
   - Download the Ubuntu 24.04 LTS Desktop ISO from https://ubuntu.com/download/desktop.
   - Write it to the USB stick with **Rufus** (GPT, UEFI) or **balenaEtcher**.
2. **BIOS/UEFI settings** on the GPU machine (press Del/F2 at boot):
   - **Disable Secure Boot.** It's the easiest route; with it enabled, the NVIDIA driver needs a MOK key enrolment at the next boot.
   - Set the boot mode to **UEFI**, and put the USB first in the boot order.
3. **Boot from the USB** → "Try or Install Ubuntu" → **Install Ubuntu**:
   - Choose an **interactive install**. **Leave "Install third-party software for graphics" unticked**: we install the exact NVIDIA driver version ourselves.
   - Disk: if the whole disk is ours, use "Erase disk and install Ubuntu". If there are two disks, install the OS on the SSD and mount the big disk later as `/data`.
   - User: create your account (e.g. `ayush`), with a strong password.
4. **After the first boot:**
   ```bash
   sudo apt update && sudo apt -y full-upgrade
   sudo apt install -y openssh-server git git-lfs curl wget build-essential tmux htop \
        vulkan-tools mesa-utils ffmpeg xvfb unzip python3-venv
   sudo systemctl enable --now ssh
   ip -4 addr | grep inet          # note the campus IP (e.g. 140.123.x.x)
   sudo reboot
   ```
5. **Optional: a second data disk** (if the machine has one, e.g. `/dev/sdb`). **Check the device name carefully: formatting erases it.**
   ```bash
   lsblk -f                                   # find the empty disk
   sudo mkfs.ext4 -L data /dev/sdX            # ERASES that disk
   sudo mkdir -p /data && echo 'LABEL=data /data ext4 defaults 0 2' | sudo tee -a /etc/fstab
   sudo mount -a && sudo chown $USER: /data && df -h /data
   ```

## Part B: NVIDIA driver ≥ 580 (about 20 min, then a reboot)
Isaac Sim 6.0 needs **driver ≥ 580** (Linux 580.65.06 minimum); the repo's installer uses CUDA 13.0 wheels.
```bash
ubuntu-drivers list | grep -E '58[0-9]|59[0-9]'       # see what's offered
sudo apt install -y nvidia-driver-580                 # or nvidia-driver-580-open (fine on RTX 40/50 series)
# if 580 isn't offered:  sudo add-apt-repository -y ppa:graphics-drivers/ppa && sudo apt update, then retry
sudo reboot
```
Check after the reboot:
```bash
nvidia-smi                          # Driver Version 580.x or newer, CUDA Version 13.x
vulkaninfo --summary | grep -iE 'deviceName|driverVersion'   # must list the NVIDIA GPU
df -h / /data 2>/dev/null; free -g; nproc
```
If `nvidia-smi` fails after the reboot and Secure Boot is on, either complete the blue **MOK enrolment** screen at boot (it uses the password you set during install), or disable Secure Boot.

**Optional, needed for Phase 7 (packaging the submission):** Docker + NVIDIA Container Toolkit:
```bash
curl -fsSL https://get.docker.com | sudo sh && sudo usermod -aG docker $USER
# NVIDIA Container Toolkit: follow https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker
# log out/in, then:  docker run --rm --gpus all ubuntu nvidia-smi
```

## Part C: GitHub access + Claude Code (about 15 min)
1. **GitHub CLI and login** (the team repo is private):
   ```bash
   sudo apt install -y gh
   gh auth login        # GitHub.com → HTTPS → login with a web browser (or paste a token)
   gh repo view aykumar21/ecm27-dilx --json name -q .name   # should print ecm27-dilx
   ```
   For teammates, add them as collaborators on the repo first.
2. **Install Claude Code on the server** (check Anthropic's Claude Code setup page if this command has changed):
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   # alternative: install Node.js 18+ and run  npm install -g @anthropic-ai/claude-code
   claude --version
   ```
3. **Connect from your laptop.** Either:
   - **Claude desktop app → SSH**, the way you did with the previous server: add a new SSH connection `user@<new-IP>` and choose the folder (home); or
   - **Terminal:** `ssh user@<new-IP>`, then `tmux new -s ecm`, then `claude` (on first start, open the sign-in link it prints in your laptop browser).
4. **Avoid the problem we hit on the last server:**
   ```bash
   df -h / /tmp ~ && echo test > /tmp/x && echo TMP_OK     # Claude Code needs a writable, non-full /tmp
   ```

## Part D: Start the project with Claude Code
Open a Claude Code session in your **home folder** on the new server and paste the prompt in **`team/prompts/KICKOFF_PROMPT.md`** (everything below its line). It runs Phase 0 (machine check) and stops. Reply **"continue"** after reviewing each phase report.

| Phase | What | Rough time | Needs you for |
|---|---|---|---|
| 0 | Machine check (read-only) | 5 min | Reading the verdict |
| 1 | Workspace, Python 3.12 venv, repo clone, LFS assets | 15 min | `gh auth login` if missing |
| 2 | Install Isaac Sim 6.0.1 + Isaac Lab into the venv | 30–60 min | apt packages (sudo) if missing |
| 3 | Simulator smoke test | 20 min | **Accepting the NVIDIA Omniverse EULA** |
| 4 | Local scorer (N episodes → per-stage table) | 1–2 h | — |
| 5 | Demo data subset + loader + replay check | 1–2 h | Approving the download size |
| 6 | Official ACT baseline wrapped + scored locally | 2–4 h | Deciding on submission 1 |
| 7 | Docker submission dry run (no upload) | 1–2 h | Approving the HF upload and submission |
| 8+ | Hybrid policy: perception, stage machine, wiping | Remaining days | Review each step |

**Target:** Phases 0–3 on day 1, 4–6 on day 2, submission 1 by **21–22 Dec**.
