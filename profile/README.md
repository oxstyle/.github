<p align="center">
  <img src="https://oxstyle.vercel.app/og/index.png" alt="Oxstyle" width="600">
</p>

<p align="center">
  <strong>A fast CSS, SCSS, Sass and Less linter written in Rust.</strong><br>
  Drop-in replacement for Stylelint.
</p>

<p align="center">
  <a href="https://oxstyle.vercel.app/">Website</a> ·
  <a href="https://oxstyle.vercel.app/guide/quickstart">Quickstart</a> ·
  <a href="https://oxstyle.vercel.app/guide/cli">CLI</a> ·
  <a href="https://oxstyle.vercel.app/guide/config-reference">Configuration</a> ·
  <a href="https://oxstyle.vercel.app/rules/">Rules</a>
</p>

Oxstyle lints CSS, SCSS, Sass and Less with Stylelint's rules, configuration files, CLI flags and exit codes. It ships as a single Rust binary, an npm package with a Node API and a native language server.

- **320 built-in rules** covering standard Stylelint, `stylelint-scss`, `@stylistic/stylelint-plugin`, `stylelint-less` and `stylelint-order`.
- **Stylelint-compatible output** — rule options, warning text, positions, fixes, formatters and exit codes follow Stylelint 18.2.0.
- **Checked against upstream** — over 22,000 pinned Stylelint conformance cases pass in strict mode with zero failures and zero panics.

## Repositories

| Repository | What it contains |
| --- | --- |
| [`oxstyle/oxstyle`](https://github.com/oxstyle/oxstyle) | The linter library, CLI, npm package and native language server |
| [`editors/vscode`](https://github.com/oxstyle/oxstyle/tree/main/editors/vscode) | VS Code extension |
| [`editors/zed`](https://github.com/oxstyle/oxstyle/tree/main/editors/zed) | Zed extension |
| [`editors/nvim`](https://github.com/oxstyle/oxstyle/tree/main/editors/nvim) | Neovim plugin |

## Install

```sh
npm install --save-dev oxstyle
npx oxstyle styles.css
```

See the [quickstart](https://oxstyle.vercel.app/guide/quickstart) for configuration, fixes and editor setup.

## Contributing

Issues and pull requests are welcome in [`oxstyle/oxstyle`](https://github.com/oxstyle/oxstyle). Read [`CONTRIBUTING.md`](https://github.com/oxstyle/oxstyle/blob/main/CONTRIBUTING.md) before opening a pull request.

## License

MIT. See [`LICENSE.md`](https://github.com/oxstyle/oxstyle/blob/main/LICENSE.md).
