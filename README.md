<p align="center"><img src="icon.png" width="96" alt="Tideglass Dark logo"></p>

<h1 align="center">Tideglass Dark</h1>

<p align="center"><strong>A dark theme for Visual Studio Code.</strong></p>
<p align="center">Blue-slate surfaces, expressive cool syntax colors, and warm accents for data.</p>

Inspired by [Tideglass Dark for JetBrains IDEs](https://github.com/0ne290/TideglassDark), this theme brings its visual language to VS Code, with a few cool accents drawn from a customized Go setup.

## Highlights

- **A coordinated dark interface** for the editor, sidebar, tabs, panels, terminal, and common controls.
- **Distinct syntax roles** for comments, keywords, types, functions, parameters, properties, strings, and numbers.
- **Cold code, warm data:** blues, cyan, mint, and jade for executable code; restrained gold and amber for literals.
- **TextMate and semantic highlighting**, for languages and extensions that provide the corresponding scopes or semantic tokens.
- **No runtime code, telemetry, analytics, accounts, or network requests.**

## Installation

Search for **Tideglass Dark** in the VS Code Extensions view, or download the VSIX from [GitHub Releases](https://github.com/0ne290/TideglassDark-VSCode/releases/latest) and run **Extensions: Install from VSIX...**. Then choose **Preferences: Color Theme → Tideglass Dark**.

## Language support

The theme uses general-purpose TextMate scopes and semantic token roles rather than depending on a particular programming language. Exact colors and distinctions depend on the language grammar, installed extensions, and the semantic token provider. For Go, `gopls` semantic tokens can provide additional distinctions:

```json
{
  "editor.semanticHighlighting.enabled": true,
  "gopls": { "semanticTokens": true }
}
```

Existing global or per-theme color customizations may override the theme. VS Code and JetBrains use different token models, so this is an adaptation rather than a pixel-identical port.

## Design philosophy

Hue communicates the role of code. Cool colors keep executable code coherent, while warm colors distinguish data. Brackets, punctuation, and the surrounding interface remain visible without overwhelming the editor.

## Support

Tideglass Dark is free and open source. If you would like to support development, optional **USDT donations on the TRON (TRC20) network** are described on the [support page](https://0ne290.github.io/TideglassDark/support/). Donations do not unlock features.

## Build from source

Run `vsce package` in the repository root with Node.js and `@vscode/vsce` installed. Install the resulting VSIX using the command above.

## Feedback and license

Please report visual issues with the language, extension, token, and a screenshot on [GitHub Issues](https://github.com/0ne290/TideglassDark-VSCode/issues). Tideglass Dark is released under the [MIT License](LICENSE).
