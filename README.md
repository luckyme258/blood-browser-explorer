# Blood Browser — baseline (pre-AVX2) experiment

An attempt to run [Blood Browser](https://github.com/context-dot-dev/blood-browser) on x86-64 hardware that the official binaries refuse to start on, by producing a generic (`x86-64` baseline) build from source.

**Why:** the official Windows x64 CLI requires `x86-64-v3` (AVX2). On an AMD A4-5300 (Trinity, FM2) every command — including `--help` and `version` — dies with `0xC000001D` / STATUS_ILLEGAL_INSTRUCTION. So the AVX2 requirement sits on the startup path, not inside some page feature.

**What this repo is:** measurement notes and a build recipe. It is not a fork of upstream, does not patch upstream, and does not redistribute upstream source — the sources are cloned at build time.

**Useful reference:** [`docs/03-硬件基线参考.md`](docs/03-硬件基线参考.md) is a desensitized hardware profile of a machine that cannot run `x86-64-v3` binaries, plus two commands you can run on your own box to find out whether you are in the same situation. Model numbers and specs are kept; hostnames, absolute paths and account details are removed.

## Status (2026-12-29)

- Official v0.1.12 Windows exe: `text` / `--help` / `version` all exit 101 with `0xC000001d`.
- The baseline toolchain path **does** work on this machine: Blood 0.0.23 + a clang shim that forwards to `zig cc` produced a 415 KB Windows exe (`spike/hello-app`), which runs on the same no-AVX2 box and prints its greeting in 93 ms.
- Full browser build (~1,700 `.blood` files, ~21 MB of source) has **not** been attempted on this machine: upstream reports a ~9.8 GB peak RSS for a cold build, and this box has 7.2 GB.

## Documents

| File | Content |
|---|---|
| `docs/01-事实与判据.md` | Hard numbers: official binary behaviour, upstream issue history, build-time and run-time memory |
| `docs/02-试验记录.md` | Timestamped experiment log (commands, results, where it stalled) |
| `docs/03-硬件基线参考.md` | Desensitized hardware profile + self-check commands (reference for others) |

## Constraints used in the experiments

- Build processes pinned to one core with `BelowNormal` priority, so the machine stays usable.
- Build caches kept off the system drive.
- Only documents and scripts live here; upstream sources stay outside the repo.

---

# 中文

把 Blood Browser 搬到没有 AVX2 的老机器上跑起来的试验仓（当前试验机：AMD A4-5300，Trinity，FM2）。

- **要解决什么**：官方 Windows x64 CLI 要求 `x86-64-v3`（AVX2），本机不满足，任何命令都直接 `0xC000001D`。所以这里只做一件事：用 baseline 指令集自己构建一份能在本机执行的产物。
- **已经成立的一步**：Blood 0.0.23 + clang→`zig cc` 垫片，在本机产出 415 KB 的 Windows exe，单核 53 s 编完、运行 93 ms 正常退出。说明"本机可产出不含 AVX2 的二进制"这条链路是通的。
- **还没做的一步**：全量浏览器（约 1700 个 `.blood`、21 MB 源码）从未在本机构建过；上游自测 cold build 峰值约 9.8 GB，本机只有 7.2 GB。
- **给别人参考的部分**：`docs/03-硬件基线参考.md` 保留了 CPU 型号与规格，去掉了主机名、绝对路径、账号类信息，并附了 Windows / Linux 上自查 AVX2 的两条命令。

## 目录

- `docs/01-事实与判据.md` — 机器、发行版、上游 issue、构建与运行门槛的全部硬数字。
- `docs/02-试验记录.md` — 按时间点记录的试验过程（命令、结果、卡点）。
- `docs/03-硬件基线参考.md` — 脱敏后的硬件样本与自查方法。
- `spike/hello-app/` — 最小探针工程（`main.blood` / `package.blood`）。

## 构建纪律

- 构建进程绑单核（affinity=1）+ `BelowNormal`，整机占用不超过 50%。
- 编译缓存不落系统盘用户目录。
- 本仓只放文档、脚本与探针工程，不放上游源码副本。

## 许可

本仓自有内容以 MIT 发布（见 `LICENSE`）。上游 Blood Browser 亦为 MIT，版权归其作者，见 `THIRD-PARTY.md`。
