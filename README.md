# Magento 2 Skills Plugin

A Claude plugin packaging **30 Magento 2 / Adobe Commerce agent skills** so they can be
installed into the Claude desktop app (Cowork) and Claude Code via the plugin marketplace
mechanism.

Skills are sourced from [`maxnorm/magento2-agent-skills`](https://github.com/maxnorm/magento2-agent-skills)
and repackaged here in Claude plugin format (`.claude-plugin/marketplace.json` + `plugins/magento`).

## Install

### Claude desktop app (Cowork)
1. **Settings → Plugins → Add marketplace**
2. Enter: `dylinmat/magento2-skills-plugin`
3. Install the **magento** plugin from the `magento2-skills` marketplace.

### Claude Code (CLI)
```text
/plugin marketplace add dylinmat/magento2-skills-plugin
/plugin install magento@magento2-skills
```

## Skills included

Backend: module / feature / model / api / cronjob / ui-component developers · php · xml specialists
Frontend: hyva · luma · theme · frontend · css · alpine · knockout · magewire · requirejs
Quality & ops: code-reviewer · issue-debugger · performance / security / cache / index analysts
Infra: deployment · environment · local-environment engineers · upgrade-specialist
Commerce data: catalog · order · configuration specialists

## Credit & license

Skills authored by [maxnorm](https://github.com/maxnorm/magento2-agent-skills). MIT licensed.
This repository only repackages them in Claude plugin format.
