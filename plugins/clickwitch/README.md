# ClickWitch plugin for Codex and Claude Code

Save an existing image to its ClickWitch section and open the section's review link. For a new image, ClickWitch supplies the prompt and ordered references for your host's image tool. If you need the complete page, assemble the saved images in ClickWitch.

With ClickWitch Pro, ask your connected AI to save a draft you wrote in chat. The pack opens in your ClickWitch project with the section titles, copy and image prompts ready to edit. Saving it preserves your monthly pack allowance. Asking ClickWitch to write a new pack uses one page from that allowance. Asking ClickWitch to draw a saved section uses one image credit when the image is delivered. A host with read-only access can give you the web import link.

Source: [jk7g14/clickwitch-plugin](https://github.com/jk7g14/clickwitch-plugin) · [Agent installation guide](https://raw.githubusercontent.com/jk7g14/clickwitch-plugin/main/INSTALL.md) · [MIT license](https://github.com/jk7g14/clickwitch-plugin/blob/main/LICENSE) · [한국어 법률·적용 범위](https://github.com/jk7g14/clickwitch-plugin/blob/main/LEGAL.ko.md)

## What is installed

This repository ships an installable plugin for **both Codex and Claude Code**. Each host loads its own manifest and marketplace catalog, with a shared execution skill and remote MCP configuration:

```text
.agents/plugins/marketplace.json       # Codex marketplace
.claude-plugin/marketplace.json        # Claude Code marketplace
plugins/clickwitch/
  .codex-plugin/plugin.json            # Codex plugin manifest
  .claude-plugin/plugin.json           # Claude Code plugin manifest
  .mcp.json                           # ClickWitch HTTP MCP connection
  skills/generate-detail-page-images/
    SKILL.md                          # Generate, save and merge workflow
    agents/openai.yaml                # Codex skill metadata
  LICENSE                             # Standard MIT license
  LEGAL.ko.md                         # Korean legal context and scope
```

Use the installation guide for the CLI plugin or connect the remote MCP server from ChatGPT or Claude. Eligible connections also show ClickWitch's in-chat image quote and generation tools. [Installation guide](https://raw.githubusercontent.com/jk7g14/clickwitch-plugin/main/INSTALL.md)

## Copy to your agent

Paste this into **Codex or Claude Code**:

```text
Install the ClickWitch plugin in the agent host I am using now. Read https://raw.githubusercontent.com/jk7g14/clickwitch-plugin/main/INSTALL.md and follow its instructions. Preserve my existing plugins and settings. Verify installation, then tell me whether ClickWitch account connection or a new session is still needed. Do not create a pack or generate images during installation.
```

The agent reads the guide and uses your host's plugin commands. Copying this request does not itself install anything. Account connection uses ClickWitch OAuth in your host; credentials are never part of the plugin. If the host cannot execute installation commands, it supplies the exact commands below and identifies the missing capability.

## Install directly

These commands add the public GitHub marketplace named `clickwitch` and install its `clickwitch` plugin. See [INSTALL.md](https://github.com/jk7g14/clickwitch-plugin/blob/main/INSTALL.md) before reusing an existing installation or marketplace with the same name.

### Codex app / CLI

Requires a Codex CLI with `codex plugin` support, available in the environment used by your agent:

```sh
codex plugin marketplace add jk7g14/clickwitch-plugin
codex plugin add clickwitch@clickwitch
```

Start a **new Codex task** to pick up the installed skill and MCP tools. Use the host's ClickWitch account-connection prompt to sign in. A standalone MCP connection provides tools but does not install this plugin's execution skill.

### Claude Code

```sh
claude plugin marketplace add jk7g14/clickwitch-plugin
claude plugin install clickwitch@clickwitch --scope user
```

Run `/reload-plugins` when available, or restart Claude Code. Open `/mcp` and authenticate the plugin's ClickWitch connection. The skill is `/clickwitch:generate-detail-page-images`.

Codex commands were checked against `codex-cli 0.144.1` help and Claude commands against `2.1.263`. [Claude marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) · [Claude plugin activation](https://code.claude.com/docs/en/discover-plugins) · [Claude MCP](https://code.claude.com/docs/en/mcp)

### Local source or ZIP fallback

A source checkout or the optional ClickWitch ZIP includes both marketplace catalogs and `plugins/clickwitch/`. From that folder, replace the GitHub source in the first command with `.` for Codex or `./` for Claude. The plugin selector is still `clickwitch@clickwitch`. Preserve hidden folders. Use this fallback only when the marketplace name is not already registered to a different source; do not overwrite an existing source to switch installation methods.

## Run and resume

After installation and account connection, provide either a result URL or the workspace/product set you want to rebuild.

> Continue this ClickWitch run. Generate only missing section images, save them to their existing sections, and assemble the final page: [paste your result URL].

For a new or regenerated pack, the skill first reuses existing workspaces, products, brands, concepts, categories and ready advertising models through ClickWitch inventory tools. It filters by workspace and query, applies category filters to categories/concepts, uses `modelMode` for concept/model eligibility, then keeps the selected product roles complete across languages such as Korean, Japanese and English. For comparison requests, provide the baseline run or manifest and the exact variants to test; the skill keeps those outputs separate instead of widening the experiment on its own.

The skill preserves the workspace, run and section IDs, product facts, chosen model references, chosen category/theme, product roles and custom-image sections. It passes the exact execution prompt with the complete ordered attachment set to the selected host image tool or ChatGPT UI. It respects installed browser, computer-use and image-tool instructions.

For assembly, open the pack in ClickWitch, check the saved thumbnails and selected versions, then use the editor's vertical merge action. Open the merged image to verify section order. When resuming, reuse an existing unsaved image before generating a new one.

Image generation and file transfer depend on the host. The ClickWitch editor provides a local file upload when the connection cannot send an image.

### Save an existing image

Mention the ClickWitch result link and section in your request. Supply the file through a supported attachment picker or share a direct HTTPS image link. The MCP write tool `clickwitch_save_section_image` saves the image to that section and returns `review_url`.

For a read-only connection, `clickwitch_prepare_section_image_save` returns a short-lived `save_url` when it receives a downloadable image. Open the link and confirm the save in ClickWitch. In ChatGPT, choose a file from the picker when available. In Claude, use a direct HTTPS image link. If the host cannot send either, use the section review link to upload the local file in ClickWitch.

The plugin connects to `https://clickwitch.ai/api/mcp`. Available tools depend on the connected host, server, and permissions. Preparing and saving an existing section image uses zero ClickWitch credits. Creating a new pack follows the connected server's allowance rules. ClickWitch-rendered images use ClickWitch image credits. Host settings such as Latest, 6 Pro, Medium effort, or the image model apply to rendering in that host.

## Source, license and contributions

The public repository contains the plugin, marketplace catalogs and installation documentation under the standard MIT license. [LEGAL.ko.md](https://github.com/jk7g14/clickwitch-plugin/blob/main/LEGAL.ko.md) explains the Korean legal context without adding conditions to MIT. The ClickWitch web service, private reference corpus and customer files are not included in this distribution; their terms or rights do not change the MIT permissions for the included source. GitHub distribution is separate from inclusion in a provider's curated plugin directory.

Use [GitHub issues](https://github.com/jk7g14/clickwitch-plugin/issues) for reproducible plugin problems and pull requests for small changes. Include host/version, synthetic fixtures, expected versus actual behavior and verification results. Never include credentials, private references or customer files. Keep exact prompts, attachment ordering, workspace ownership, credit confirmation and saved/merged completion checks intact.

Use [ClickWitch support](https://clickwitch.ai/dashboard/support) for account problems and private security reports. Privacy: [policy](https://clickwitch.ai/privacy); terms: [terms](https://clickwitch.ai/terms).

## Contributor validation

From the public repository root, validate Claude's plugin and marketplace manifests with a compatible Claude Code CLI:

```sh
claude plugin validate ./plugins/clickwitch
claude plugin validate ./.claude-plugin/marketplace.json
```

The repository's `plugins/clickwitch/SUBMISSION_TESTS.md` lists host integration scenarios; it is a test plan, not a claim that every scenario passed. Validate both host manifests, install from a disposable configuration, and verify the exposed skill and MCP connection before releasing changes. Keep the two plugin versions synchronized and bump the version for a new release. A complete generated/saved/merged run remains a separate execution test.
