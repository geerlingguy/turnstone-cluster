# Turnstone Cluster

[![CI](https://github.com/geerlingguy/turnstone-cluster/actions/workflows/ci.yml/badge.svg)](https://github.com/geerlingguy/turnstone-cluster/actions/workflows/ci.yml)

A local AI cluster configuration to run [Turnstone](https://github.com/turnstonelabs/turnstone) on computers I have in the studio.

| Host | Hardware | Role | Model | Runtime |
| --- | --- | --- | --- | --- |
| `ai-server.mmoffice.net` | Ryzen 9 9950X, 64 GB, 2x Radeon AI PRO R9700 (Ubuntu) | Turnstone + LLM | [`qwen3.8-27b-r9700`](https://huggingface.co/StillDeadcode/qwen3.8-27b-fp8) | [Radiance](https://forum.level1techs.com/t/ultimate-2x-r9700-guide-for-qwen-3-8-27b-mxfp4-200t-s-c-1-500t-s-at-c-8/257789) (Docker) |
| `dell-precision.local` | Dell Pro Precision 9 T4, Xeon 698X, 256 GB, 2x RTX PRO 6000 Blackwell Max-Q (Ubuntu) | LLM | [`qwen4-35b`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8), [`glm-5.3-flash`](https://huggingface.co/12fn/GLM-5.3-Flash-NVFP4-W4A16-2x-RTX-PRO-6000), [`qwen3.8-27b-dell`](https://huggingface.co/Inferact/Qwen3.8-27B-NVFP4), or [`glm-5.3`](https://huggingface.co/unsloth/GLM-5.3-GGUF) | vLLM or llama.cpp (Docker) |

The playbook (`main.yml`) has four plays:

  1. **Security**: Applies [`geerlingguy.security`](https://github.com/geerlingguy/ansible-role-security) to every node (SSH keys only, no root login, fail2ban, automatic security updates), and [`geerlingguy.firewall`](https://github.com/geerlingguy/ansible-role-firewall) (iptables; replaces ufw and firewalld). SSH and mDNS are open to all; everything else only to `firewall_allowed_networks` (your LAN by default).
  2. **AI nodes**: Sets up an OpenAI-compatible LLM server on port 8000 on each node (installing Docker, and on Ubuntu NVIDIA nodes the NVIDIA driver and container toolkit, if needed). Per-node model settings live in `host_vars/`.
  3. **Turnstone node**: Checks out Turnstone, generates its secrets, maps its workspace to `~/turnstone-workspace`, and runs it with Docker Compose. Repos in `turnstone_workspace_repos` (by default, just the Markdown from my blog) are cloned into the workspace and pulled every 6 hours. Nodes run a `turnstone-tools:local` image with `gh`, the Docker CLI, Ansible, Molecule, and the Debian packages in `turnstone_node_apt_packages` (by default, OpenSCAD) added, and a Docker-in-Docker sidecar runs Molecule's test containers. See [PR workflow](#pr-workflow). The dashboard is served on port 443.
  4. **Monitoring**: Installs `node_exporter` (CPU, RAM, AMD GPUs) and `nvidia_gpu_exporter` (NVIDIA GPUs) on every node, and runs Prometheus (30 days of history) and Grafana on the Turnstone node. See [Monitoring](#monitoring).

## Setup

  1. Install Ansible on your computer: `pip3 install ansible`
  2. Install an OS on each node:
     - **R9700 server**: Ubuntu 26.04 LTS. In the BIOS, enable Above 4G Decoding and Resizable BAR, and put the GPUs in the two CPU-attached x16 slots (x8/x8), so the cards can use peer-to-peer transfers. The playbook installs Docker.
     - **Dell Precision**: Ubuntu 26.04 LTS. The playbook installs Docker, the NVIDIA driver, and the NVIDIA container toolkit, then reboots, and sets the node to boot to the console: GLM-5.3-Flash fills each GPU to within a few MiB, leaving no room for a desktop. After any hardware change, POST can take 45+ minutes with no video; wait it out.
       To switch models, set `dell_model` in `host_vars/dell-precision.local.yml` to `qwen4-35b` (the default; Qwen4-35B-A3B, one copy per GPU, 1M context), `glm-5.3-flash` (one model across both GPUs), `qwen3.8-27b-dell` (one copy per GPU, for more concurrent requests), or `glm-5.3` (full GLM-5.3 at Q3_K_XL in llama.cpp, split across both GPUs and system RAM; smarter but much slower, 1 request at a time, 128K context), re-run the playbook, and update the model's alias in Turnstone.
  3. Make sure you can SSH into each node with your SSH key, as a user with `sudo` privileges. The playbook disables password logins.
  4. Clone this repository and install the required roles and collections:

     ```
     git clone https://github.com/geerlingguy/turnstone-cluster.git
     cd turnstone-cluster
     ansible-galaxy install -r requirements.yml
     ```

  5. Copy the example inventory and config files, then edit them to match your setup (if you reach the cluster over a VPN, add its subnet to `firewall_allowed_networks`):

     ```
     cp example.hosts.ini hosts.ini
     cp example.config.yml config.yml
     ```

  6. (Optional) Adjust the models each node runs in `host_vars/`.
  7. Make sure Ansible can reach every node: `ansible all -m ping`
  8. Run the playbook (`-K` prompts for your sudo password):

     ```
     ansible-playbook main.yml -K
     ```

     First runs take a long time: models are downloaded before the LLM servers start (GLM-5.3-Flash is 179 GiB, GLM-5.3 is 343 GB; set `hf_token` in `config.yml` for faster downloads). To set up just one node, use `--limit`, e.g. `--limit ai-server.mmoffice.net`.

  9. Open the Turnstone dashboard at `https://ai-server.mmoffice.net` and log in. Then, under **System → Models**, add each model using the alias, base URL, and concurrency printed at the end of the playbook run. Make `qwen3.8-27b-r9700` the default (Settings → Model → `default_alias`), and leave the roles empty so they use the default.

     Turn on the **Tools**, **Vision**, **Server-side reasoning parser**, and **Reasoning-effort control** capabilities as appropriate for each model.

  10. (Optional) Add integrations in the dashboard: the GitHub MCP server (see [PR workflow](#pr-workflow)), and tool policies under **Governance → Policies** (e.g. allow `web_*`).
  11. (Optional) Set up the [Discord bot](#discord).

To upgrade Turnstone, change `turnstone_version` in `config.yml` (back up the database first with `docker exec turnstone-postgres-1 sh -c 'pg_dumpall -U "$POSTGRES_USER"' > turnstone-backup-$(date +%F).sql`) and run the playbook again.

## PR workflow

Turnstone can check out a PR (or start a new change) on a GitHub repo, change it, run its tests the way its CI does (including Molecule, or `docker run` test scripts), and comment or open a PR as the [geerlingbot](https://github.com/geerlingbot) account, with my approval before anything is posted.

Molecule runs in a privileged Docker-in-Docker container (`docker`), which only the Turnstone nodes can reach. The agent never gets the host's Docker socket. Leftover test containers are removed nightly.

GitHub access is split so that anything other people see needs approval:

| Token (on geerlingbot) | Type | Where it goes | Can |
| --- | --- | --- | --- |
| Bot | Fine-grained, **All repositories** (owned by geerlingbot), **Contents** and **Workflows** read and write | `turnstone_github_token` in `config.yml` (written to gh's `hosts.yml` for `gh` and `git` in bash) | Read public repos; sync, branch, and push (including force-push) to geerlingbot's forks, without asking |
| Write | Classic, `public_repo` scope | GitHub MCP server in the dashboard | Fork, comment, open PRs, each after approval |

The write token has to be a classic token: fine-grained tokens can't comment on or open PRs against repos the account doesn't own. A push to a branch with an open PR updates that PR without asking; nothing new gets posted upstream without approval.

Set it up:

  1. Add the bot token and `turnstone_git_email` (geerlingbot's noreply address from its GitHub email settings) to `config.yml` and run the playbook.
  2. Under **Extensions → MCP Servers**, add (or edit) a server named `github`: Streamable HTTP, URL `https://api.githubcopilot.com/mcp/`, auth **Static headers**:

     ```
     Authorization: Bearer <write token>
     X-MCP-Tools: add_issue_comment,update_issue_comment,fork_repository,create_pull_request,update_pull_request
     ```

     `X-MCP-Tools` limits the server to those write tools: no merge or delete (`update_pull_request` can close a PR, so read its approval card), and no read tools, so the model reads by cloning and using `gh` instead of pulling files one at a time into its context.
  3. Leave the GitHub tools without a policy, so every call asks first. If Smart Approvals is on, its judge can clear `ask` calls without you, so turn it off if you want to see every write yourself.
  4. Under **Skills → Discover → Import from GitHub**, paste `https://github.com/geerlingguy/turnstone-cluster/tree/master/skills/github-pr`.

Skills only load when asked for, so start the workstream with `/skill github-pr`, then ask something like: "Review https://github.com/geerlingguy/ansible-role-ntp/pull/152 and test it."

## Discord

Turnstone's `channel` gateway (already part of its Compose stack) can run a Discord bot, so I can chat with Turnstone from Discord. @mention the bot (or use `/ask`) and it starts a thread with its own workstream; replies in the thread go to that workstream. Tool approvals show up as Approve/Reject buttons. See Turnstone's [channel docs](https://github.com/turnstonelabs/turnstone/blob/main/docs/channels.md).

Set it up:

  1. In the [Discord developer portal](https://discord.com/developers/applications), create an application (e.g. `geerlingbot`). On the **Bot** tab, reset and copy the token, and turn on **Message Content Intent**.
  2. Under **OAuth2 → URL Generator**, select the `bot` and `applications.commands` scopes, and the View Channels, Send Messages, Send Messages in Threads, Create Public Threads, Read Message History, Add Reactions, and Embed Links permissions. Open the generated URL to add the bot to your server.
  3. Set `turnstone_discord_token` and `turnstone_discord_guild` (your server's ID; right-click the server with Developer Mode on → **Copy Server ID**) in `config.yml`, and run the playbook.
  4. Create an API token for your Turnstone user in the dashboard's admin panel, then run `/link` in Discord and paste it. The bot ignores users who haven't linked.

## Monitoring

Open `http://<turnstone-node-ip>:3000` (the playbook prints the URL) for the **Turnstone Cluster** dashboard. It's read-only and needs no login. It shows cluster-wide totals at the top, a **Turnstone** row (workstreams, tool calls, judge calls and latency, and token usage across every model, including cloud models like Claude), then one row per node with CPU, RAM, GPU utilization and power, decode/prefill tokens/s, running/waiting requests, and KV cache usage.

Prometheus recording rules (`files/monitoring/rules.yml`) put vLLM, Radiance, and llama.cpp metrics under the same names (`llm:*`, `gpu:*`, `node:*`), so every node's row looks the same regardless of runtime. Each node's `llm_metrics_type` (`vllm` or `radiance`) tells Prometheus how to scrape it; llama.cpp's `/metrics` is scraped the same way as vLLM's. Radiance's `/stats` JSON is converted by `json_exporter`.

Prometheus itself listens only on `127.0.0.1:9090` on the Turnstone node. To edit dashboards in Grafana, log in as `admin` (set `grafana_admin_password` in `config.yml`). The provisioned dashboard is read-only, so save edits as a copy, or edit `files/monitoring/grafana/generate_dashboard.py` and regenerate `turnstone-cluster.json` with it.

## License

GPLv3 or later. See [LICENSE](LICENSE).

## AI Disclaimer

Much of the code in this project was initially generated by, or modified by, AI tools. Part of the reason for this project's existence is to see how much of my infrastructure automation process I can manage with the assistance of LLMs.

## Author

[Jeff Geerling](https://www.jeffgeerling.com).
