---
title: "OpenAI's mcpfs mounts MCP servers as a filesystem (@mathieu_brglt)"
date: 2026-12-04
source: https://x.com/mathieu_brglt/status/2128986533965525300
author: "@mathieu_brglt"
tags: [plugins, copilot-platform]
status: current
---

# OpenAI's mcpfs mounts MCP servers as a filesystem (@mathieu_brglt)

Source: [@mathieu_brglt, 4 Dec 2026, 22:55 Europe/London](https://x.com/mathieu_brglt/status/2128986533965525300), with the full text in `note_tweet.text`, linking [openai/mcpfs](https://github.com/openai/mcpfs). The author is commenting on an OpenAI release, not posting from an official OpenAI account. There is no image or video. By the afternoon of 5 Dec 2026 (around 16:24 Europe/London) the post had on the order of 1,500 likes, 84 replies and 2,000 bookmarks. That is reach, not a measured token saving.

## The claim

OpenAI has open-sourced mcpfs. The idea, as the post puts it, is to turn MCP servers into filesystems: instead of giving an agent every tool definition up front, you mount a server like a directory. Tools become executable commands, resources become files, and skills become directories. Agents then discover capabilities with `ls`, read docs with `cat`, run tools, and compose output with Unix pipes. The claimed benefits are less context from on-demand discovery, composition with existing CLI tools, simpler use inside a sandbox, and no change to the MCP protocol. The post calls it "still experimental" and "a very interesting direction for agent harnesses."

In-thread, [@mathieu_brglt](https://x.com/mathieu_brglt/status/2129125151157399715) told [@thdxr](https://x.com/thdxr/status/2129062179521409320) that you could mount new servers on the fly and use ordinary OS permissions, user groups and isolation without changing the agent. To a question about his own memory product, he said mcpfs was "part of the missing pieces" for shared agent memory and lower token use. Treat that second reply as his claim, not as a result from the mcpfs README.

## What checks out

The repo is real: [openai/mcpfs](https://github.com/openai/mcpfs), Apache 2.0, copyright OpenAI 2026, first public commit on 1 Dec 2026. It is a Rust workspace that exposes one or more MCP servers as a **read-only** filesystem, either as a local Linux FUSE mount (`mcpfs-fusefs`) or over vhost-user virtio-fs into a Linux guest (`mcpfs-virtiofs`). Tools are executable Bash scripts: open one as text (or pass `--help`) to read the name, description and schemas; running it sends a `tools/call` and writes the result to stdout, so pipes work. Resources are ordinary files. Skills use the MCP Skills extension and show up as directories with `SKILL.md` (and also under `resources/skill/...`). A `search` helper does a local substring match over the mounted catalogue. Unique names keep their paths; collisions get a `docs:search` style prefix, which the README documents and which a reply noticed.

The "no change to the protocol" line is right in one sense: mcpfs is a client-side adapter. [@albkry](https://x.com/albkry/status/2129190757722456453) asked who translates filesystem calls into MCP; the README is the answer (the FUSE or virtio-fs daemon holds the MCP session and maps open, read and tool ioctls onto `resources/read` and `tools/call`). It does not add a new MCP method. It also does not map everything: prompts, sampling, interactive elicitation and interactive OAuth have no filesystem mapping.

The "instead of exposing every tool up front" line needs a caveat. The **agent** can discover names with `ls` and read a schema only for the tool it opens, which is the intended context win. The **mount** itself still processes each server's catalogue immediately, before anyone opens a file or runs a tool. The official README warns that a slow or faulty server can delay startup for every server on the same mount, that discovery is capped at 262,144 projected nodes and a shared 64 MiB catalogue budget, and that you remount to refresh names and tool schemas. Official status is blunt: "mcpfs is a developer demo and is not production ready. Only use it with MCP servers you trust." There are no token measurements in the post or the README.

Security is stricter than "just Unix permissions." A process that can execute the mounted tools can act with the backend's MCP credentials. Bearer tokens must go over `https://`; on `http://`, mcpfs sends them in the clear. The filesystem is read-only, so replies that worry about agents writing into the mount are off, but the execute-equals-credentials rule is real.

## Useful replies

The most liked reply is [@thdxr](https://x.com/thdxr/status/2129062179521409320) (76 likes): "i still don't get the obsession with filesystems." [@stanbeingmean](https://x.com/stanbeingmean/status/2129157083799097358) added that you can already add tools on the fly without mcpfs.

[@marver](https://x.com/marver/status/2129225585092145427) argued that this is just a shell, that typed MCP tool definitions were not the problem with MCP, that "yolo" Bash and skills already give the same shape, and that unsandboxed command composition is an easy target for indirect prompt injection. [@vatsapranav_](https://x.com/vatsapranav_/status/2129245794616393900) made the approval point: once tools are commands you can pipe, approving one command says little about the whole pipeline or where the output goes. [@ruph](https://x.com/ruph/status/2129195560423092497) said a directory is better than a flat list, but the design is still step-heavy; the author only replied "one step at a time."

Several people asked for a measurement the post does not have. [@sharifhsn](https://x.com/sharifhsn/status/2129085784699609152) wanted a bench against Code Mode. [@deepseekcode_ai](https://x.com/deepseekcode_ai/status/2129235408760508736) and [@Ludwig_Marais](https://x.com/Ludwig_Marais/status/2129196432779333634) noted that a directory listing is itself a tool call, and that you should count total tokens per task, including lookups, against the old schema dump. [@conjibz](https://x.com/conjibz/status/2129196793070080193) said they had tried a filesystem interface to Slack and Gmail months earlier and did not think it worked well. [@stas_sorokin_](https://x.com/stas_sorokin_/status/2129187530079715836) asked who is allowed to add a server to the mount, after seeing a package bump add an MCP server outside the repo.

Ignore routing replies and praise that only restates the post.

## Related notes

- [Programmatic tool calling is a layer on MCP, not a replacement](2026-11-20-programmatic-tool-calling.md): the same instinct (stop stuffing every tool schema into the prompt; let the agent search or write code against tools) still sits on MCP. mcpfs is another client-side layer, not a replacement, and it has not been benched against Code Mode.
- [MCP or CLI? Yes. (@zeeg)](2026-11-10-zeeg-mcp-or-cli.md): a dedicated CLI was already a way to give agents Unix-style tools without a FUSE mount.

## Copilot mapping

Do not drop this into Sam's GitHub Copilot factory as a default. It is an official OpenAI demo, Linux-only (FUSE 3 or a virtio-fs guest), and explicitly not production ready. The useful idea is already available in milder form: prefer a small set of shell and CLI tools, or programmatic calls, over loading dozens of MCP schemas into every coding-agent turn, as the earlier Code Mode note said. If you try mcpfs at all, do it in a trusted Linux sandbox (for example a locked-down Actions or Codespaces VM), mount only servers you trust, keep bearer tokens on HTTPS, and treat the mount as a permission boundary: anything that can run a mounted tool has those credentials.

Do not assume lazy `ls` is automatically cheaper. Measure total tokens and steps against today's MCP tool list and against Code Mode, including discovery. Keep typed approvals for anything that sends, deploys or spends, because a pipe can hide a second call. Decide in repo policy who may add a server to the mount. Prompts, OAuth and elicitation still need another path. pstack's deterministic checks stay the gate. A neater filesystem is not a substitute for tests, review or a human on merge.
