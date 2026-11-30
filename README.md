# Paybook developer bootstrap: fresh Cloud Computer

**Project:** paybook-infrastructure
**Organization:** Paybook, Inc.
**Author:** Gerardo Treviño, Founder and CEO
**Contributors:** None
**Last Modified:** 2026-11-29

This public page contains **no secrets**. It is the only setup guide a fresh Cloud Computer can reach before it has the Paybook VPN and GitLab-ng access. After Step 3, everything else comes from the private Paybook repositories.

## Before you start: open your Cloud Computer's web terminal (developer)

You do **not** need SSH. Every command you type in this guide goes into the web terminal, which runs on your Cloud Computer in the browser.

1. Open the Manus app (desktop app, or `https://manus.im/app` in your browser) and sign in.
2. Open **Settings** (click your profile picture or name, then **Settings**).
3. Select the **My Computer** tab.
4. Under **Cloud computers**, click your Cloud Computer. Check that its status is **Online** or **Running**.
5. Click the **Terminal** button (on some screens it is called **Web terminal**). A new window or tab opens with a black terminal screen.
6. Wait for a prompt that ends in `:~$`, for example `ubuntu@cloud-pc-xxxx:~$`. You are now typing on your Cloud Computer, not on your own computer.

Keep this terminal open. Your own computer is only used to open the VPN file (Step 1) and GitLab-ng (Step 2). If the terminal does not load, check that the Cloud Computer is online and ask Claudio Montoya or Juan Valencia.

---

**Rules for everyone (developer and agent):**
- Never paste the VPN file, a token, a password or a private key into a chat, ticket, email or repository.
- Paste secrets only into **this machine's own terminal**, as shown below.
- Never put a token in a Git URL or a command argument.
- Reply **Done** after each step. If something fails, send only the error message, never the file or the token.

---

## For the agent: what to do on a fresh machine

A machine is fresh or incomplete when the access check in the project instructions does not print `ACCESS_OK` (VPN reachable, `~/.gitlab-ng-token` present with mode 600, and Git able to read `project-instructions`). Do these steps in order; each one skips itself if it already works. Do not skip or work around any of them.

The Paybook VPN is the **AWS Client VPN (OpenVPN)** profile from Infrastructure. Do not use Tailscale, WireGuard or any other VPN for this. If `~/AGENTS.md` does not exist, create it with the machine's hostname, IP and (after Step 0) domain.

0. **Domain.** If `~/AGENTS.md` already records this machine's domain and it resolves to this machine's IP, go to step 1. Otherwise, run the agent part of **Step 0**, send the developer the step 0.1 message with this machine's real IP in place of `xxx.xxx.xxx.xxx`, and wait until they reply with the confirmed domain. Do not start the VPN step before that.
1. **VPN.** If `ping -c 2 -W 3 10.48.1.29` already works, go to step 2. Otherwise, run the first agent part of **Step 1** (prepare the protected file), give the developer the **Before you start** section and the developer part of Step 1 with the real file name, wait for Done, then run the second agent part. After the VPN passes, remind the developer to do **Step 1.7** (delete the file from their own computer).
2. **GitLab-ng token.** If `~/.gitlab-ng-token` exists with mode 600 and Git can already read `project-instructions`, go to step 3. Otherwise, give the developer **Step 2** below and wait for Done.
3. **Clone and return.** Run **Step 3**, then go back to the project instructions and re-run their access check. Do not start project work from this page.

Do not ask the developer to do anything else in this phase. The agent does the rest of the setup.

---

## Step 0 — Machine domain (agent, then developer)

Every Cloud Computer gets its own domain name, for example `jane-doe-cc-1.internal-services.network`. Infrastructure creates it and the VPN file for that machine.

### Agent: find this machine's IP

```bash
curl -4 -fsS https://checkip.amazonaws.com
hostname
```

Send the developer the step 0.1 message **with `xxx.xxx.xxx.xxx` already replaced by this machine's real IP**, ready to copy. The developer must never have to look up or type the IP. Do not guess the IP or reuse another machine's.

### Developer: request your domain

**0.1** In **Mattermost**, send this message to **Claudio Montoya** or **Juan Valencia**. The agent gives you this message with your Cloud Computer's IP already filled in. Copy it as is; if you message Juan, change only the name:

```text
Hi Claudio, could you please create a domain for my new Cloud Computer? Its IP address is xxx.xxx.xxx.xxx. Thank you!
```

**0.2** Wait until they confirm the domain was created. They will also tell you how you'll receive your VPN file.

**0.3** Reply to the agent with **only the domain**, for example `jane-doe-cc-1.internal-services.network`. The domain is not a secret.

### Agent: confirm the domain

```bash
DOMAIN=REPLACE_WITH_DOMAIN_FROM_DEVELOPER
getent ahostsv4 "$DOMAIN" | awk '{print $1}' | sort -u
```

The result must match the IP from the start of this step. If it doesn't resolve yet, wait a few minutes and retry; new DNS records can take time. Do not continue with a different IP and never edit `/etc/hosts`. Record the domain in `~/AGENTS.md` for this machine. Continue to Step 1 only after it matches.

---

## Step 1 — VPN (agent, developer, agent)

Infrastructure gives the developer a VPN file (`.conf`) made **only for this machine** (the domain from Step 0). Never use anyone else's file.

### Agent: prepare a protected, empty file

Use the machine's short name, the first part of the domain (for example `jane-doe-cc-1` for `jane-doe-cc-1.internal-services.network`; it is the same name as the `.conf` file Infrastructure sends, for example `jane-doe-cc-1.conf`):

```bash
NAME=REPLACE_WITH_SHORT_NAME
command -v nano >/dev/null || sudo apt-get install -y nano
mkdir -p ~/aws-vpn && chmod 700 ~/aws-vpn
test -e ~/aws-vpn/$NAME.conf || install -m 600 /dev/null ~/aws-vpn/$NAME.conf
stat -c '%a %U %s' ~/aws-vpn ~/aws-vpn/$NAME.conf
```

Expect `700 ubuntu` for the folder and `600 ubuntu 0` for the empty file: only this user can read it, before any VPN content goes in. Then give the developer the steps below **with the real file name already filled in** (replace `jane-doe-cc-1` everywhere).

### Developer: paste the VPN file contents and save

**1.1 Open the web terminal** as shown in **Before you start**. You should see a prompt like `ubuntu@...:~$`.

**1.2 Open the file the agent prepared.** Paste this into the web terminal and press **Enter**:

```bash
nano ~/aws-vpn/jane-doe-cc-1.conf
```

An empty editor opens, with a menu at the bottom (`^O Write Out`, `^X Exit`). It is already protected so only you can read it.

**1.3 Copy the contents on your own computer.** On **your own computer** (not in the web terminal), find the `.conf` file Infrastructure sent you (same name as the file the agent opened, for example `jane-doe-cc-1.conf`), usually in **Downloads**. Open it with a plain text editor: on Mac, right-click → **Open With** → **TextEdit**; on Windows, right-click → **Open with** → **Notepad**. Select everything (**Cmd+A** or **Ctrl+A**) and copy it (**Cmd+C** or **Ctrl+C**). Close the text editor **without saving** any change.

**1.4 Paste.** Go back to the web terminal, click inside the editor, and paste (**Cmd+V** on Mac, **Ctrl+Shift+V** on Windows/Linux). Many lines appear. That is normal.

**1.5 Save and close.** Press **Ctrl+O** (Control, also on a Mac), then **Enter** to keep the same file name. Then press **Ctrl+X**. The `ubuntu@...:~$` prompt comes back.

**1.6 Tell the agent `Done`.**

### Agent: check, install and verify the VPN

```bash
set -e
NAME=REPLACE_WITH_SHORT_NAME
F=~/aws-vpn/$NAME.conf
test "$(stat -c '%a %U' "$F")" = '600 ubuntu'
test "$(wc -l < "$F")" -gt 20
test "$(grep -c -- '-----BEGIN' "$F")" -ge 2
command -v openvpn >/dev/null || { sudo apt-get update && sudo apt-get install -y openvpn; }
sudo install -d /etc/openvpn/client
sudo install -o root -g root -m 600 "$F" /etc/openvpn/client/aws.conf
rm -f "$F"
test "$(sudo stat -c '%U %a' /etc/openvpn/client/aws.conf)" = 'root 600'
test ! -e "$F"
sudo systemctl enable --now openvpn-client@aws
sleep 5
ip link show tun0 >/dev/null
ping -c 2 -W 3 10.48.1.29 >/dev/null
getent ahostsv4 gitlab-ng.internal-services.network >/dev/null
curl -fsSI --connect-timeout 8 https://gitlab-ng.internal-services.network >/dev/null
echo 'VPN gate passed'
```

Never print the file. If the content checks fail (too few lines or missing `-----BEGIN` blocks), the paste was incomplete: ask the developer to repeat steps 1.2–1.6 (in the editor, **Ctrl+K** repeatedly clears lines). The installed copy is readable only by the system (`root`, `600`), and the copy in `~/aws-vpn` is deleted. If the VPN does not start, check `systemctl status openvpn-client@aws` without printing the file. Never add GitLab-ng to `/etc/hosts` and never turn off certificate checks. A wrong or expired file needs a new one from Infrastructure.

Then tell the developer the VPN works and ask them to do **Step 1.7**.

### Developer: delete your local copy

**1.7 Delete the file from your own computer.** This VPN file is the key to the Paybook network for your Cloud Computer; a copy left on your laptop can be stolen or synced to the cloud.
- Delete the `.conf` file (Mac: drag it to the Trash, then **Finder → Empty Trash**; Windows: select it and press **Shift+Delete**).
- Delete it from anywhere else you saved or received it: other folders, iCloud/Google Drive/OneDrive, email attachments, and chat downloads.
- Copy any other text so the VPN contents are no longer in your clipboard.
- If you also use a VPN profile on your own computer, it is a **different** file imported into the AWS VPN Client. Keep that one only inside the AWS VPN Client.

Tell the agent `Deleted`.

---

## Step 2 — GitLab-ng token (developer)

Do this only after the agent confirms the VPN works. GitLab-ng is not reachable without it.

### Developer: create the token in GitLab-ng

**2.1** GitLab-ng only opens through the VPN. Use a browser on a computer connected to the Paybook VPN (for example your own computer with the **AWS VPN Client** profile Infrastructure gave you), and sign in to `https://gitlab-ng.internal-services.network`. If you don't have a VPN profile for your own computer, an account, or can't sign in, ask Claudio Montoya or Juan Valencia.

**2.2** Click your avatar (top left) → **Edit profile** → **Access tokens** (left menu) → **Add new token**.

**2.3** Fill in:
- **Token name:** your machine name from Step 0, for example `jane-doe-cc-1`
- **Expiration date:** the date Infrastructure gives you (no more than one year)
- **Scopes:** check only `read_repository` and `write_repository`

**2.4** Click **Create token**, then click the copy icon next to the token. GitLab shows it only once. Do not paste it anywhere except the web terminal in step 2.6, and do not save it in a file, note or password-less document on your own computer.

### Developer: save the token on the machine

Paste each command into the **web terminal** and press **Enter**, one at a time.

**2.5** Make new files private by default:

```bash
umask 077
```

**2.6** Enter the token. You'll see `Paste your GitLab-ng token and press Enter:`. Paste it and press **Enter**. **Nothing appears while you paste.** That is normal; it's hidden.

```bash
read -r -s -p 'Paste your GitLab-ng token and press Enter: ' T; echo
```

**2.7** Save it to a protected file:

```bash
printf '%s' "$T" > ~/.gitlab-ng-token && unset T && chmod 600 ~/.gitlab-ng-token
```

**2.8** Check it saved (this does not show the token):

```bash
wc -c ~/.gitlab-ng-token && stat -c %a ~/.gitlab-ng-token
```

You should see a number above 20 and then `600`. If you see `0`, repeat steps 2.6–2.8.

**2.9** Tell Git to use it for GitLab-ng:

```bash
git config --global credential.https://gitlab-ng.internal-services.network.helper store
```

```bash
printf 'protocol=https\nhost=gitlab-ng.internal-services.network\nusername=oauth2\npassword=%s\n\n' "$(cat ~/.gitlab-ng-token)" | git credential approve && chmod 600 ~/.git-credentials
```

Nothing is printed. That is normal.

**2.10** Test access:

```bash
GIT_TERMINAL_PROMPT=0 git ls-remote https://gitlab-ng.internal-services.network/infra-developers/project-instructions.git HEAD >/dev/null && echo 'GitLab-ng access OK'
```

You should see `GitLab-ng access OK`. If you see `Authentication failed` or `not found`, tell the agent the exact error text only (never the token). Usually the token is missing a scope or your account needs access from Infrastructure.

**2.11** Copy any other text so the token is no longer in your clipboard, then tell the agent `Done`. Do not send the token.

---

## Step 3 — Clone and continue (agent)

```bash
cd ~
test -d ~/project-instructions || git clone https://gitlab-ng.internal-services.network/infra-developers/project-instructions.git
test -d ~/skills || git clone https://gitlab-ng.internal-services.network/infra-developers/skills.git
```

Use these exact clean URLs, with no token in them. Then return to the project instructions and re-run their access check. When it prints `ACCESS_OK`, they continue with `~/project-instructions/<project>.md`, which covers identity, the project clone, Docker, memory indexes and everything else.

---

## Agent project instructions (same for every project)

Replace `megaheroes` with the project ID (for example `rex-protocol`):

```
At the start of every session, before taking any execution steps, do these steps in order.
Never ask for the VPN file, a token or a password in chat, and never print them.

1. Read ~/AGENTS.md on the connected cloud computer (if present).

2. ACCESS GATE (VPN + GitLab-ng token). Run this check:
     ping -c 2 -W 3 10.48.1.29 >/dev/null &&
     test -s ~/.gitlab-ng-token && test "$(stat -c %a ~/.gitlab-ng-token)" = 600 &&
     GIT_TERMINAL_PROMPT=0 git ls-remote https://gitlab-ng.internal-services.network/infra-developers/project-instructions.git HEAD >/dev/null &&
     echo ACCESS_OK
   - If it prints ACCESS_OK, continue to step 3.
   - If not, this is a fresh or incomplete machine. Follow the public setup guide exactly:
       https://github.com/Paybook/developer-bootstrap
     Then run the check again. Continue to step 3 only when it prints ACCESS_OK.
     If it still fails, STOP and tell the developer which part failed (VPN or token).
     Do not work around it or start project work.

3. Update the instructions repo (this is safe right after a fresh setup):
     If ~/project-instructions does not exist:
       git clone https://gitlab-ng.internal-services.network/infra-developers/project-instructions.git ~/project-instructions
     If its origin is not exactly that URL (for example GitHub, or a URL with a username or token), set origin to that URL.
     cd ~/project-instructions && git pull --rebase origin main

4. Read GIT-SYNC-POLICY.md and CANONICAL-REPOSITORIES.json, then read and follow
   ~/project-instructions/megaheroes.md completely.

Active project: megaheroes
```
