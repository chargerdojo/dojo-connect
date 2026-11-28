<h1 align="center">dojo-connect</h1>

<p align="center">
  Test your private OCPI endpoint before your partners do.
</p>

<p align="center">
  <a href="https://github.com/chargerdojo/dojo-connect/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/chargerdojo/dojo-connect?label=release&color=2e7d32"></a>
  <a href="https://github.com/chargerdojo/dojo-connect/blob/main/LICENSE"><img alt="Licence" src="https://img.shields.io/badge/licence-proprietary-555"></a>
</p>

---

`dojo-connect` is the [ChargerDojo](https://chargerdojo.com) local connector. It lets ChargerDojo
run OCPI conformance suites against a charge point operator (CPO) or eMSP backend on your laptop
or private network, without exposing that service to the internet. It requires Integrate or
above.

The connector opens an **outbound** WebSocket to ChargerDojo and forwards our requests to the
local origins you name. ChargerDojo plays the other side of your OCPI connection, such as the eMSP
when you test a CPO.

With it you can:

- Run conformance suites on OCPI 2.1.1, 2.2.1 and 2.3.0 against a service behind your firewall.
- Send manual OCPI requests and complete a registration started from ChargerDojo.
- Run it in CI next to the service under test, with the token from your secret store.

Journeys and load runs against your own service need a public test endpoint. ChargerDojo refuses
production endpoints for these runs. Use a public tunnel for a private test service. An incoming
registration callback also needs a public tunnel. See
[Test a private endpoint](https://docs.chargerdojo.com/guide/connect-a-local-endpoint#start-a-tunnel).

This repository holds the released binaries for macOS, Linux and Windows. The source is not
published here.

## Install

Pick your platform. The macOS and Linux blocks download the binary, check it against its entry
in the published `checksums.txt`, and install it on your `PATH` only when that check passes. They
stop if a download fails, the entry is missing or the checksum does not match. On Windows,
download and check it in a folder you control.

**macOS, Apple silicon** (Intel: set `BIN=dojo-connect-darwin-amd64`):

```sh
BIN=dojo-connect-darwin-arm64
curl -fsSLO "https://github.com/chargerdojo/dojo-connect/releases/latest/download/$BIN" &&
curl -fsSLO https://github.com/chargerdojo/dojo-connect/releases/latest/download/checksums.txt &&
grep "  $BIN\$" checksums.txt > "$BIN.sha256" &&
shasum -a 256 -c "$BIN.sha256" &&
sudo install -d /usr/local/bin &&
sudo install -m 755 "$BIN" /usr/local/bin/dojo-connect
```

**Linux, x86-64** (arm64: set `BIN=dojo-connect-linux-arm64`):

```sh
BIN=dojo-connect-linux-amd64
curl -fsSLO "https://github.com/chargerdojo/dojo-connect/releases/latest/download/$BIN" &&
curl -fsSLO https://github.com/chargerdojo/dojo-connect/releases/latest/download/checksums.txt &&
grep "  $BIN\$" checksums.txt > "$BIN.sha256" &&
sha256sum -c "$BIN.sha256" &&
sudo install -d /usr/local/bin &&
sudo install -m 755 "$BIN" /usr/local/bin/dojo-connect
```

**Windows, x86-64**, in PowerShell:

```powershell
Invoke-WebRequest https://github.com/chargerdojo/dojo-connect/releases/latest/download/dojo-connect-windows-amd64.exe -OutFile dojo-connect.exe
Invoke-WebRequest https://github.com/chargerdojo/dojo-connect/releases/latest/download/checksums.txt -OutFile checksums.txt
Get-FileHash .\dojo-connect.exe -Algorithm SHA256
```

Compare the printed hash with the `dojo-connect-windows-amd64.exe` entry in `checksums.txt`.

On macOS or Linux, check it worked:

```sh
dojo-connect --version
```

On Windows, run `.\dojo-connect.exe --version` from the download folder.

Every build is on the [latest release](https://github.com/chargerdojo/dojo-connect/releases/latest)
page if you would rather download by hand.

> [!IMPORTANT]
> **On macOS, download with `curl` rather than a browser.** We do not sign the binaries yet, so a
> browser marks the file as quarantined and macOS kills the first run silently, leaving only an
> exit code. If that has already happened, clear the mark in the download folder and run it
> again:
>
> ```sh
> xattr -d com.apple.quarantine ./dojo-connect-darwin-arm64
> ```
>
> On Windows, SmartScreen warns instead: choose **More info**, then **Run anyway**. Verify the
> checksum before you run either.

## Run it

As an organisation admin, open **Testing**, then **Endpoints** in ChargerDojo. Choose **Add an
endpoint**, then **Behind a local connector**, then **Pair a connector**. Give it a name you will
recognise in endpoints and reports. Copy the pairing token when it appears; it is shown once.

Run the binary next to your service. In Bash or zsh, read the token without echoing it or saving
it in shell history:

```sh
printf 'Pairing token: '
read -rs DOJO_CONNECTOR_TOKEN
printf '\n'
export DOJO_CONNECTOR_TOKEN
dojo-connect --target http://localhost:8000
```

In PowerShell, from the download folder:

```powershell
$env:DOJO_CONNECTOR_TOKEN = [System.Net.NetworkCredential]::new('', (Read-Host 'Pairing token' -AsSecureString)).Password
.\dojo-connect.exe --target http://localhost:8000
```

In CI, inject `DOJO_CONNECTOR_TOKEN` from your secret store.

Confirm the connector shows as connected in **Endpoints**, select it in the endpoint form, then
[save and register your endpoint](https://docs.chargerdojo.com/guide/connect-a-partner#add-the-endpoint-in-the-browser).
Keep the connector running until the suite finishes. Press Ctrl+C to stop it and revoke it in
**Local connectors** when it is no longer needed.

### Flags

| Flag | Meaning |
| --- | --- |
| `--target` | Where to forward, for example `http://localhost:8000`. Required. Repeat it for a service that answers on more than one port. |
| `--token` | The pairing token. Prefer `DOJO_CONNECTOR_TOKEN`, which keeps it out of command-line arguments and shell history. |
| `--name` | The name the connector announces, printed as `connected as target "<name>"`. Defaults to the machine's hostname. The app shows the name you gave when pairing. |
| `--allow-public-target` | Forward to a target that resolves to a public address. Off by default. |
| `--max-retries` | Give up after this many failed reconnects. The default is to keep trying. |
| `--log-level` | `error`, `info` or `debug`. The default is `info`. |
| `--server` | The connector gateway to connect to. Defaults to ChargerDojo's gateway. Use `wss://`; `ws://` is accepted for loopback gateways. |
| `--version` | Print the version and exit. |

### Exit codes

A CI job reads these.

| Code | Meaning |
| --- | --- |
| `0` | Asked to stop, stopped cleanly. |
| `1` | The flags are wrong. |
| `2` | The server refused the pairing token, or the token was revoked while connected. |
| `3` | Stopped and not coming back: another connector took over this token, the server could not read a frame we sent or did not receive the initial hello, or reconnecting was given up on. |

## What it does, and what it will not do

It is a pipe. Test suites, checks and verdicts all run on ChargerDojo's servers.

- It forwards **only** to the origins you name with `--target`. A request for any other host or
  port is refused. Loopback aliases match, so `localhost`, `127.0.0.1` and `[::1]` count as the
  same origin.
- By default it forwards only to loopback, private-network and link-local unicast addresses,
  carrier-grade NAT (`100.64.0.0/10`), addresses in `0.0.0.0/8` and the IPv6 unspecified address
  (`::`). It checks the address a name resolves to every time it dials a request. The connector
  blocks the cloud metadata addresses on its denylist even with `--allow-public-target`.
- It needs no inbound access to your network.
- One token, one machine. Start a connector elsewhere with the same token and the first one stops.
  Pair a second connector for a second machine. An organisation can pair up to ten.

Anyone holding the pairing token can answer as your endpoint. Keep it in a secret store and revoke
it if it leaks.

## Help

The full setup and troubleshooting guide is
[Test a private endpoint](https://docs.chargerdojo.com/guide/connect-a-local-endpoint).
[Plans and pricing](https://docs.chargerdojo.com/guide/plans) shows which plans include the
local connector.

Trouble with a release, a checksum that does not match, or a binary that will not start:
[support@chargerdojo.com](mailto:support@chargerdojo.com).

## Licence

Proprietary. With an active ChargerDojo account you may download and run these binaries on
machines you control. See [LICENSE](LICENSE) for the full terms.
