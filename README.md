# Supertool — AI-Powered Reverse Engineering Assistant

**Maintained by SwagWorld** — [discord.gg/ojailbreaks](https://discord.gg/ojailbreaks)

> Drop this `CLAUDE.md` into any project folder. Your AI agent becomes a full-spectrum reverse engineering workstation — binary analysis, debugging, disassembly, decompilation, unpacking, patching, bypassing, mobile RE, game hacking, and protection analysis. No setup. No plugins. Just the file.

---

## What Is This?

A single `CLAUDE.md` file that transforms any Claude Code session (or compatible AI agent) into a reverse engineering assistant with:

- **90+ tools** cataloged with exact binary names and flags
- **20+ packer-specific unpacking strategies** — UPX to VMProtect to Themida
- **PE/ELF/APK analysis checklists** — headers, sections, imports, entropy, signatures
- **Memory analysis patterns** — process hollowing, DLL injection, manual mapping, syscall stubs
- **Anti-debug bypass techniques** — ScyllaHide, TitanHide, PEB patching, timing bypasses
- **Mobile RE workflows** — Android (apktool, JADX, Frida) and iOS (Hopper, class-dump, Clutch)
- **Game RE & modding** — Unity, Unreal, FiveM/GTA, Cheat Engine, ReClass.NET
- **Common assembly patterns** — license checks, anti-debug, string decryption, vtable calls
- **Keygen & patcher building** — dUP, AT4RE Patcher, uPPP
- **Network protocol analysis** — Wireshark, Fiddler, mitmproxy

The agent doesn't guess. It gives you **exact tool commands**, **hex offsets**, and **actionable next steps**.

---

## Quick Start

1. Clone or download this repo
2. Copy `CLAUDE.md` to your project root (or any working directory)
3. Open Claude Code in that folder
4. Drop a binary, paste output, or ask a question

```
> What packer is this using?
> Unpack this VMProtect binary
> Find the license check in this PE
> Analyze this APK for protections
> Scan this process for hooks
```

The agent reads `CLAUDE.md` on startup and operates with the full toolkit knowledge.

---

## What's Inside

### Tool Categories

| Category | Tools Covered |
|----------|--------------|
| Binary Analysis | capa, Detect It Easy, FLOSS, PE-sieve, pestudio, CFF Explorer, PE Bear, Resource Hacker |
| Disassemblers | IDA Pro, Ghidra, Radare2/iaito, Binary Ninja, Cutter, x64dbg |
| Decompilers | Hex-Rays, Ghidra, dnSpy/dnSpyEx, dotPeek, ILSpy, JD-GUI, JADX, Snowman, RetDec |
| Hex Editors | HxD, 010 Editor, ImHex, Hex Workshop, XVI32 |
| Debuggers | x64dbg, WinDbg, OllyDbg, Cheat Engine |
| Unpacking | Hollows Hunter, NoVmp, Scylla, UPX, de4dot, UniExtract2 |
| Protection | Themida, VMProtect, UPX, Enigma, ASPack, PECompact, Obsidium, .NET Reactor, ConfuserEx |
| Anti-Debug | ScyllaHide, TitanHide, SharpOD, PEB patching, timing bypass, hardware bp detection |
| Patching | dUP, AT4RE Patcher, uPPP |
| Diffing | BinDiff, Diaphora, DarunGrim, Beyond Compare, VBinDiff |
| Crypto | CyberChef, HashCalc, hashcat, John the Ripper, OpenSSL, XOR tools |
| Mobile | apktool, JADX, Frida, objection, Magisk, Hopper, class-dump, Clutch |
| Game RE | Cheat Engine, ReClass.NET, Il2CppDumper, UE4SS, FiveM dumper |
| Network | Wireshark, Fiddler, mitmproxy |
| Automation | Frida, x64dbgpy, IDAPython, Ghidra scripting, r2pipe, AutoIt/AHK |
| Assembly | NASM, MASM, FASM, Keystone, Capstone |

### Packer Strategies

The file includes specific unpacking approaches for **20+ packers**: UPX, VMProtect, Themida/WinLicense, ASPack, ASProtect, Armadillo, ACProtect, FSG, PESpin, tElock, Morphine, WinUpack, Yoda, Xenocode, ZProtect, CliSecure, ILProtector, Shrinker, and generic .NET.

### Workflow Automation

The agent follows decision trees based on what you're doing:

- **Binary dropped** → identify format → first-pass triage → route to correct pipeline
- **Running process** → System Informer → PE-sieve → x64dbg/CE
- **capa output pasted** → parse ATT&CK → highlight dangerous capabilities → next steps
- **Unpacking request** → identify packer → use packer-specific strategy → fix IAT → verify
- **Game modding** → identify engine → route to correct tools and techniques
- **Protection bypass** → identify protection → ScyllaHide/TitanHide → patch

---

## Works With

- **Claude Code** (CLI or desktop app) — primary target
- **Any AI agent** that reads project-level instruction files
- **Claude API** with system prompt injection
- Compatible with any workflow that supports `CLAUDE.md` or similar config files

---

## License

MIT — free to use, free to modify, free to share.

---

## Community

Questions, bugs, new tools to add, or just want to talk RE?

**Discord**: [discord.gg/ojailbreaks](https://discord.gg/ojailbreaks)

---

**Maintained by SwagWorld** — [discord.gg/ojailbreaks](https://discord.gg/ojailbreaks)
