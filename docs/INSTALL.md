# Installing and configuring PrintBridge

This is the end-to-end guide for deploying PrintBridge at a customer site: preparing the Azure-hosted print server, installing PrintBridge on a machine inside the customer's LAN, and configuring the two so they talk to each other. Follow it in order — each step depends on the one before it.

## What you'll need

- Administrator access to the customer's Azure-hosted Windows print server (the one running the ERP application).
- **A Windows server on the customer's LAN, with internet access, and administrator access to it.** This is where PrintBridge itself runs — it's the only supported deployment target. Internet access is required for two things: reaching the Azure server's public IP over outbound TCP/22 (the tunnel itself), and fetching the release binary from GitHub during install.
- At least one network printer reachable from that LAN machine (a RAW/JetDirect-capable printer listening on port 9100 is the common case).

## Overview

Today, the Azure server reaches printers on the customer's LAN through a site-to-site VPN. PrintBridge removes that requirement:

```
ERP → Print Spooler → 127.0.0.1:<port>   (on the Azure server)
        │  outbound-only SSH tunnel
        ▼
PrintBridge (on the customer's LAN) → the real printer
```

PrintBridge runs on a machine inside the customer's LAN and opens an outbound SSH connection to the Azure server — nothing needs to be reachable from Azure into the customer's network. On the Azure side, each printer's existing printer object is repointed at a loopback address instead of the printer's real IP; the ERP application, Print Spooler, and printer driver never change. PrintBridge itself never inspects the print data — it's a transparent relay between the tunnel and the real printer.

## Step 1 — Prepare the Azure server

This is a one-time setup on the Azure server: enabling its SSH server, creating a dedicated low-privilege account for the tunnel to authenticate as, and opening the one inbound port (TCP/22) that replaces the VPN.

Follow **[RUNBOOK.md](RUNBOOK.md)** for the full, detailed steps. Come back here once you've completed through step 4 (disabling password authentication) — step 5 onward needs PrintBridge's own public key, which you'll get in Step 4 below.

## Step 2 — Install PrintBridge on the LAN machine

Download `printbridge-windows-amd64.exe` from the **[public releases mirror](https://github.com/BarryWhitfieldRDS/printbridge-releases/releases/latest)** — no GitHub account or login required, this is the recommended path for customers/MSPs. It's kept in sync automatically with this repository's own releases and contains only binaries and install docs, no source code.

```powershell
gh release download --repo BarryWhitfieldRDS/printbridge-releases-releases --pattern "printbridge-windows-amd64.exe"
```

(Drop `--pattern` to grab everything including the checksums file. To pin a specific version instead, add the tag: `gh release download v0.2.0 --repo ...`.)

If you're Reflexdata staff working from this private repo directly instead, the same release is also published here — that requires a GitHub credential with read access (same requirement as cloning the repository): `gh release download --repo BarryWhitfieldRDS/printbridge-releases --pattern "printbridge-windows-amd64.exe"`.

### Install as a Windows Service

From an elevated PowerShell session, in the folder you downloaded it to:

```powershell
.\printbridge-windows-amd64.exe service install -config "$env:ProgramData\PrintBridge\config.json" -webui-addr 127.0.0.1:8080
```

This registers PrintBridge with the Windows Service Control Manager and starts it immediately, with automatic start on boot. `printbridge-windows-amd64.exe service uninstall` removes it later if needed.

The web UI is now reachable at `http://127.0.0.1:8080` — since it holds SSH key material, it's bound to loopback only by design. Access it from the console/RDP session on that machine directly, or tunnel to it (`ssh -L 8080:localhost:8080 <that machine>`) from your own workstation.

> **Linux is not a supported deployment target.** A `printbridge-linux-amd64` release binary and a [printbridge.service](printbridge.service) systemd unit exist and the binary runs, but this path has never been validated against real infrastructure — everything in this guide assumes Windows Service.

## Step 3 — First-run setup

Open `http://127.0.0.1:8080`. You'll land on **Welcome to PrintBridge**, which asks you to set an admin password (at least 8 characters, entered twice to confirm) — this secures the web UI itself and, on first save, generates PrintBridge's own SSH keypair.

## Step 4 — Connection Settings

Go to **Connection Settings**:

1. Enter the Azure server's **host**, **port** (22 unless changed), and **username** (the dedicated account from RUNBOOK.md step 3, e.g. `printbridge-svc`), then **Save**.
2. Under **Bridge public key**, copy the line shown.
3. Under **Required authorized_keys restrictions**, copy the `permitopen`/`permitlisten` options shown — there's one pair per enabled printer mapping, computed live, so come back to this page and re-copy it any time you add or remove a mapping.
4. Combine both into the single `authorized_keys` line RUNBOOK.md step 5 describes, and install it on the Azure server exactly as that step describes (including the ownership/ACL guidance — it matters).
5. Back in the web UI, click **Fetch and Trust Host Key**. Before confirming, verify the fingerprint shown matches one of the Azure server's own host keys (RUNBOOK.md step 6 has the exact command — check all the server's host key types, not just one).
6. Click **Test Connection** and confirm it reports success.

## Step 5 — Add printer mappings

Go to **Printer Mappings → Add Printer**, and fill in:

- **Name** — a label for this printer.
- **Remote port** — the loopback port this printer will be reached at on the Azure side (must be unique across your mappings).
- **Destination host** — the printer's real IP address on the customer's LAN.
- **Destination port** — usually `9100` (RAW/JetDirect).
- **Enabled** — checked.

Add one mapping per printer. Each one needs a matching `permitopen`/`permitlisten` pair on the Azure server (Step 4.3 above) before it can connect — see "Adding a printer later" in RUNBOOK.md for the exact sequence when doing this after initial setup.

## Step 6 — Provision the printers on Azure

Go to **Provisioning**, download the generated PowerShell script, and run it **as Administrator** on the Azure server. For each enabled mapping it creates a loopback TCP/IP printer port and a printer object (using the "Generic / Text Only" driver, unless you're using a printer that needs its own vendor driver — see RUNBOOK.md's "Adding a printer later" step 5 for that). It's safe to re-run any time after adding new mappings; it only creates what's missing.

## Step 7 — Verify

Print a real test job (or send a raw file) through the newly created printer object on the Azure server, and confirm it comes out on the physical printer. Then check the **Dashboard** on the PrintBridge side — the mapping should show its listener as `active`, with byte counts and a recent timestamp reflecting the job that just went through.

## Adding a printer later

See RUNBOOK.md's **"Adding a printer later"** section — it covers the full sequence (add the mapping, update `authorized_keys`, re-run provisioning) including one easy-to-miss step: PrintBridge won't notice an `authorized_keys` change on its own, so a newly added mapping needs a nudge (toggle its Enabled checkbox, or restart the service) before its listener will come up.

## Day-2 operations

- **Dashboard** shows the tunnel's overall state (`connected`/`connecting`/`disconnected`) and, per mapping, whether its listener is active, bytes relayed, and last activity.
- **Logs** shows recent activity for troubleshooting.
- Reconnection is automatic: a service restart, a brief network interruption, or the Azure server's SSH service restarting are all recovered from without any manual intervention — the tunnel reconnects on its own with backoff.

## Uninstalling

```powershell
printbridge-windows-amd64.exe service uninstall
```

(or `sudo systemctl disable --now printbridge` on Linux). This only removes the service registration — delete `config.json` separately if you want to remove the stored configuration and keys too.
