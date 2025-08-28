# Gemini Virtual Terminal — Standalone & Security Simulation

> A browser-based **virtual terminal** that simulates a Gemini CLI experience (no real API calls).
> Includes **Red Team vs Blue Team** defensive-learning scenarios.

## 🎯 What’s inside
- **Standalone terminal** (no build): open `index.html` and type commands.
- **Simulated filesystem**: `ls`, `cd`, `cat`, `touch`, `mkdir`, `echo "..." > file`.
- **Simulated Gemini CLI**:
  - `gemini --help | --version`
  - `gemini init <project>`
  - `gemini config [get|set|list]`
  - `gemini run <file> [--stream] [-m <model>] [-o out.json]`

## 🗂️ Project layout
```
gemini_virtual_terminal_standalone/
├─ index.html
├─ style.css
├─ script.js
├─ README.md
```

**Security Simulation pack** (optional):
```
gemini_cli_security_simulation/
├─ README.md
├─ blue_team/
│  └─ checklist.md
└─ scenarios/
   ├─ web_exploit.json
   ├─ cloud_misconfig.json
   ├─ phishing.json
   └─ ransomware.json
```

## 🚀 Quick start
**Option A (no build):**
1. Download or clone the repo.
2. Open `gemini_virtual_terminal_standalone/index.html` in your browser (desktop or mobile).
3. Try commands:
   ```
   gemini --help
   ls
   cat prompt.json
   gemini run prompt.json
   gemini config set model gemini-2.0-pro
   gemini run ask.json --stream
   ```

**Option B (serve locally):**
```bash
# any static server will do
python -m http.server 8080
# then open http://localhost:8080/gemini_virtual_terminal_standalone/
```

## ♻️ Why simulate?
- Safe, offline **demos** of terminal flows.
- Teach CLI/UX **without credentials** or external APIs.
- Create reproducible **security-learning scenarios** (defensive focus).

## ⚠️ Disclaimer
This project is for **educational and defensive purposes only**. 
No real exploitation or external API calls are performed.

## 📝 License
MIT — see [LICENSE](./LICENSE).
