# 🟣 DOMAININFO // PURPLE VENOM

![Official DOMAININFO Purple Venom banner](https://raw.githubusercontent.com/Hellfire13666/DOMAININFO-PURPLE-VENOM/760f991b27dd688fd5d2350073aede310d304f93/ChatGPT%20Image%20Dec%201%2C%202026%2C%2002_25_59%20AM.png)

**GLITCHBYTE PHANTOM LABS · PRIVACY PRISM · GUEST HEXCODEX · v1.2 guest edition**

[Phantom Labs HQ](https://github.com/Hellfire13666/glitchbyte-phantom-labs) · [Permanent archive](https://github.com/Hellfire13666/glitchbyte-phantom-labs-releases/tree/main/ETERNAL-ARCHIVE-2026-11-30/snapshots/DOMAININFO)

```text
╔══════════════════════════════════════════════╗
          D O M A I N I N F O
          ◆ P U R P L E  V E N O M ◆
           MOD 02 // DOMAIN PRISM
╚══════════════════════════════════════════════╝
```

💜 Public registration · Local HTML reader · Violet reports

## 💜 v1.2 // Violet Viewer cockpit

The approved Module 02 visual baseline uses the original 110-column purple-and-lime frame. Direct searches display the result frame without a duplicate banner; `domaininfo --banner` retains the standalone guest banner. The private original cockpit and Module 01 are not redistributed. The owner approved the local visual upgrade; this published synchronization has not yet been independently runtime-tested.

### Guest terminal menu

```text
02 // DOMAIN PRISM
03 // VIOLET VIEWER
00 // EXIT
```

Run `domaininfo` and select 03 to generate an HTML report. Enter a domain and optionally a local HTML file. The report is saved in the current directory with a unique timestamp; choose yes only if you want Firefox to open it. Direct CLI example:

```bash
domaininfo example.com --module 03
```

Guest Module 01 is not included. Existing private launchers are preserved. Public v1.2 runtime verification is pending.

## 📦 EASY FOUR

Linux / Ubuntu WSL. Requires Git and Python 3. No ZIP or external Python packages. Fresh guest checkout only.

**1. Download source**

```bash
git clone --branch main --depth 1 https://github.com/Hellfire13666/DOMAININFO-PURPLE-VENOM.git "$HOME/glitchbyte-guest-domaininfo"
```

**2. Enter the folder**

```bash
cd "$HOME/glitchbyte-guest-domaininfo"
```

**3. Install guest launcher**

```bash
sh install.sh
```

**4. Start the tool**

```bash
export PATH="$HOME/.local/bin:$PATH"; domaininfo
```

## 📋 ONE PASTE

```bash
git clone --branch main --depth 1 https://github.com/Hellfire13666/DOMAININFO-PURPLE-VENOM.git "$HOME/glitchbyte-guest-domaininfo" && cd "$HOME/glitchbyte-guest-domaininfo" && sh install.sh && PATH="$HOME/.local/bin:$PATH" domaininfo
```

## ⚡ START

```bash
domaininfo
```

If needed, run `export PATH="$HOME/.local/bin:$PATH"` in a new terminal. Keep the source checkout. Existing launchers are not overwritten; use recipes 17–18 for direct execution.

## 💜 SIMPLE HOW TO

Enter a domain without https:// to read public RDAP registration dates and status. Use --html-file for a local HTML document and --report for an optional purple report. Local source is displayed as text, not executed; the domain lookup does not verify the source document's origin. Reports never overwrite an existing file. Registration requires internet; HTML input is limited to 2 MiB.

## 🔮 PURPLE VENOM // VIEWER

Choose a local HTML file you already have permission to read. The terminal displays numbered source, title and description. To open the violet browser report, first generate it, then open it yourself.

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample.html" --report purple-venom-viewer.html
```

```bash
firefox purple-venom-viewer.html
```

[💜 Preview the sample viewer directly on GitHub](viewer-demo.html) (illustrative HTML source; download and open locally for the rendered design).

### Example terminal output

```text
MOD 02 // DOMAIN PRISM
[PUBLIC REGISTRATION]
  Domain: example.com
  registration: 1995-08-14T04:00:00Z
[LOCAL HTML VIEWER]
  Title: Purple Venom
  Description: Local guest demonstration
[SOURCE / READ ONLY]
00001 | <!doctype html>
00002 | <html lang="en">...
  [INFO] Local source only; scripts and external resources are not executed.
```

Illustrative shortened output. Live registration records may change. The viewer does not download a website or execute its scripts.

### Simple · Medium · Extra

**Simple:** recipe 04 (registration). **Medium:** recipe 07 (local source). **Extra:** recipes 11 and 20 (save and open a report). Use a new report filename each time; existing reports are preserved.

## ☣️ TWENTY GUEST RECIPES

### 🟣 01 // START

```bash
domaininfo
```

Select 02, enter example.com, and press Enter at the optional HTML prompt.

### 🟣 02 // COMMAND CODEX

```bash
domaininfo --help
```

Show supported options.

### 🟣 03 // PURPLE VENOM

```bash
domaininfo --banner
```

Display the terminal banner.

### 🟣 04 // DOMAIN PRISM

```bash
domaininfo example.com --module 02
```

Show public registration dates and status.

### 🟣 05 // EXAMPLE ORGANIZATION

```bash
domaininfo example.org
```

Read registration for a reserved example domain.

### 💜 06 // EXAMPLE NETWORK

```bash
domaininfo example.net
```

Read registration for another reserved example domain.

### 💜 07 // HTML VIEWER

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample.html"
```

Read local metadata and numbered source without executing scripts.

### 💜 08 // ACCESSIBILITY SAMPLE

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample-accessibility.html"
```

Read local metadata and numbered source without executing scripts.

### 💜 09 // ARTICLE SAMPLE

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample-article.html"
```

Read local metadata and numbered source without executing scripts.

### 💜 10 // REGISTRATION REPORT

```bash
domaininfo example.com --report prism-registration.html
```

Create a new local report.

### 🔮 11 // SOURCE REPORT

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample.html" --report prism-1.html
```

Create a purple HTML report containing escaped local source.

### 🔮 12 // ACCESSIBILITY REPORT

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample-accessibility.html" --report prism-2.html
```

Create a purple HTML report containing escaped local source.

### 🔮 13 // ARTICLE REPORT

```bash
domaininfo example.com --html-file "$HOME/glitchbyte-guest-domaininfo/sample-article.html" --report prism-3.html
```

Create a purple HTML report containing escaped local source.

### 🔮 14 // PLAIN OUTPUT

```bash
NO_COLOR=1 domaininfo example.com
```

Suppress body ANSI colors; banner follows terminal detection.

### 🔮 15 // UPPERCASE INPUT

```bash
domaininfo EXAMPLE.COM
```

Normalize uppercase input.

### 🧬 16 // TRAILING DOT

```bash
domaininfo example.com.
```

Normalize a trailing dot.

### 🧬 17 // DIRECT HELP

```bash
python3 "$HOME/glitchbyte-guest-domaininfo/domaininfo.py" --help
```

Read help without a launcher.

### 🧬 18 // DIRECT BANNER

```bash
python3 "$HOME/glitchbyte-guest-domaininfo/domaininfo.py" --banner
```

Display guest banner directly.

### 🧬 19 // LAUNCHER CHECK

```bash
command -v domaininfo
```

Check the launcher path.

### 🧬 20 // READ REPORT

```bash
firefox prism-1.html
```

After recipe 11, manually open your report if Firefox is installed.

## 🔐 PRIVACY AND VERIFICATION

Guest edition contains Module 02 only. Module 01 is retained in the original private build. User confirmed original Module 02 registration and local source viewer on Linux. This separate GitHub guest packaging still needs runtime verification. No automatic browser launch, no automatic report saving, no private source files or credentials included. Review local HTML before sharing reports.

[Guest HEXCODEX](https://github.com/Hellfire13666/glitchbyte-phantom-labs/blob/main/docs/ETERNAL_GUEST_HEXCODEX.md) · [Tool Vault](https://github.com/Hellfire13666/glitchbyte-phantom-labs/blob/main/docs/TOOL_VAULT.md)

