# local-host — unified status dashboard for all background services and timers running on this machine

An index and operations dashboard for the background processes running on this AWS EC2 instance. Rather than hunting through individual project repos to check on services, use this repo to get a unified status view — as a web dashboard or from the terminal.

## Usage

**Web dashboard** (always-on, installed as a systemd `--user` service): open [http://local-host.lan:8099](http://local-host.lan:8099) in a browser (`local-host.lan` is a `/etc/hosts` entry pointing at 127.0.0.1 — see [Machine configuration](#machine-configuration) below; `http://127.0.0.1:8099` works identically). Auto-refreshes every 15 seconds. `GET /api/status` returns the same data as JSON; `GET /health` is a liveness probe.

**Terminal**:
```bash
./status.sh
# or from anywhere:
lh-status
```

Prints a grouped summary of every managed systemd service and timer — active state, last run time, next scheduled run, and any recent errors from the journal. A summary line at the end shows total unit count and how many are OK vs. failed.

Both surfaces are built on the same Python core (`lh_dashboard/`) and read the same unit inventory (`config/units.yaml`) — see [Architecture](#architecture) below.

## How oneshot units are reported

A oneshot sits at `inactive (dead)` between runs, so its state line says nothing about whether the last run actually worked. Two adjustments make them legible:

- **`Finished:` and `Last exit:`** — the timestamp the last run ended (`InactiveEnterTimestamp`) and the code it exited with (`ExecMainStatus`), colored green for 0 and red otherwise. These only print once the unit is idle. While a run is in flight the line reads `Last run: in progress — result pending`, because systemd resets `ExecMainStatus` to 0 at start and leaves `InactiveEnterTimestamp` pointing at the *previous* run — reporting either mid-run would announce a successful run at the wrong timestamp.
- **A 24-hour journal window**, against 1 hour for long-running services. A midnight job that fails at 02:00 is invisible in a 1-hour window by the time anyone reads the dashboard over coffee. `backup-usb.service` failed at 02:27 on 2026-08-11 and the dashboard showed clean at 09:00; that is what prompted the change. This window is applied by unit type (`Type=oneshot` → 24h, everything else → 1h) regardless of whether the unit is system- or user-scoped — the original bash implementation's user-scope check hardcoded a 1h window for all user units, which silently missed this exact failure mode for user-scope oneshots; that bug is fixed in the current implementation and covered by `tests/unit/test_core_window_selection.py`.

## Architecture

Rewritten in 2026 from a single 300-line bash script into a small tested Python package, to fix a real bug (see above), eliminate drift between this file, `CLAUDE.md`, and the script's hardcoded unit list, and add a web UI.

```
lh_dashboard/
├── systemd_client.py   # the only module that shells out to systemctl/journalctl
├── core.py             # StatusChecker, oneshot classification, error-window selection, tally
├── config.py           # loads config/units.yaml
├── render_terminal.py  # terminal renderer (used by cli.py / status.sh)
├── web.py              # Flask app: HTML dashboard + JSON API
├── cli.py              # lh-status entry point
└── render_readme.py    # regenerates the tables below from config/units.yaml
config/units.yaml        # single source of truth for every tracked unit
tests/unit/, tests/functional/   # pytest suite — run with `.venv/bin/pytest tests/`
deploy/local-host-dashboard.service   # the web dashboard's own systemd --user unit
run.py                   # waitress entrypoint used by the systemd unit
status.sh                 # now a 3-line wrapper around `lh-status`, kept so the
                           # existing bashrc alias and Claude Code skill keep working
```

### Adding a new process

Edit `config/units.yaml` — add the unit under its project (or a new project header). No code changes needed; both `lh-status` and the web dashboard read this file directly. After editing, regenerate the tables below with:

```bash
.venv/bin/lh-render-readme
```

### Setup (fresh checkout)

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[test]"
.venv/bin/pytest tests/unit tests/functional   # should all pass before touching anything
```

### Install / re-install the web dashboard

```bash
cp /home/fewill/code/local-host/deploy/local-host-dashboard.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now local-host-dashboard.service
systemctl --user status local-host-dashboard.service
curl -s http://127.0.0.1:8099/health
```

## Processes tracked

The tables below are generated from `config/units.yaml` — do not hand-edit between the markers; run `.venv/bin/lh-render-readme` after changing the config instead.

<!-- BEGIN GENERATED UNITS -->

### usb-encrypt (`../usb-encrypt`)

| Unit | Type | Purpose |
|---|---|---|
| `backup-usb.timer` | Timer | triggers backup-usb.service daily |
| `backup-usb.service` | Service | encrypted USB + S3 sync (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `backup-poller.service` | Service | SQS poller — always running |

### versionpulse (`../versionpulse`)

Running on EC2 (i-02e64f5c34c5b1e76) — both versionpulse.service and versionpulse-autocommit.service. SSH: versionpulse-aws

### opn-support (`../opn-support`)

| Unit | Type | Purpose |
|---|---|---|
| `opn-support-poller.service` | Service | Slack #ops-support channel monitor — always running |
| `gh-event-poller.service` | Service | watches opn-support + TransferError repos for issue comments and state changes — always running |
| `opn-support-rtp-funding-watcher.service` | Service | inotify watch on the opn-support repo root: rtp-funding-*.json (month-end) → case + drafted delivery email in support.opn.inc; waiting-*.json (rcnt-xfer-anlsys) → proactive case with a note table; Slack-notifies #ops-support — always running. Since 2026-09-09 the case record is support.opn.inc; the SMS inbound poller and the mailbox import are retired (mail and SMS replies land in the tool directly). |
| `opn-support-dmarc-import.timer` | Timer | triggers opn-support-dmarc-import.service every 30 min |
| `opn-support-dmarc-import.service` | Service | copies new DMARC aggregate reports from the Thunderbird INBOX into ../dmarc-reports for /dmarc-triage (oneshot) — inactive (dead) is normal; runs only when triggered by timer; the one inbox scan left after the mailbox import was retired |
| `opn-support-intake-canary.timer` | Timer | triggers opn-support-intake-canary.service weekday mornings at 6am ET |
| `opn-support-intake-canary.service` | Service | verifies pending probe emails to support@opn.inc and dismisses confirmed ones as noise every run; skips sending a new probe if a real inbound case landed in the last 24h, otherwise sends one; alerts #ops-support starting ~20h after a probe goes missing, repeating each weekday morning it's still missing, final alert and give-up at 3 days (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `opn-support-nagios-import.timer` | Timer | triggers opn-support-nagios-import.service every 30 min |
| `opn-support-nagios-import.service` | Service | captures new Nagios alert emails (nagios@inf-mon1.int.wingcash.com) from the Thunderbird INBOX into ../nagios as structured records (alerts.jsonl) plus raw .eml, for outage tracking and analysis (oneshot) — inactive (dead) is normal; runs only when triggered by timer |

### slack-notify (`../slack-notify`)

| Unit | Type | Purpose |
|---|---|---|
| `slack-notify-poller.service` | Service | OPN Assistant DM → desktop notification — always running |
| `poller-healthcheck.timer` | Timer | triggers poller health check every 15 min |
| `poller-healthcheck.service` | Service | verifies slack-notify and rfp pollers are active and logging; alerts #ops-support after 1h of sustained failure (oneshot) — inactive (dead) is normal; runs only when triggered by timer |

### bank-core-config-tests (`../bank-core-config-tests`)

| Unit | Type | Purpose |
|---|---|---|
| `rfp_poller.service` | Service | SQS poller — auto-accepts inbound OPN RFPs, Slack DM on accept/update — always running |

### issr-non-nativ (`../issr-non-nativ`)

| Unit | Type | Purpose |
|---|---|---|
| `issr-non-nativ.timer` | Timer | triggers return at 12:00, 19:00, 23:00 daily |
| `issr-non-nativ.service` | Service | returns non-native holdings to internal issuers (oneshot) — inactive (dead) is normal; runs only when triggered by timer; requires VPN (DNS for walletapi.bridge.opnfi.net) |

### rcnt-xfer-anlsys (`../rcnt-xfer-anlsys`)

| Unit | Type | Purpose |
|---|---|---|
| `waiting-monitor.timer` | Timer | triggers waiting transfer scan every 15 min |
| `waiting-monitor.service` | Service | detects stuck RTP/FedNow credits, drops alert to opn-support (oneshot) — inactive (dead) is normal; runs only when triggered by timer |

### grafana-logs (`../grafana-logs`)

| Unit | Type | Purpose |
|---|---|---|
| `grafana-logs-monitor.service` | Service | polls Loki every 15 min for duplicate credit requests — always running |

### analyzerouting (`../analyzerouting`)

| Unit | Type | Purpose |
|---|---|---|
| `analyzerouting-sync.timer` | Timer | triggers fetch + commit + push every Monday at 06:00 |
| `analyzerouting-sync.service` | Service | fetches FedNow/RTP/ACH tables and pushes to GitHub (oneshot) — inactive (dead) is normal; runs only when triggered by timer; requires bradley-wilkes-2024 OpenVPN and 1Password desktop |

### month-end (`../month-end`)

| Unit | Type | Purpose |
|---|---|---|
| `month-end-extract.timer` | Timer | triggers extraction on 1st of each month at 06:00 |
| `month-end-extract.service` | Service | pulls transaction data from API (oneshot) — inactive (dead) is normal; runs only when triggered by timer; requires 1Password desktop |
| `month-end-report.timer` | Timer | triggers report generation on 1st of each month at 07:00 |
| `month-end-report.service` | Service | generates month-end Excel reports (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `weekly-rtp-funding-report.timer` | Timer | fires Thu + Fri at 15:50 CT (2:50pm MT); wrapper gates on delivery date (holiday-aware) |
| `weekly-rtp-funding-report.service` | Service | generates NABC weekly RTP prefunding report (oneshot) — inactive (dead) is normal; runs only on delivery day |
| `daily-pool-reconciliation-report.timer` | Timer | fires daily at 20:15 CT (7:15pm MT), after the 19:50 CT network-handover cutoff |
| `daily-pool-reconciliation-report.service` | Service | reconciles each NABC pool-backed account (Enova, Finix) for the cycle just closed and, when every check passes, drops the workbook in ../sec-file-xfer for SFT delivery to NABC; exits 1 with no drop if a site is unavailable or any check fails (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `month-end-check-credentials.service` | Service | on demand, no timer: month-end check-credentials --client nabc in the report services' environment — 1Password, then a token and one history row per OPN site (hub + every active merchant site); writes nothing; exit 1 if any site fails. Run: systemctl --user start month-end-check-credentials.service (oneshot) — inactive (dead) is normal; runs only when started by hand |

### onboard (`../onboard`)

| Unit | Type | Purpose |
|---|---|---|
| `nabc-demo-buildup.timer` | Timer | triggers buildup run 1x/day (07:13 local) |
| `nabc-demo-buildup.service` | Service | RTNAUTO random-amount suite against opn-cust-demo pool-backed account (oneshot) — inactive (dead) is normal; runs only when triggered by timer. Temporary, remove after the NABC demo. |
| `rfr-watch.timer` | Timer | triggers the RTP request-for-return watch hourly at :07; disables itself once every request is final (CASE-2026-1143) |
| `rfr-watch.service` | Service | read-only GET /t on each recorded request (RFRWatch.py); on a status change drops rfr-status-*.json into ../opn-support (oneshot) — inactive (dead) is normal; runs only when triggered by timer |

### webhook (`../webhook`)

| Unit | Type | Purpose |
|---|---|---|
| `webhook.service` | Service | local HTTP sink on 127.0.0.1:8098 for OPN/WingCash sandbox webhooks — always running |

### compliance-readiness (`../compliance-readiness`)

| Unit | Type | Purpose |
|---|---|---|
| `opn-compliance-assignment-reminders.timer` | Timer | triggers reminder run weekdays at 08:00 |
| `opn-compliance-assignment-reminders.service` | Service | Slack DMs assignees with outstanding (overdue or due within 7 days) compliance assignments (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `opn-compliance-schedule-reminders.timer` | Timer | triggers schedule reminder run Mondays at 08:00 |
| `opn-compliance-schedule-reminders.service` | Service | Slack DMs schedule owners with overdue/due-soon compliance schedules (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `opn-compliance-legacy-secret-activity.timer` | Timer | triggers the Loki app-activity report Mondays at 07:30 |
| `opn-compliance-legacy-secret-activity.service` | Service | per-app Loki authentication activity joined against the newest Apps export → reports/app-activity-<date>.{md,json}; evidence for ASG-2026-0024 (oneshot) — inactive (dead) is normal; runs only when triggered by timer |

### sec-file-xfer (`../sec-file-xfer`)

| Unit | Type | Purpose |
|---|---|---|
| `sec-file-xfer-queue.timer` | Timer | triggers sec-file-xfer-queue.service every 15 min — live since 2026-10-07 |
| `sec-file-xfer-queue.service` | Service | sends each file dropped in ../sec-file-xfer/outbox/<service>/ (settled 60s): month-end's NABC reports go to outbox/nabankco-sftp/ and are uploaded over SFTP by key (sft.nabankco.com:1022, host key pinned) to NABC's /ToNAB/Reports folder — SFTP only since 2026-10-23, no MOVEit package; files in outbox/nabankco/ (by hand) still go as MOVEit packages; moves each to sent/<service>/ and posts a Sent to ... line to #ops-support per file; month-end's weekly RTP funding report skips the wait (process-queue --file, run at drop time); failures stay queued, alert #ops-support once (daily reminder; the sent line marks recovery), open a support.opn.inc case (owner nabc) after 3 failed runs, and exit 1 (oneshot) — inactive (dead) is normal; runs only when triggered by timer |
| `sec-file-xfer-check.service` | Service | on demand, no timer: xfer.py check-credentials in the queue's environment — SFT login, package rules, contact IDs, queue recipients, SFTP key login and Reports folder, Slack read, support.opn.inc whoami; sends nothing; exit 1 if any check fails. Run: systemctl --user start sec-file-xfer-check.service (oneshot) — inactive (dead) is normal; runs only when started by hand |

### local-host (`.`)

| Unit | Type | Purpose |
|---|---|---|
| `local-host-dashboard.service` | Service | this dashboard's own web service on 127.0.0.1:8099 — always running. A down dashboard can't render itself, so this entry is only meaningful when checked from lh-status or a secondary vantage point. |

<!-- END GENERATED UNITS -->

## Notes and install steps by project

Context that doesn't belong in `config/units.yaml` (AWS backends, VPN/1Password dependencies, per-project install steps, shared credentials) lives here instead, keyed by project name to match the generated tables above.

### opn-support

Since 2026-09-09 the case record is **support.opn.inc** (source in `../ops-support`); the units here feed it. `opn-support-rtp-funding-watcher.service` is a `systemctl --user` unit (Linger is on, so it survives logout). It watches the opn-support repo root and runs a processor per drop file: `rtp-funding-*.json` (from `../month-end`) becomes a case with a drafted delivery email, and `waiting-*.json` (from `../rcnt-xfer-anlsys`) becomes a proactive case with a transfer note table. Both reach the tool through `../opn-support/scripts/support_mcp.py`, which reads the personal access token from `opn_support.pat` in `../opn-support/credentials.yml` via `op read` with `OP_SERVICE_ACCOUNT_TOKEN` from `../opn-support/.env`; that item lives in the `onboard credentials` vault, the only vault the service account can read. A token failure leaves the drop file in place for the next trigger and logs to `../opn-support/logs/rtp_funding_drop.log` / `waiting_drop.log`.

```bash
# Install / re-install (user scope)
cp ~/code/opn-support/notifications/opn-support-rtp-funding-watcher.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now opn-support-rtp-funding-watcher.service
systemctl --user status opn-support-rtp-funding-watcher.service
```

`opn-support-dmarc-import.timer`/`.service` (user scope, every 30 minutes) is the one inbox scan that survived the cutover: `../opn-support/scripts/import_dmarc_reports.py` reads the tail of the Thunderbird INBOX mbox, keeps the DMARC aggregate reports delivered through `dmarc-reports@opn.inc` (attachment verified to decode), and writes each once into the root of `../dmarc-reports` for the `/dmarc-triage` skill. No credentials or VPN needed; state in `~/.opn_dmarc_import_state`, log in `../opn-support/logs/dmarc_import.log`.

```bash
cp ~/code/opn-support/notifications/opn-support-dmarc-import.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now opn-support-dmarc-import.timer
```

`opn-support-intake-canary.timer`/`.service` (user scope, every 3 hours) confirms the support@opn.inc round trip is alive even on a day with no real customer mail to check `/intake-audit` against: `../opn-support/scripts/intake_canary.py` verifies every pending probe email on each run and dismisses a confirmed one as noise, and sends a fresh probe from bradley@opn.inc to support@opn.inc via SendGrid — about once a day while healthy, but every ~3 hours once one goes unconfirmed past ~20 hours, since a rejected probe may never arrive even after the forward is fixed and only a new one can prove recovery. Alerts #ops-support on the same schedule (repeating, not just once) and gives up after 3 days. State in `~/.opn_intake_canary_state`, log in `../opn-support/logs/intake_canary.log`.

```bash
cp ~/code/opn-support/notifications/opn-support-intake-canary.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now opn-support-intake-canary.timer
```

**Retired 2026-09-09:** `sms_inbound_poller.service` and `opn-support-mailbox-import.timer`/`.service` (both system scope). Inbound SMS replies and support mail now land on the case in support.opn.inc directly. The SMS AWS backend (account 864899860638, us-east-2: Twilio webhook → API Gateway `sms-notify-api` `0kb5uecrik` → Lambda `sms-notify-handler` → SQS `sms-notify-events`, IAM role `backup-lambda-role`) still exists but nothing local reads it; the retired scripts are under `../opn-support/legacy/`. Disable the units so they stop showing as failed:

```bash
sudo systemctl disable --now opn-support-mailbox-import.timer opn-support-mailbox-import.service sms_inbound_poller.service
sudo rm /etc/systemd/system/opn-support-mailbox-import.timer /etc/systemd/system/opn-support-mailbox-import.service /etc/systemd/system/sms_inbound_poller.service
sudo systemctl daemon-reload && sudo systemctl reset-failed
```

### slack-notify

**AWS backend (account 864899860638, us-east-2):** The slack-notify infrastructure — SQS queues and any Lambda components — runs in AWS account 864899860638. The local systemd service polls those queues and delivers desktop notifications.

**Shared poller credentials:** `slack-notify-poller` and `rfp_poller` read AWS credentials from `/etc/opn-pollers.env` (the retired `sms_inbound_poller` did too until 2026-09-09) (`root:fewill`, mode `0640`) via `EnvironmentFile=`. The credentials belong to the `opn-poller-sqs` IAM user, scoped to `ReceiveMessage`/`DeleteMessage`/`GetQueueAttributes` on the `slack-notify-events`, `sms-notify-events`, and `opn-rfp-events` queues and nothing else. A credential failure is fatal — each poller logs `CRITICAL` and exits rather than retrying, so the unit lands in `failed` state instead of looping silently.

**Poller health check** (`../slack-notify/monitoring/poller-healthcheck.sh`, installed at `/usr/local/bin/`): checks two failure shapes per poller (slack-notify and rfp; the sms poller was dropped from the list 2026-09-09) — unit not active, and unit active but its log has gone silent past two missed hourly heartbeats (`STALE_AFTER=7200`). Alerting is deliberately slow: a service must fail continuously for `FAIL_FOR` (1h) **and** across `MIN_CHECKS` (3) consecutive runs before one alert goes to `#ops-support` via `opn-support/notifications/notify.py`, then at most once per `REMIND_AFTER` (24h). Any healthy check silently resets the counter, so restarts and reboots produce nothing. Recovery is logged to syslog only — never announced. Every observation, including suppressed ones, is visible via `journalctl -t poller-healthcheck`. Alert state lives in `/var/lib/poller-healthcheck/<unit>`.

Because alerts route through `notify.py`, the same 1Password dependency noted under `grafana-logs` applies: if the desktop app is not running, Slack alerts fail and only the desktop notification and syslog entry remain.

### cancelmonitor

Deployed at `/opt/cancelmonitor` running as the `cancelmonitor` system user. Credentials loaded from `/etc/cancelmonitor/environment` (contains `OP_SERVICE_ACCOUNT_TOKEN`). Service file: `../cancelmonitor/deployment/cancelmonitor.service`. Not currently in `config/units.yaml` — add it there if it should be tracked by this dashboard.

### issr-non-nativ

**VPN dependency:** resolves `walletapi.bridge.opnfi.net` which is only reachable over the VPN. Boot-time failures with DNS resolution errors indicate the VPN was not yet connected.

### month-end

**1Password dependency:** `month-end-extract.service` resolves credentials via the 1Password desktop app. Boot-time failures with `reqwest` auth errors indicate the app was not yet open.

**Delivery to NABC:** `daily-pool-reconciliation-report.service` (nightly, 20:15 CT) and `weekly-rtp-funding-report.service` (Friday, 15:50 CT) drop their workbooks in `../sec-file-xfer`, which sends them over the bank's SFT (see that project's units above). A failed daily reconciliation means NABC gets no workbook that night.

**Credentials check:** `systemctl --user start month-end-check-credentials.service`, then `journalctl --user -u month-end-check-credentials.service -n 25 -o cat`. It's read-only and runs in the report services' environment; good to run after a reboot and on Friday before the weekly RTP funding report, alongside `sec-file-xfer-check.service`.

### grafana-logs

Credentials loaded from `.env` in the repo root (contains `OP_SERVICE_ACCOUNT_TOKEN`). Loki credentials resolved from 1Password at startup.

#### Install / re-install

```bash
cp /home/fewill/code/grafana-logs/grafana-logs-monitor.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now grafana-logs-monitor.service
systemctl --user status grafana-logs-monitor.service
```

### analyzerouting

**VPN dependency:** this service requires the `bradley-wilkes-2024` OpenVPN connection to be active. The connection is set to autoconnect (`connection.autoconnect yes`) and the service unit includes a 60-second pre-check that waits for the VPN before proceeding. If the VPN is not up within 60 seconds, the service fails cleanly.

**1Password dependency:** credentials are resolved via the 1Password desktop app (used by both the main sync script and `opn-support/notifications/notify.py` on failure). The desktop app must be running; boot-time failures with `reqwest` auth errors indicate it was not yet open.

### onboard

**Temporary — remove after the NABC demo.** Builds up multi-day pool-ledger and transaction history ahead of an NABC demo (week of 2026-07-25). Reduced from 3x/day to 1x/day on 2026-07-29. Sized to stay comfortably under the account's $250K/day `deposit_from_wallet` limit (~$22.5K/day expected at 1 run × 9 tx × ~$2,500 avg) — no longer expected to hit the limit at this cadence. Logs to `../onboard/local-notes/nabc_demo_buildup.log`. Credentials are plaintext Basic-Auth app creds embedded in the script (not `op://` — this job runs unattended and doesn't resolve 1Password refs), which is why the script lives in the gitignored `local-notes/` directory rather than the repo proper.

#### Install / re-install

```bash
cp /home/fewill/code/onboard/local-notes/systemd/nabc-demo-buildup.service ~/.config/systemd/user/
cp /home/fewill/code/onboard/local-notes/systemd/nabc-demo-buildup.timer   ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now nabc-demo-buildup.timer
systemctl --user status nabc-demo-buildup.timer
```

#### Manual run

```bash
../onboard/local-notes/run_nabc_demo_buildup.sh
```

Triggers one buildup run immediately (outside the schedule) and tails its log until it finishes.

#### Removal (after the demo)

```bash
systemctl --user disable --now nabc-demo-buildup.timer
rm ~/.config/systemd/user/nabc-demo-buildup.timer ~/.config/systemd/user/nabc-demo-buildup.service
systemctl --user daemon-reload
```

### webhook

#### Install / re-install

```bash
cp /home/fewill/code/webhook/deploy/webhook.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now webhook.service
systemctl --user status webhook.service
```

### sec-file-xfer

`sec-file-xfer-queue.timer`/`.service` (user scope, every 15 minutes) runs `xfer.py process-queue --all` in `../sec-file-xfer`. Each file dropped in `outbox/<service>/` that has sat unchanged for 60s goes out as its own MOVEit package to the recipients in that service's `queue:` section of `config/<service>/service.yml` (today: `nabankco` → Sarah Cain, cc Todd Lovaas), or to whatever a `<file>.yml` sidecar dropped beside it says. Sent files (and sidecars) move to `sent/<service>/<timestamp>_<package id>/`; a failed file stays queued for the next run and the service exits 1, so it shows FAILED here. Failures also post to #ops-support through `../opn-support/notifications/notify.py` (needs `../opn-support/.env` `OP_SERVICE_ACCOUNT_TOKEN`), once per failing file with a daily reminder and a recovery line. A file (or service) that fails 3 runs in a row also opens a proactive support.opn.inc case owned by `nabc` through `../opn-support/scripts/support_mcp.py` (same 1Password service-account token as the drop watcher); recovery adds a note and a person closes the case. Alert/case state in `../sec-file-xfer/state/alerts.json`. An empty queue doesn't log in. Credentials are plaintext `config/<service>/credentials.yml` (git-ignored); no VPN or 1Password needed. MFA can't be answered under systemd, so an account that starts requiring it fails with a clear error. Log: `../sec-file-xfer/log/xfer.log`; journal: `journalctl --user -u sec-file-xfer-queue.service`.

**Go-live:** the timer has been enabled since 2026-10-07, after the first real send to NABANKCO (package 384593521) succeeded. Files dropped without a sidecar go to Todd Lovaas with Sarah Cain cc'd.

#### Install / re-install

```bash
cp ~/code/sec-file-xfer/systemd/sec-file-xfer-queue.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now sec-file-xfer-queue.timer
systemctl --user list-timers sec-file-xfer-queue.timer
```

### local-host

This repo's own dashboard service. See [Install / re-install the web dashboard](#install--re-install-the-web-dashboard) above. Runs on 127.0.0.1:8099 via waitress (not Flask's dev server — every request does blocking `systemctl`/`journalctl` calls across 30+ units).

## Machine configuration

### VPN autoconnect (`/etc/NetworkManager/dispatcher.d/99-vpn-autoconnect`)

A NetworkManager dispatcher script that brings up the `bradley-wilkes-2024` OpenVPN connection whenever a network interface connects. This ensures the VPN is available at boot before VPN-dependent services (`issr-non-nativ`, `analyzerouting-sync`) run.

**Why it exists:** NM's built-in `connection.autoconnect yes` has a race condition at boot — the VPN sometimes comes up 3+ minutes late if the `ifstate` file isn't ready when NM first tries. The dispatcher script fires on every interface `up` event and retries cleanly.

**To reinstall after a fresh OS install:**

```bash
sudo tee /etc/NetworkManager/dispatcher.d/99-vpn-autoconnect << 'EOF'
#!/bin/bash
INTERFACE="$1"
ACTION="$2"
VPN="bradley-wilkes-2024"

[[ "$ACTION" != "up" ]] && exit 0
[[ "$INTERFACE" == tun* ]] && exit 0

if nmcli con show --active | grep -q "$VPN"; then
    exit 0
fi

nmcli con up "$VPN" &
EOF
sudo chmod 755 /etc/NetworkManager/dispatcher.d/99-vpn-autoconnect
```

### 1Password autostart (`~/.config/autostart/1password.desktop`)

An XDG autostart entry that launches 1Password silently at login. The app starts in the system tray without opening the main window; the SSH agent comes up immediately and prompts for unlock when first needed (git signing, service credentials).

**Why it exists:** `analyzerouting-sync`, `month-end-extract`, and git commit signing all depend on the 1Password SSH agent. Without autostart, a reboot leaves the agent unavailable until the app is opened manually.

**To reinstall after a fresh OS install:**

```bash
cat > ~/.config/autostart/1password.desktop << 'EOF'
[Desktop Entry]
Name=1Password
Exec=/opt/1Password/1password --silent %U
Terminal=false
Type=Application
Icon=1password
StartupWMClass=1Password
Comment=Start 1Password at login (tray, no window)
EOF
```

### Dashboard hostname (`/etc/hosts`)

A `/etc/hosts` entry mapping `local-host.lan` to `127.0.0.1`, so the web dashboard is reachable at `http://local-host.lan:8099` instead of `http://127.0.0.1:8099`. A hosts entry maps a hostname to an IP only — it doesn't remove the need for the `:8099` port.

**Why it exists:** easier to remember and type than a bare loopback IP.

**To reinstall after a fresh OS install:**

```bash
echo "127.0.0.1 local-host.lan" | sudo tee -a /etc/hosts
```
