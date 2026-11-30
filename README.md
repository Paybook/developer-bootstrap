# Paybook developer bootstrap: fresh Cloud Computer

**Project:** paybook-infrastructure
**Organization:** Paybook, Inc.
**Author:** Gerardo Treviño, Founder and CEO
**Contributors:** None
**Last Modified:** 2026-11-29

This public page contains **no secrets**. It is the only setup guide a fresh Cloud Computer can reach before it has the Paybook VPN and GitLab-ng access. After Step 3, everything else comes from the private Paybook repositories.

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
1. **VPN.** If `ping -c 2 -W 3 10.48.1.29` already works, go to step 2. Otherwise, give the developer **Step 1** below, wait for Done, then run the agent part of Step 1.
2. **GitLab-ng token.** If `~/.gitlab-ng-token` exists with mode 600 and Git can already read `project-instructions`, go to step 3. Otherwise, give the developer **Step 2** below and wait for Done.
3. **Clone and return.** Run **Step 3**, then go back to the project instructions and re-run their access check. Do not start project work from this page.

Do not ask the developer to do anything else in this phase. The agent does the rest of the setup.

---

## Step 0 — Machine domain (agent, then developer)

Every Cloud Computer gets its own domain name, for example `x-cc-1.internal-services.network`. Infrastructure creates it and the VPN file for that machine.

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

**0.3** Reply to the agent with **only the domain**, for example `x-cc-1.internal-services.network`. The domain is not a secret.

### Agent: confirm the domain

```bash
DOMAIN=REPLACE_WITH_DOMAIN_FROM_DEVELOPER
getent ahostsv4 "$DOMAIN" | awk '{print $1}' | sort -u
```

The result must match the IP from the start of this step. If it doesn't resolve yet, wait a few minutes and retry; new DNS records can take time. Do not continue with a different IP and never edit `/etc/hosts`. Record the domain in `~/AGENTS.md` for this machine. Continue to Step 1 only after it matches.

---

## Step 1 — VPN (developer, then agent)

Infrastructure gives you a VPN file (`.conf`) made **only for your machine** (the domain from Step 0). Do not use anyone else's file.

### Developer: put the VPN file on the machine

Do these one at a time. Paste each command into the **web terminal** of your Cloud Computer and press **Enter**. Do not paste anything into the chat.

**1.1 Open the web terminal.** Open your Cloud Computer and choose **Terminal**. You should see a prompt like `ubuntu@...:~$`.

**1.2 Create a private folder for the file:**

```bash
mkdir -p ~/aws-vpn && chmod 700 ~/aws-vpn
```

Nothing is printed. That is normal.

**1.3 Start the file.** This command waits for you to paste. The cursor moves to a new empty line and nothing else happens. That is normal.

```bash
(umask 077; cat > ~/aws-vpn/aws.conf)
```

**1.4 Paste the contents.** On your own computer, open your `.conf` file in a text editor (TextEdit on Mac, Notepad on Windows). Select everything (**Cmd+A** or **Ctrl+A**), copy it (**Cmd+C** or **Ctrl+C**), and paste it into the web terminal (**Cmd+V** or **Ctrl+Shift+V**).

**1.5 Save it.** Press **Enter** once, then press **Ctrl+D** (on a Mac too: Control, not Command). The `ubuntu@...:~$` prompt comes back.

**1.6 Check it saved** (this does not show the contents):

```bash
wc -l ~/aws-vpn/aws.conf && grep -c -- '-----BEGIN' ~/aws-vpn/aws.conf
```

You should see a line count above 20 and a second number of at least 2. If you see `0` or `No such file`, repeat steps 1.3–1.6.

**1.7 Tell the agent `Done`.**

### Agent: install and verify the VPN

```bash
set -e
test -s ~/aws-vpn/aws.conf || { echo 'VPN file not present'; exit 1; }
command -v openvpn >/dev/null || { sudo apt-get update && sudo apt-get install -y openvpn; }
sudo install -d /etc/openvpn/client
sudo install -o root -g root -m 600 ~/aws-vpn/aws.conf /etc/openvpn/client/aws.conf
rm -f ~/aws-vpn/aws.conf
sudo systemctl enable --now openvpn-client@aws
sleep 5
ip link show tun0 >/dev/null
ping -c 2 -W 3 10.48.1.29 >/dev/null
getent ahostsv4 gitlab-ng.internal-services.network >/dev/null
curl -fsSI --connect-timeout 8 https://gitlab-ng.internal-services.network >/dev/null
echo 'VPN gate passed'
```

If it fails, check `systemctl status openvpn-client@aws` without printing the file. Never add GitLab-ng to `/etc/hosts` and never turn off certificate checks. A wrong or expired file needs a new one from Infrastructure.

---

## Step 2 — GitLab-ng token (developer)

Do this only after the agent confirms the VPN works. GitLab-ng is not reachable without it.

### Developer: create the token in GitLab-ng

**2.1** GitLab-ng only opens through the VPN. Use a browser on a computer connected to the Paybook VPN (for example your own computer with the **AWS VPN Client** profile Infrastructure gave you), and sign in to `https://gitlab-ng.internal-services.network`. If you don't have a VPN profile for your own computer, an account, or can't sign in, ask Claudio Montoya or Juan Valencia.

**2.2** Click your avatar (top left) → **Edit profile** → **Access tokens** (left menu) → **Add new token**.

**2.3** Fill in:
- **Token name:** your machine name from Step 0, for example `x-cc-1`
- **Expiration date:** the date Infrastructure gives you (no more than one year)
- **Scopes:** check only `read_repository` and `write_repository`

**2.4** Click **Create token**, then click the copy icon next to the token. GitLab shows it only once. Do not paste it anywhere except the terminal in step 2.6.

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

**2.11 Tell the agent `Done`.** Do not send the token.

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
