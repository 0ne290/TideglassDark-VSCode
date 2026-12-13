# Tideglass Dark for VS Code

A dark color theme inspired by [Tideglass Dark for JetBrains IDEs](https://github.com/0ne290/TideglassDark). It combines its blue-slate interface and warm literal colors with cool Go accents from the original local VS Code customization.

## Install

Download the VSIX from [GitHub Releases](https://github.com/0ne290/TideglassDark-VSCode/releases/latest) and install it using **Extensions: Install from VSIX...**, then select **Tideglass Dark** via **Preferences: Color Theme**. To build it yourself, run `vsce package` in this directory (requires Node.js and `@vscode/vsce`).

The theme uses both TextMate scopes and semantic tokens. Semantic highlighting depends on the language extension and its configuration; for Go, enable `gopls` semantic tokens if desired. VS Code and JetBrains use different token models, so the result is an adaptation rather than a pixel-identical port. Per-theme or global color overrides in VS Code settings may change the result.

The extension contains only a color theme: no runtime code, telemetry, network calls, fonts, or language extensions. Language coverage depends on the grammars and semantic providers installed in VS Code.

## License

MIT; see [LICENSE](LICENSE). Based on the MIT-licensed Tideglass Dark theme by Tideglass contributors.
