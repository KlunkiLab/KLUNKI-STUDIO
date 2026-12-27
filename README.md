<p align="center"><img src="images/klunki.svg" alt="KLUNKI" width="92" height="92"></p>

# KLUNKI Studio

<!-- images/klunki-studio.png -->
<p align="center"><em>A screenshot of KLUNKI Studio will appear here.</em></p>

[English](README.md) · [Deutsch](README.de.md) · [Русский](README.ru.md)

**v0.9-beta** · Windows x64 · Private preview

**[Windows Setup.exe](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/KLUNKI_STUDIO_V0.9_BETA_Setup.exe)** · **[Portable ZIP](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/KLUNKI_STUDIO_V0.9_BETA.zip)** · **[SHA-256](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/SHA256SUMS.txt)**

KLUNKI Studio opens a local browser workspace for Codex and Gemini. Ask one provider a question or assign three roles to review an idea before you change a project.

> KLUNKI Studio is an independent project with no official affiliation with OpenAI or Google.

## What you can do

- **Chat** with Codex or Gemini. Stream replies, attach supported images and stop a running task. Each provider has its own history.
- **Review a proposal** in Hybrid Agent Team. Choose a provider for the engineer, reviewer and tester. Review what can be shared, then compare the recommendations in one report.
- **Track usage** with reply times, model details when available and separate provider limits. Switch between three chat widths, two themes and English, German or Russian.

## Requirements

Use Windows x64, a current browser, [Python 3.12+](https://www.python.org/downloads/windows/) (3.x) and at least one signed-in provider. The graphical installer also needs `pythonw.exe`. Install the dependencies separately from trusted sources. Discovery runs version checks on candidate executables.

- **Codex** requires [Codex CLI](https://github.com/openai/codex/releases/latest) with local App Server and socket proxy support. Studio starts the server when needed. It can remain running after Studio closes.
- **Gemini** requires Google [Antigravity CLI](https://antigravity.google/docs/getting-started/?app=antigravity&tab=cli) with ACP over stdio, sandbox and usage support. Configure both CLIs to mix providers.

## Choose a package

Reviewers with access to the [release draft](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases) can download either package and `SHA256SUMS.txt`. Run the matching command in the download folder. Compare the full hash before opening the file. Stop if it differs.

```powershell
Get-FileHash .\KLUNKI_STUDIO_V0.9_BETA_Setup.exe -Algorithm SHA256
Get-FileHash .\KLUNKI_STUDIO_V0.9_BETA.zip -Algorithm SHA256
```

### Windows installer

1. Run `KLUNKI_STUDIO_V0.9_BETA_Setup.exe` as a regular user. Choose your language and separate folders for Studio and your projects.
2. Check the detected versions and paths. Select your CLI tools or browse for the executables. Finish setup and sign in through the official CLI and browser.
3. Open KLUNKI Studio from the desktop or Start menu.

### Portable ZIP

1. Extract `KLUNKI_STUDIO_V0.9_BETA.zip` to a writable local folder. Open `EXPORT-V0.9`.
2. Run `SETUP.bat`, choose the tools and project folder, then run `CHECK_SYSTEM.bat`.
3. Open `START.bat` or `START_SILENT.bat`. Repeat setup if you move the folder.

## Beta limitations and privacy

- The installer is unsigned. The portable package still requires Python and your chosen CLI. Available models, image support and quotas depend on your account and CLI version.
- Gemini and Hybrid run read-only. Keep `Antigravity_Test` empty and free of links. Review Codex write requests before approving them.
- Model requests go to the selected providers. In Hybrid, approve only the task and summaries you want to share. Use a sample project for the first run.
- Studio can show your existing Codex history. Keep the local URL, `.runtime`, project files and sign-in data private. Share only the original packages.
