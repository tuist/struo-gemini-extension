# Struo for Gemini CLI

A [Gemini CLI extension](https://geminicli.com/docs/extensions/) for [Struo](https://struo.run), the open-source, multi-language build system for the projects you already have. It registers Struo's MCP server so Gemini can query your build graph and project memory, and build, test, and run your project with cached actions across Cargo, Swift Package Manager, Xcode, Mix, and annotated scripts.

## Install

Install Struo with [mise](https://mise.jdx.dev) so `struo` is on your `PATH`:

```bash
mise use -g "github:tuist/struo@$(mise latest github:tuist/struo)"
```

Then install the extension:

```bash
gemini extensions install https://github.com/tuist/struo-gemini-extension
```

Start Gemini CLI from your project's directory. Struo uses it as the workspace.

## What it runs

The extension starts `struo mcp --allow-run` locally over standard input and output. Nothing is sent to a remote service unless your project configures a shared cache or remote execution provider in `struo.toml`. With `--allow-run`, Struo also advertises tools that edit workspace files, build, test, run, and start processes; each one declares it in its annotations, and Gemini CLI asks before calling tools you have not trusted.

To expose only the inspection tools, override the server in your Gemini settings with `"args": ["mcp"]`.

## Learn more

- [Getting started](https://struo.run/docs/guide/getting-started)
- [Connect coding agents to Struo](https://struo.run/docs/guide/harness)
- [MCP tool reference](https://struo.run/docs/reference/mcp/tools)
- [Struo on GitHub](https://github.com/tuist/struo)

## License

MIT. See [LICENSE](LICENSE).
