# TimeGuard 时间守卫

**Language**: **English** (this page) | [简体中文图文使用手册](README-ZH.md)

> **TimeGuard (时间守卫)** — an open-source **Windows screen-time & parental-control** tool
> for families and classrooms. See the [illustrated Chinese manual](README-ZH.md) for step-by-step usage.
>
> - **Daily time quota** & **forbidden hours** — auto full-screen **lock** when time is up; the parent password unlocks and grants extra time
> - **Per-class app time limits** — e.g. PowerPoint / WPS Presentation usable for only N minutes per class period, auto-restored next period
> - **Tamper-resistant** — HMAC-signed config, monotonic-clock billing (detects clock rollback), multi-process self-protection
> - **Green & lightweight** — installs without admin rights or UAC prompts, auto-starts with Windows, leaves nothing behind on uninstall; optional kernel-driver disk protection & reboot-restore (Deep Freeze style)
> - Pure Python (tkinter + ctypes) + one C component + optional Windows kernel driver. MIT licensed.

---

## ✨ Features

| Feature | What it does |
|---|---|
| **Per-class app time limits** | During each class period, controlled apps (e.g. PowerPoint / WPS Presentation) can only run for a set number of minutes (e.g. 15). When used up they are closed automatically, re-opening is blocked for the rest of the period, and the quota **resets automatically at the next period** — no action needed |
| **Daily time quota** | *(optional)* Limit total computer time per day — separate limits for school days and weekends. When the quota runs out, the screen locks (or another action of your choice) |
| **Forbidden hours** | *(optional)* Block usage during set time ranges (e.g. 22:30 – 07:30), overnight ranges supported |
| **System tool restrictions** | *(optional)* Disable Task Manager, Registry Editor, Command Prompt / PowerShell to prevent bypassing |
| **Password management** | All settings are protected by an **admin password**; the lock screen is unlocked with the same password (optionally granting extra time) |

## 📸 Screenshots

> The UI is currently Chinese-only; English screenshots in the captions below.

| Setup wizard | Settings — overview | Class-limit settings |
|:---:|:---:|:---:|
| ![First-run wizard](images/ui-wizard-1.png) | ![Overview tab](images/ui-overview.png) | ![Class-limit tab](images/ui-classlimit.png) |

| Daily quota & forbidden hours |
|:---:|
| ![Daily time tab](images/ui-daily.png) |

## 📥 Download & Install

- **Current version**: v1.0.3 ｜ **OS**: Windows 10 / Windows 11
- Installer: `TimeGuard-Setup-v1.0.3.exe` — see [installer/下载地址.txt](installer/下载地址.txt) for the download link (Baidu Netdisk, access code `gf8s`)
- **No admin rights required**, no UAC prompt; TimeGuard auto-starts with Windows after install

### Quick start (3 steps)

1. Run the installer — TimeGuard starts automatically and opens the settings window;
2. Choose the scenario (**classroom PC** → per-class app limits, or **home / child PC** → daily quota + forbidden hours) and confirm the preset;
3. Set an **admin password** (min. 4 chars — this is the master key to all restrictions, keep it safe!).

Done — no reboot needed. Full step-by-step guide: [README-ZH.md](README-ZH.md) (Chinese).

## 🛡️ Anti-tamper design

- All settings are signed (HMAC) — edits to config files outside the app are rejected;
- Billing uses a monotonic clock — rolling the system clock back is detected and penalized with deducted quota minutes;
- Randomly-named watcher processes guard the controller and revive each other if killed;
- During lock, Task Manager / command line "escape hatches" are blocked automatically.

> ⚠️ Honest scope note: this targets *casual* bypass (killing processes, editing configs, rolling back the clock) — it is **not** bank-grade security. Known limits: renamed/copied executables are not recognized; apps running *as administrator* cannot be closed by a non-elevated TimeGuard.

> ⚠️ When app time runs out, controlled apps are **closed immediately** — unsaved work is lost. Set the "advance reminder" (2–3 min) and save (`Ctrl+S`) when the yellow reminder pops up.

## 💰 Trial & licensing

- The prebuilt installer includes a **7-day full-feature trial**.
- After the trial ends, enforcement pauses (reminders remain) until a **one-time Pro activation code** is entered — no subscription, bound to the machine.
- The source code is released under the **MIT License**, provided "as is", without warranty of any kind.

## ❓ FAQ (short)

- **Antivirus flags TimeGuard as a threat** — it is a false positive caused by the self-protection design; add the install folder to your antivirus trust zone and reinstall. SmartScreen: "More info" → "Run anyway".
- **Time ran out and my unsaved slides were closed** — unrecoverable by design; set the advance reminder to 2–3 minutes.
- **I raised the per-class limit but the app stays blocked** — intentional: a block lasts until the current period ends, so students can't bypass it the same way.
- **Forgot the admin password** — it cannot be viewed or recovered, only reset with a dedicated tool (contact your distributor).
- **Changed the system clock** — rollback is detected; penalty minutes are deducted from today's quota (normal time sync is unaffected).

Full FAQ: [README-ZH.md](README-ZH.md#十二常见问题解答).

## 🤝 Intended use & disclaimer

TimeGuard is meant for **lawful supervision by parents and teachers of computers they administer** (family / classroom devices). Do not install it on devices you are not authorized to manage.

## 🔑 Keywords

`parental control` · `screen time` · `screen-time limiter` · `app time limit` · `kids computer time` · `classroom management` · `Windows` · `电脑限时` · `孩子上网时间` · `屏幕时间` · `机房管理软件`
