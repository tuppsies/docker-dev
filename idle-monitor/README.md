# idle-monitor

Automatically shuts down an EC2 development instance when it hasn't actually
been used for a while, so it stops costing money overnight.

Built for a box whose only job is to be SSH'd into — from VS Code Remote, from
Claude Code running on a laptop, or from a plain terminal.

---

## The problem this solves

The obvious way to detect an idle dev box is to ask "is anyone connected over
SSH?", roughly:

```bash
netstat | grep ssh | grep ESTABLISHED
```

This works fine if you only ever use one interactive terminal. It falls apart
as soon as modern tooling is involved, because all of the following hold a TCP
connection open indefinitely with nobody at the keyboard:

- **VS Code Remote-SSH** — the server component sends periodic heartbeats and
  keeps file watchers alive.
- **Claude Code / other agent tooling** — opens SSH channels that persist
  between commands.
- **`ControlMaster` / `ControlPersist`** — ssh's connection multiplexing keeps
  a master socket alive after you've logged out.
- **`ServerAliveInterval` and TCP keepalives** — deliberately designed to stop
  connections from dropping.

Connection liveness is simply not the same thing as usage. The machine happily
runs all night with three "active" sessions and zero human input.

## The approach

Stop asking _"is a connection open?"_ and start asking _"has anything actually
happened?"_

Every 5 minutes, the script samples several independent signals. If **any** of
them fire, it stamps a `last-active` timestamp. Once the gap between now and
`last-active` exceeds the limit (default 30 minutes), it powers off.

| Signal                                           | What it catches                                                            | How it's measured                  |
| ------------------------------------------------ | -------------------------------------------------------------------------- | ---------------------------------- |
| Bytes **received** on port 22 since the last run | Keystrokes, file saves, agent commands, VS Code syncs                      | Per-socket counters from `ss -tin` |
| A new SSH connection appeared                    | You just reconnected                                                       | Connection count from `ss -tn`     |
| Non-idle CPU above a threshold                   | Builds, tests, `tsc`, deploys                                              | Delta on `/proc/stat`              |
| A pty was read from or written to recently       | Classic interactive shell use                                              | `atime`/`mtime` on `/dev/pts/*`    |
| A named long-running job is present              | `terraform apply` or `sst deploy` sitting at 0% CPU waiting on the network | `pgrep -f` against a pattern       |
| A manual lock file with a future deadline        | "I know this looks idle, leave it alone"                                   | The `keep-awake` command           |

The byte counter is the closest practical equivalent to "detect keystrokes"
without doing anything invasive. An idle SSH keepalive is around 100 bytes; a
person typing, saving files, or an agent running commands generates orders of
magnitude more.

### Why a rolling timestamp

The original script used a two-strike marker file: create a marker on the first
idle check, shut down if still idle on the second. That couples the timeout to
the cron interval — the real timeout is somewhere between one and two intervals,
depending on where in the cycle you stopped working.

This version records an actual timestamp instead. "30 minutes" means 30 minutes
regardless of how often the check runs, so you can drop the timer to 2 minutes
for tighter granularity without changing the behaviour.

### Why state lives in `/run`

`/run` is a `tmpfs` — memory pretending to be a folder. Everything in it
disappears on reboot.

That's deliberate. If the timestamp survived a shutdown, a machine started after
three days off would immediately conclude it had been idle for three days and
shut itself straight back down. Wiping state on boot gives a free grace period
of one full `IDLE_LIMIT_MIN` after every start, with no special-casing.

### Shutting down politely

Rather than pulling the plug, the script schedules `shutdown -h +2`. That
broadcasts a message to every open terminal and gives you two minutes to cancel:

```bash
sudo shutdown -c
```

If activity resumes on its own before the deadline, the next run cancels the
pending shutdown for you.

---

## What's in the box

| File                    | Installs to                   | Purpose                                      |
| ----------------------- | ----------------------------- | -------------------------------------------- |
| `idle-monitor`          | `/usr/local/bin/idle-monitor` | The script that does the work                |
| `keep-awake`            | `/usr/local/bin/keep-awake`   | Command you run by hand to suppress shutdown |
| `idle-monitor.service`  | `/etc/systemd/system/`        | Tells systemd **what** to run                |
| `idle-monitor.timer`    | `/etc/systemd/system/`        | Tells systemd **when** to run it             |
| `idle-monitor.defaults` | `/etc/default/idle-monitor`   | Your settings — note the rename              |

How they fit together:

```
timer  (fires every 5 minutes)
  └─> service  (run this program)
        ├─ reads /etc/default/idle-monitor    <- your settings
        └─> /usr/local/bin/idle-monitor       <- does the work
              └─ reads/writes /run/idle-monitor/   <- scratch state

/usr/local/bin/keep-awake   (run by you, manually)
  └─ writes /run/idle-monitor/keep-awake
```

The `.timer` and `.service` are paired automatically by systemd because they
share a name. The settings file is **not** — the service refers to it by
literal path, which is why the filename has to be exactly right.

---

## Before you install

**Check the instance stops rather than terminates.** If shutdown behaviour is
set to `terminate`, this script will delete your dev box:

```bash
aws ec2 describe-instance-attribute \
  --instance-id i-xxxxxxxxxxxx \
  --attribute instanceInitiatedShutdownBehavior
```

You want `"Value": "stop"`. That's the default for EBS-backed instances, but
confirm it. To change it:

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-xxxxxxxxxxxx \
  --instance-initiated-shutdown-behavior stop
```

**Disable any existing shutdown cron job**, or the two will fight. Comment out
or delete the old entry in `/etc/crontab`.

## Installation

Copy the five files onto the instance, then:

```bash
# 1. The two commands. `install` copies and sets permissions in one step;
#    -m 0755 marks them executable. (Plain `cp` leaves them unrunnable.)
sudo install -m 0755 idle-monitor keep-awake /usr/local/bin/

# 2. The systemd units.
sudo cp idle-monitor.service idle-monitor.timer /etc/systemd/system/

# 3. The settings file — note it is RENAMED, dropping the .defaults extension.
sudo cp idle-monitor.defaults /etc/default/idle-monitor

# 4. Start it.
sudo systemctl daemon-reload
sudo systemctl enable --now idle-monitor.timer
```

Verify:

```bash
ls -l /etc/default/idle-monitor      # must exist, or settings are silently ignored
systemctl status idle-monitor.timer  # should say "active (waiting)"
systemctl list-timers idle-monitor   # shows last run and next run
journalctl -u idle-monitor -f        # live log
```

> The service file references the settings file as
> `EnvironmentFile=-/etc/default/idle-monitor`. The `-` prefix means "optional,
> carry on if missing" — so a wrong filename produces **no error**. The service
> starts happily and ignores every setting you wrote, including `DRY_RUN`.
> Always confirm with `ls -l`.

## Reading the logs

The script prints to standard output, which systemd captures into the journal.

```bash
journalctl -u idle-monitor                  # since the last boot
journalctl -u idle-monitor --since today
journalctl -u idle-monitor --since "3 days ago"
journalctl -u idle-monitor -r | head -50    # newest first
journalctl -u idle-monitor -f               # live tail
journalctl --list-boots                     # one line per start = one shutdown cycle
```

It opens in a pager: arrows or space to scroll, `q` to quit. Add `--no-pager`
to dump straight to the terminal.

> `--since` is parsed by systemd, not by `date`, and is stricter than you might
> expect. It accepts `today`, `yesterday`, `now`, dates (`2026-08-07`), dates
> with times (`"2026-08-07 18:00"`), and relative offsets (`"-2h"`,
> `"3 days ago"`). It rejects weekday names — `"last friday"` is an error.

Two things to check before relying on the history:

- **Persistence.** If `/var/log/journal` does not exist, the journal lives in
  memory and is wiped on every boot — which on this machine means every idle
  shutdown. Create it with `sudo mkdir -p /var/log/journal &&
sudo systemd-tmpfiles --create --prefix /var/log/journal &&
sudo systemctl restart systemd-journald`.
- **Timezone.** Timestamps use the _instance's_ timezone, which on a stock
  Ubuntu AMI is UTC. Check with `timedatectl`; set it with
  `sudo timedatectl set-timezone Australia/Sydney` if you'd rather correlate
  against your own clock.

### What a log line means

Every run prints one line, split into two halves by the `--`. The left half is
**measurements**, always printed. The right half is the **verdict** — only the
signals that actually crossed their threshold.

```
ACTIVE  rx=344308B cpu=6% conns=2 pty_age=300s -- ssh-rx=344308B tty-active=300s long-running-job
IDLE    rx=2140B cpu=1% conns=4 pty_age=3600s -- idle for 15m/30m
```

Left of the `--`:

| Field             | Meaning                                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ACTIVE` / `IDLE` | The overall decision. `ACTIVE` means something counted as usage, so the `last-active` timestamp was reset. `IDLE` means nothing did, and the countdown is running. |
| `rx=`             | SSH bytes **received** (client → box) since the previous run, i.e. over the last 5 minutes. Your keystrokes, file saves, agent commands.                           |
| `cpu=`            | Average non-idle CPU across all cores over that same window.                                                                                                       |
| `conns=`          | Established inbound SSH connections **right now**. A snapshot, not a change — typically one per VS Code window plus one per agent session.                         |
| `pty_age=`        | Seconds since the most recently-touched terminal device was read from or written to. Lower means more recent. `-1` means no terminals are open at all.             |

Right of the `--`, on an `ACTIVE` line, are the reasons — any subset of:

| Reason                    | Fired because                                   |
| ------------------------- | ----------------------------------------------- |
| `ssh-rx=<n>B`             | Bytes received exceeded `RX_THRESHOLD_BYTES`    |
| `new-ssh-connection`      | The connection count went up since the last run |
| `cpu=<n>%`                | CPU exceeded `CPU_THRESHOLD_PCT`                |
| `tty-active=<n>s`         | A terminal was touched within `PTY_GRACE_SEC`   |
| `long-running-job`        | A process matched `BUSY_PROCESS_REGEX`          |
| `keep-awake-until=<time>` | A manual lock is in force                       |

On an `IDLE` line, the right half is instead the countdown: `idle for 15m/30m`.

The key trick when reading these is to compare the halves. In the example
above, `cpu=6%` appears on the left but has no counterpart on the right — it was
measured, but 6% is under the 8% threshold, so it did not contribute. A value on
the left with nothing matching it on the right means "measured, didn't count."

### Two patterns worth investigating

**A `pty_age` that exactly equals your timer interval**, run after run, is
suspicious. It suggests something touches a terminal on a fixed cycle — a
monitoring agent, a shell redrawing a prompt, a program printing periodic
output — rather than a person. If `grep tty-active` shows the same value
repeatedly overnight, that one signal is holding the box awake by itself.

**`long-running-job` firing when you aren't working.** The default pattern
includes `apt-get` and `unattended-upgr`, and Ubuntu runs unattended-upgrades on
its own schedule, potentially at 3am. To see what actually matched:

```bash
pgrep -af 'terraform|pulumi|cdk deploy|sst |serverless deploy|ansible-playbook|packer|docker build|apt-get|unattended-upgr|rsync'
```

If it's system updates rather than your work, remove `apt-get|unattended-upgr`
from `BUSY_PROCESS_REGEX`.

## Calibrate before you trust it

The thresholds shipped here are educated guesses. Your VS Code server's
background chatter is not the same as anyone else's.

Leave `DRY_RUN=1` uncommented in `/etc/default/idle-monitor` for the first day
or two. In that mode the script logs exactly what it would have done but never
powers anything off.

What you're looking for is the gap between **idle** and **in use**. Leave a VS
Code window connected overnight and note the `rx` values; then check them while
you're actually typing. Set `RX_THRESHOLD_BYTES` comfortably above the idle
noise floor.

Once the log matches your intuition about when you were and weren't working,
comment out `DRY_RUN`.

## Settings

All optional — edit `/etc/default/idle-monitor`. Anything left commented out
falls back to the default written into the script.

**No restart or reboot is needed.** The service is a `oneshot`: systemd starts
it fresh on every timer tick and re-reads the settings file each time, so the
next run (within 5 minutes) already has your new values. To test a change
immediately instead of waiting, run `sudo systemctl start idle-monitor.service`
— but note that's a real check, and will schedule a shutdown if the box is
genuinely past its limit and `DRY_RUN` is off.

Syntax matters, because systemd parses this file rather than running it as a
shell script:

```bash
IDLE_LIMIT_MIN=45          # correct
IDLE_LIMIT_MIN = 45        # broken — no spaces around =
export IDLE_LIMIT_MIN=45   # broken — no `export`
```

A misspelled variable name fails silently: the script just uses its built-in
default. Confirm a change took effect by watching the log — a new
`IDLE_LIMIT_MIN` shows up in the `IDLE` lines as `idle for 15m/45m`.

| Setting              | Default    | Meaning                                                |
| -------------------- | ---------- | ------------------------------------------------------ |
| `IDLE_LIMIT_MIN`     | `30`       | Minutes of no activity before shutting down            |
| `RX_THRESHOLD_BYTES` | `32768`    | SSH bytes received per run that count as usage         |
| `CPU_THRESHOLD_PCT`  | `8`        | Non-idle CPU percentage that counts as busy            |
| `PTY_GRACE_SEC`      | `600`      | How recently a terminal must have been touched         |
| `SHUTDOWN_DELAY_MIN` | `2`        | Warning window before poweroff                         |
| `DRY_RUN`            | `0`        | Set to `1` to log decisions without ever shutting down |
| `BUSY_PROCESS_REGEX` | see script | Process names that always count as activity            |

Editing the **unit files** is the one case that does need a reload, because
systemd caches those. To change the check frequency, edit `OnUnitActiveSec` in
`/etc/systemd/system/idle-monitor.timer`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart idle-monitor.timer
```

## Keeping it awake on purpose

Some work genuinely looks idle: a long CI wait, a Terraform apply you detached
from, an overnight batch job.

```bash
keep-awake        # 120 minutes (default)
keep-awake 480    # 8 hours
keep-awake 0      # clear the lock now
```

The lock lives in `/run`, so it also clears on reboot.

## Making restarts painless

Aggressive idle timeouts are only comfortable if starting back up is
frictionless. A `ProxyCommand` in your **laptop's** `~/.ssh/config` handles it
automatically — VS Code and Claude Code both shell out to `ssh`, so both benefit:

```
Host devbox
  User ubuntu
  ProxyCommand sh -c "aws ec2 start-instances --instance-ids i-xxxxxxxxxxxx >/dev/null; \
    aws ec2 wait instance-running --instance-ids i-xxxxxxxxxxxx; \
    aws ssm start-session --target i-xxxxxxxxxxxx \
      --document-name AWS-StartSSHSession --parameters portNumber=%p"
```

Routing through SSM Session Manager sidesteps the public IP changing after every
stop/start, and means port 22 need not be open to the internet. It requires the
SSM agent on the instance (preinstalled on Ubuntu AMIs), an instance profile
including `AmazonSSMManagedInstanceCore`, and the Session Manager plugin on your
laptop.

The first connection after a stop takes roughly 40 seconds. VS Code generally
retries through it; Claude Code may need a second attempt. With this in place,
dropping `IDLE_LIMIT_MIN` to 15 becomes reasonable.

## Troubleshooting

**It shut down while I was working.**
Check the log for the run before the shutdown: `journalctl -u idle-monitor
--since '1 hour ago'`. The `rx=` and `cpu=` values tell you which signals were
too high a bar. Usually the fix is lowering `RX_THRESHOLD_BYTES`.

**It never shuts down.**
Look for `ACTIVE` lines with nobody at the machine and see which reason is
firing. A persistently high `rx` means your VS Code server is chattier than the
threshold — raise it. A `long-running-job` reason means something matched
`BUSY_PROCESS_REGEX`; check with `pgrep -af 'terraform|sst |docker build'`.

**My settings are being ignored.**
Almost always the filename. Run `ls -l /etc/default/idle-monitor`.

**Nothing is running at all.**
`systemctl status idle-monitor.timer`. If it's inactive,
`sudo systemctl enable --now idle-monitor.timer`.

## Uninstalling

```bash
sudo systemctl disable --now idle-monitor.timer
sudo rm /etc/systemd/system/idle-monitor.{service,timer}
sudo rm /etc/default/idle-monitor
sudo rm /usr/local/bin/{idle-monitor,keep-awake}
sudo systemctl daemon-reload
```
