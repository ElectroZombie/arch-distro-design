# Getting Started — 15 Minutes to Your First Validated ISO

This tutorial walks you through the complete workflow: **Brief → minimal ISO → QEMU validation**. You'll build a bootable Arch Linux ISO with a frozen repository and validate it in QEMU.

**Time:** 15 minutes  
**Prerequisites:** Linux host, Docker or Podman, 20 GB free disk space  
**Output:** A validated bootable ISO in `dist/`

---

## Step 1: Install the Pack (2 minutes)

### Via Agensi (recommended for AI agents)

Install the full nine-skill pack from [Agensi.io](https://www.agensi.io/skills/arch-distro-design-iso-appliance-harness). The pack drops into your agent's skill directory and is immediately available.

### Via GitHub (free edition)

```bash
git clone https://github.com/ElectroZombie/arch-distro-design.git
cd arch-distro-design
./harness/init.sh
```

The `init.sh` script verifies the pack structure and runs 343 structural checks. You should see:

```
OK — all 343 checks passed.
```

---

## Step 2: Run the Design Brief (3 minutes)

The **arch-distro-design** router skill enforces a mandatory 7-category Brief before any construction. This is what separates a governed build from a fragile one.

Open your agent and request:

> "I want to build a minimal Arch Linux ISO for testing"

The router skill will ask you 7 questions:

1. **Objective** — What is this ISO for? (testing, deployment, kiosk, etc.)
2. **Target audience** — Who will use it? (developers, end users, automated systems)
3. **Network policy** — Offline by default, or online with updates?
4. **Boot modes** — UEFI only, BIOS only, or both?
5. **Desktop layer** — Console-only, minimal X11, or full desktop?
6. **Persistence** — Live ISO, or persistent `.img` appliance?
7. **Validation gates** — Which QEMU checks must pass before hardware?

**Example answers for this tutorial:**

| Category | Answer |
| :--- | :--- |
| Objective | Testing and validation |
| Target audience | Developers |
| Network policy | Offline by default |
| Boot modes | UEFI only |
| Desktop layer | Console-only (L0) |
| Persistence | Live ISO (no .img) |
| Validation gates | All 15 QEMU checks |

The router will write a `brief.md` file with your decisions and delegate to the appropriate skills.

---

## Step 3: Build the Frozen Repository (2 minutes)

The **arch-frozen-repo** skill creates a signed, offline pacman repository embedded in the ISO. This is what makes the ISO reproducible and secure.

```bash
cd skills/arch-frozen-repo
./scripts/build-repo.sh --packages packages.x86_64 --output ../dist/repo.db.tar.gz
```

This script:
- Downloads the specified packages from the official Arch repos
- Signs them with your GPG key
- Creates a local repository database
- Outputs `repo.db.tar.gz` to `dist/`

**Note:** You need a GPG key for signing. Generate one with:

```bash
gpg --gen-key
```

---

## Step 4: Build the ISO (5 minutes)

The **arch-iso-builder** skill creates the bootable ISO using the frozen repo and your Brief decisions.

```bash
cd skills/arch-iso-builder
./scripts/build-iso.sh \
  --profile profiles/minimal \
  --repo ../dist/repo.db.tar.gz \
  --output ../dist/arch-test.iso
```

This script:
- Reads the profile definition (`profiledef.sh`, `packages.x86_64`, `pacman.conf`)
- Embeds the frozen repository
- Runs `mkarchiso` to create the ISO
- Outputs `arch-test.iso` to `dist/`

**Watch for these common failures:**

- `community` repo 404 — the pitfalls catalog has the fix (use `extra` instead)
- `DisableDownloadTimeout` parser error — documented in pitfalls entry 2024-03-15
- `realpath: ''` abort — caused by missing `work_dir`, fixed in pitfalls entry 2024-02-28

The **arch-archlinux-pitfalls** skill will catch these automatically if you consult it first.

---

## Step 5: Validate in QEMU (3 minutes)

The **arch-qemu-validation** skill runs 15 checks to verify the ISO boots correctly and meets your Brief requirements.

```bash
cd skills/arch-qemu-validation
./scripts/validate-iso.sh ../dist/arch-test.iso --checks all
```

This script:
- Boots the ISO in QEMU with UEFI firmware
- Runs 15 automated checks:
  - Does it boot?
  - Can it access the network? (should be offline by default)
  - Does the frozen repo work?
  - Are the packages installed correctly?
  - Does shutdown work?
  - (and 10 more)

**Expected output:**

```
✅ Check 1: ISO boots in UEFI mode
✅ Check 2: Network is inactive by default
✅ Check 3: Frozen repo is accessible
✅ Check 4: All packages installed
✅ Check 5: Shutdown works cleanly
...
✅ All 15 checks passed.
```

If any check fails, the script exits with a non-zero status and tells you which check failed. Consult the **arch-archlinux-pitfalls** catalog for known fixes.

---

## What You Built

You now have:

- `dist/arch-test.iso` — A bootable Arch Linux ISO with a frozen repository
- `dist/repo.db.tar.gz` — A signed, offline pacman repository
- `brief.md` — Your design decisions, documented

This ISO is **reproducible** (same inputs → same output), **secure** (signed packages, no default passwords), and **validated** (15 QEMU checks passed).

---

## Next Steps

- **Build a .img appliance:** Use the **arch-appliance-img** skill to create a persistent disk image.
- **Add a desktop layer:** Use the **arch-desktop-layers** skill to add X11, Wayland, or a full desktop.
- **Deploy to hardware:** Use the **arch-hardware-handler** skill to safely write the ISO to a USB stick.
- **Automate updates:** Use the **arch-frozen-repo** skill to rebuild the repo with new packages.

---

## Troubleshooting

If you get stuck:

1. **Check the pitfalls catalog:** `skills/arch-archlinux-pitfalls/SKILL.md` has 18 dated entries covering real failures.
2. **Run the validator:** `./harness/init.sh` checks the pack structure and will catch configuration errors.
3. **Read the skill docs:** Each skill has a `references/troubleshooting.md` with common failures and fixes.

---

## Time Breakdown

| Step | Time |
| :--- | :--- |
| Install the pack | 2 min |
| Run the Brief | 3 min |
| Build frozen repo | 2 min |
| Build ISO | 5 min |
| Validate in QEMU | 3 min |
| **Total** | **15 min** |

---

**You're ready to build.** Start with the **arch-distro-design** router skill and let it guide you through the Brief. The rest is delegation.