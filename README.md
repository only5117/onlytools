<div align="center">

# ONLYTOOLS

### One command. A whole toolbox for your server.

A single bash script that turns 200+ server and terminal jobs — copying websites, hosting WordPress, tunnels, VPNs, game panels, security, backups — into a numbered menu.<br>
You type simple numbers. onlytools does the hard part, and never changes your system without showing you the steps first.

[![Version](https://img.shields.io/badge/version-9.6.0-a66bff)](https://github.com/only5117/onlytools/blob/main/tools)
[![Shell](https://img.shields.io/badge/shell-bash-2b7fff)](https://github.com/only5117/onlytools/blob/main/tools)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Platforms](https://img.shields.io/badge/runs%20on-Ubuntu%20%7C%20Debian%20%7C%20Termux-2b7fff)](#-where-it-works)
[![Open source](https://img.shields.io/badge/open%20source-%E2%9C%93-5ad17a)](https://github.com/only5117/onlytools)
[![Stars](https://img.shields.io/github/stars/only5117/onlytools?style=social)](https://github.com/only5117/onlytools/stargazers)

[Try demo first](#-try-demo-first) · [Quick start](#-quick-start) · [What you get](#-what-you-get) · [Help](https://only5117.github.io/onlytools/help.html) · [Discord](https://discord.gg/TAhVqtr5JM)

</div>

---

## ✨ Highlights

<table><tr>
<td width="25%" align="center">🌐<br><b>Copy & host</b><br><sub>Save a public site, clean its files, serve it in one step</sub></td>
<td width="25%" align="center">☁️<br><b>Go online instantly</b><br><sub>Cloudflare Tunnel, Tailscale or your own WireGuard VPN</sub></td>
<td width="25%" align="center">🎮<br><b>Game panels</b><br><sub>Pterodactyl, Pelican, PufferPanel, Blueprint</sub></td>
<td width="25%" align="center">🛡️<br><b>Safer by default</b><br><sub>Asks before deleting, shows every step, never silently upgrades</sub></td>
</tr></table>

---

## 👀 Try demo first

Not sure what onlytools does? **Look around before you run anything.**

The demo is a pretend Ubuntu terminal in your browser. Type `run` to open the menus, or type `tour` and watch it copy a website, clean the files and host them. **Nothing is installed and nothing on your device changes.** Every result in the demo is an example.

<div align="center">

### 👉 [**Try demo first → only5117.github.io/onlytools**](https://only5117.github.io/onlytools/)

</div>

New to terminals? The **[Help page](https://only5117.github.io/onlytools/help.html)** walks you through every task one step at a time.

---

## 🤔 What is onlytools?

Linux can do almost anything, but it often needs long commands that are hard to remember and easy to get wrong. onlytools puts them in a menu. Pick a number, answer a simple question, and it does the work.

- It **shows the steps** and asks before changing your system.
- It **asks before deleting** anything, and never upgrades packages unless you choose to.
- Errors come with a **suggested fix**.
- It's **one script**, free and open source, so anyone can read it.

## 🚀 Quick start

**1. Open a terminal** on your server, computer or Termux.

**2. Paste this and press Enter:**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/only5117/onlytools/main/tools)
```

**3. Type a number** and press Enter. Type `0` to go back. Type a word, like `wireguard`, to search every tool.

Server tools (firewall, panels, VPN) need the administrator account:

```bash
sudo bash -c 'bash <(curl -fsSL https://raw.githubusercontent.com/only5117/onlytools/main/tools)'
```

## ⚡ By hand vs onlytools

| You want to... | By hand | With onlytools |
|---|---|---|
| Copy a website | Learn the `wget` options, then rename the files it saves badly | Type the address |
| Run Cloudflare Tunnel on any VPS | Find the right install method, write a service file | Paste your token. If the first way fails, it offers a second that works without systemd |
| Open game ports | Remember `ufw` rules for TCP and UDP | Pick the game |
| Install WordPress | Set up NGINX, PHP, a database, config, secret keys and SSL | Type your domain and pick a password option |
| Run your own VPN | Make keys, edit configs, set up routing | Create the server, add a client, scan the QR code |
| Keep a test site running while you work | Open a second terminal | Choose "keep using the menu" |
| Undo a bad file cleanup | Hope you made a backup | Undo or Redo for 7 days |

## 🧰 What you get

| Menu | What you can do |
|---|---|
| 🌐 **Websites** | Copy public websites, check if a site is online, see your IP, host a folder in the background, install a web stack, WordPress, sites and proxies with free SSL, deploy from GitHub, a database manager, make a QR code for any link |
| 📁 **Files and Backups** | Search, find duplicates, back up, verify a backup isn't damaged, restore, zip, unzip, undo and redo, scheduled jobs, config restore points, large files, file checksums |
| 🎮 **Game Panels** | Pterodactyl v1 and v2 with Wings, Pelican, PufferPanel, Blueprint |
| 🖥️ **Server** | Docker and a small app store, firewall and game ports, SSH security check, Fail2ban, users and SSH keys, safe cleanup, swap, timezone, a problem finder, log search, login history, password maker, waiting updates, security auto-update |
| 🛰️ **Network** | Cloudflare Tunnel, Tailscale, WireGuard with QR codes, SSH tunnels, network test, SSL expiry check, port check |
| ⚙️ **Install & Manage** | Install what's missing, check for updates, export your settings, color themes, logs and backups, uninstall onlytools' own files |
| ⭐ **Favorites** | Keep the tools you use most in one place |

## 📖 Easy examples

**Copy a website and open it**

```text
Websites → Copy website → All in one → type: example.com
```

**Put your server online**

```text
Network → Cloudflare Tunnel → Install service → paste your token
```

**Make a VPN for your phone**

```text
Network → WireGuard → Install → Create server → Add client → scan the QR code
```

**Install WordPress**

```text
Websites → Web hosting → WordPress → type your domain
```

**Open ports for a game**

```text
Server → Firewall ports → Open game ports → pick your game
```

## 💻 Where it works

| System | Website and file tools | Server tools and panels |
|---|---|---|
| Ubuntu 22.04 / 24.04, Debian 12 / 13 | Yes | Yes, as root |
| Other Linux, macOS | Most | Limited |
| Android (Termux) | Meant to work | No |

Panels need systemd and about 2 GB of RAM.

## ❓ Common questions

**Can it copy any website?** No. It copies public pages. Logins, some JavaScript content and sites that block copying won't work. Copy only sites you're allowed to.

**Do I need KVM or systemd for Cloudflare Tunnel?** No. With systemd it installs a service. Without it, it can run the tunnel in the background until you reboot.

**Is it free and safe?** It's free and open source (MIT). It asks before deleting and shows each step. Passwords you choose are never written to the log.

**Will it change my server without asking?** No. Anything that changes the system shows its steps first. Nothing is upgraded unless you choose to.

More answers are on the **[Help page](https://only5117.github.io/onlytools/help.html)**.

## 🆕 New in 9.6

- **Backup manager:** make, check, rename, copy and delete backups
- **Security checks:** who can log in, admin users, SSH keys, open permissions
- **Everyday tools:** split and join big files, service overview, DNS records, load time and more

## ⚠️ Testing status

The menus, file tools, undo, background hosting, scheduled jobs, GitHub pulls, backup verification and the web demo have been tested, including real good/corrupted backup files. The system installers (panels, WireGuard, WordPress, Fail2ban, Docker apps and others) follow official guides but have so far been tested only against simulated system commands, **not on real servers**. Try them on a spare VPS first. The update checker's branch logic (newer release found / up to date / no internet / curl missing) has been tested against a simulated GitHub response, not a live GitHub API call.

## 💬 Request a feature or report a bug

Open the **[Help page](https://only5117.github.io/onlytools/help.html#request)**, fill in a title and details, copy the message and post it in our **[Discord](https://discord.gg/TAhVqtr5JM)**.

⭐ **If onlytools helps you, please star the repo.**

## 📜 License

[MIT](LICENSE) © 2026 only5117
