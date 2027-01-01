# Poplolli Agent (VS Code / Antigravity Extension)

Embeds the Poplolli Agent Studio (multi-provider AI, MCP tools, checkpoints, PTY terminal, and browser preview) directly inside VS Code / Antigravity / Cursor.

## Requirements
- macOS, Linux, or Windows (**preview**: tested automatically, not yet in daily use). On Windows, also install Git, and tick "Add to PATH" when installing Python.
- Python 3.10 or newer on your PATH (for example from python.org or `brew install python`).
- On first launch the extension creates `~/.poplolli-agent/venv` and installs its Python backend there. This takes about a minute and needs an internet connection; progress is shown in the **Poplolli Agent** output panel.
- An API key for the AI provider you choose (Gemini, OpenAI-compatible, or a local server such as oMLX, LM Studio or Ollama), entered in the studio's settings.

## Usage
- Click the **Poplolli Agent** icon in the Activity Bar, or
- Run **`Poplolli Agent: Open Studio`** from the Command Palette (`Cmd+Shift+P`).

## Settings
- `poplolliAgent.pythonPath`: Path to a Python that already has the backend installed. Leave empty to use the managed `~/.poplolli-agent/venv`.
- `poplolliAgent.port`: Preferred localhost port (`0` = auto).

## Releases & Download
- Install from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=BlacMeW.poplolli-agent).
- Extension release notes: [CHANGELOG.md](CHANGELOG.md)

> [!NOTE]
> This repository is a **public documentation mirror** (README, CHANGELOG, license, images) for [Poplolli Agent](https://marketplace.visualstudio.com/items?itemName=BlacMeW.poplolli-agent). The source code is kept private. Please open feedback on the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=BlacMeW.poplolli-agent).

## Command line (`poplolli`)
The same agent in your terminal, for macOS and Linux with Python 3.10 or newer:

```bash
uv tool install https://github.com/BlacMeW/poplolli-agent-public/releases/download/cli-v0.3.104/agentic_coder-0.3.104-py3-none-any.whl
# or
pipx install https://github.com/BlacMeW/poplolli-agent-public/releases/download/cli-v0.3.104/agentic_coder-0.3.104-py3-none-any.whl
```

Then run `poplolli` inside a project folder. Newer versions are the `cli-v*` entries on the [Releases](https://github.com/BlacMeW/poplolli-agent-public/releases) page; to update, install the new URL with `--force`.

## Follow us

[Poplolli Agent on Facebook](https://www.facebook.com/profile.php?id=61598136005818)

## About — In Memory of Mg Wunna Ko

<p align="center">
  <img src="https://myanmar-calendar-app.web.app/assets/assets/images/wunna_ko_memorial.jpg" alt="Mg Wunna Ko" width="320" />
</p>

<p align="center"><b>Mg Wunna Ko</b> · မောင်ဝဏ္ဏကို<br/>5 June 2010 – 12 November 2024</p>

Poplolli Agent is a quiet tribute to my son, Mg Wunna Ko. He was a boy whose presence brought warmth, kindness and quiet strength to everyone around him.

He was the beloved son of Ko Wunna Ko and Myint Myint Thu. His gentle smile, his thoughtful heart and the love he shared live on in the memories of his family and friends.

His time with us was brief, but the impact he made is lasting. This software was made not to forget, but to remember: a place of memory, of reflection, and of love.

<p align="center">
  <img src="https://myanmar-calendar-app.web.app/assets/assets/images/photo_2025-04-21_09-30-38%2520(5).jpg" alt="Morning" width="200" />
  <img src="https://myanmar-calendar-app.web.app/assets/assets/images/photo_2025-04-21_19-35-33.jpg" alt="Evening" width="200" />
  <img src="https://myanmar-calendar-app.web.app/assets/assets/images/suprtboy.jpg" alt="Super boy" width="200" />
  <img src="https://myanmar-calendar-app.web.app/assets/assets/images/lollipop.png" alt="Lollipop" width="120" />
</p>

<p align="center"><i>For Wunna Ko — always remembered, always loved.</i></p>
