<p align="center"><img src="assets/banner.svg" alt="Firewall: Default Deny, One Rule at a Time" width="100%"></p>

| | |
|-|-|
| **Time** | 60 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL or OrbStack machine) with sudo |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=f0c1653d" width="300" alt="Five open doors on a server, four closed by a firewall"></p>

```text
#security                                                     Friday 16:30
Security : we scanned the Clippy server from the internet. Result attached.
           Five open doors: web (fine), an admin shell, PostgreSQL,
           the Redis cache, and a metrics endpoint.
Security : Explain. Fix. Today.
You      : Only one of those should be public, right?
Security : Only one of those should be public.
You      : There is no firewall on this machine at all.
Security : ...
```

You will fix it with `ufw`, from the inside, while watching the result from the outside, because a firewall rule you have not tested from the attacker's side is only a hope.

> [!IMPORTANT]
> **Your mission**
> - Scan the server like an attacker and see what is exposed
> - Build a policy: **default deny**, then open only what each audience needs
> - Learn what happens to a session that was open **before** the firewall came up
> - Prove the policy from two places: the internet and the office

**Time:** 60 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo`. The lab builds two small virtual networks on your machine; `sudo ./teardown.sh` removes them.

> [!NOTE]
> **New to firewalls?** Read "Before you start". Every part shows the commands and what they print. The one command you write yourself, the office rule, has a worked example.

> [!WARNING]
> **Warning** This lab turns on a real firewall with the default *deny incoming* on the machine where you run it. Run it on your own Ubuntu (WSL, OrbStack or a local virtual machine). **Do not run it on a remote or cloud server over SSH**: the firewall will block every new SSH connection and you can lock yourself out. If you must, allow your SSH port on the network card first (`sudo ufw allow in on <your network interface> to any port 22 proto tcp`) **before** you enable the firewall in Part 2.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: ports and a firewall

A server runs several programs, each waiting for connections on a numbered **port**: the web on 8080, the database on 5432, and so on. A port that answers is **open**. Every open port is a door; an attacker's first move is to knock on all of them (a **port scan**).

A **firewall** decides which knocks get through, by rules like "port 8080 from anywhere: allow" and "everything else: deny". On Ubuntu the friendly firewall tool is **`ufw`** ("uncomplicated firewall"). The most important setting is the **default**: with *deny incoming*, everything you did not explicitly allow is blocked. ufw is a **stateful** firewall: it remembers connections that are already open, and judges only **new** ones against the rules.

| ufw command | What it does |
|-------------|--------------|
| `sudo ufw status verbose` | is it on, what are the defaults, which rules |
| `sudo ufw default deny incoming` | block every incoming connection unless a rule allows it |
| `sudo ufw allow 8080/tcp` | allow port 8080 from anywhere |
| `sudo ufw allow from 10.78.0.2 to any port 2200 proto tcp` | allow port 2200 only from one address |
| `sudo ufw show added` | the rules you added, **before** the firewall is on |
| `sudo ufw --force enable` | switch it on (without the "are you sure?" question) |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository, clone your fork, go into its folder and run the setup:

```bash
cd devops-lab-ufw-the-outsider
sudo ./setup.sh
```

It ends with:

```text
Network ready. Server = 10.77.0.1 / 10.78.0.1. outsider = 10.77.0.2, office = 10.78.0.2
Try:  sudo ./scan.sh outsider
```

You now have three "places": **this machine** is the server (`10.77.0.1` and `10.78.0.1`), `outsider` (`10.77.0.2`) plays the open internet, and `office` (`10.78.0.2`) plays your trusted office. The script `scan.sh` knocks on the server's ports from one of the two places.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: be the attacker

<p align="center"><img src="assets/gifs/recon.gif?v=2629c80c" width="640" alt="Terminal recording: the port scan from outside and from the office finds ports 2200, 5432, 6379, 8080 and 9100 open"></p>

**Step 1. Scan from the internet:**

```bash
sudo ./scan.sh outsider
```

```text
Scanning 10.77.0.1 from 'outsider' ...
  80/tcp  closed or filtered
  443/tcp  closed or filtered
  2200/tcp  OPEN
  5432/tcp  OPEN
  6379/tcp  OPEN
  8080/tcp  OPEN
  9100/tcp  OPEN
```

Five open doors, to anyone on the internet, including the database (5432) and the cache (6379).

**Step 2. Scan from the office** (`sudo ./scan.sh office`). Is the result the same?

**Step 3. See what listens, and where:**

```bash
sudo ss -ltnp
```

The fourth column shows `0.0.0.0:5432`, `0.0.0.0:8080` and so on: `0.0.0.0` means "on every network card", so from everywhere.

**Step 4. Is the firewall on?** `sudo ufw status verbose` says `Status: inactive`.

Now answer:

1. For each open port decide: **who should be able to reach it?** Fill a table: port, service, public / office only / nobody.
2. Why is a firewall still useful if a service listens only on `127.0.0.1` (this machine only), and why is it not enough if it listens on `0.0.0.0`?

> [!NOTE]
> **Predict** Which ports do you expect to be open from the outsider once you are done? Write them down; you will check in Part 3.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - The policy

| Port | Service | Who may connect |
|------|---------|-----------------|
| 8080 | web | everyone |
| 2200 | admin shell | the office only (`10.78.0.2`) |
| 9100 | metrics | the office only |
| 5432 | PostgreSQL | nobody from outside (the app is on this machine) |
| 6379 | Redis | nobody from outside |

Before you touch the firewall, open an admin session from the office (it plays you, logged in to the server):

```bash
sudo ./session.sh start
sudo ./session.sh status
```

It says `Session: ALIVE (connection still established)`.

> [!NOTE]
> **Predict** You are about to turn on a firewall whose default is *deny incoming* **without** any rule for port 2200. What happens to the session that is already open? What happens if the office tries to open a *new* one? Write your two answers.

Now build it **in this order** (the order is the point):

**1. The defaults:**

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**2. The rules.** The web is for everyone:

```bash
sudo ufw allow 8080/tcp
```

The admin shell is for the office only. This is the form of a rule limited to one address:

```bash
sudo ufw allow from 10.78.0.2 to any port 2200 proto tcp
```

Write the rule for the **metrics** port (9100) yourself, the same way. The database and Redis need **no** rule: the default already denies them.

**3. Look before you leap.** The firewall is still off; check what you are about to switch on:

```bash
sudo ufw show added
```

```text
Added user rules (see 'ufw status' for running firewall):
ufw allow 8080/tcp
ufw allow from 10.78.0.2 to any port 2200 proto tcp
ufw allow from 10.78.0.2 to any port 9100 proto tcp
```

**4. Switch it on:**

```bash
sudo ufw --force enable
```

It says `Firewall is active and enabled on system startup`. Now check the session, then try opening a new one:

```bash
sudo ./session.sh status
sudo ./session.sh start
sudo ./session.sh status
```

Compare with your prediction.

> [!WARNING]
> **Break it** What would have happened on a **cloud server** if you had enabled the firewall first and then typed the rule for your own SSH port? Describe the recovery options on AWS when you lock yourself out.

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `ERROR: Wrong number of arguments` or `Bad port` | a typo in the rule | compare it with the example, word by word |
> | a rule you did not want | | `sudo ufw status numbered`, then `sudo ufw delete NUMBER` |
> | you want to start the firewall part over | | `sudo ufw --force reset` (removes every rule and switches ufw off), then Part 2 again |
> | `Cannot find device "vh-out"` or the scans fail | the lab network is gone (for example after a restart) | `sudo ./setup.sh` again |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Prove it from the outside

<p align="center"><img src="assets/gifs/verify.gif?v=618f6c33" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 15 of 15"></p>

```bash
sudo ./scan.sh outsider
sudo ./scan.sh office
```

From the outsider, only `8080/tcp  OPEN` should be left. From the office, `2200`, `8080` and `9100`. Compare with your Part 1 scan, line by line, and with your prediction.

Does the database still work for the app **on this machine**? Local traffic is always allowed by ufw. Test it (this opens a connection to port 5432 on this machine and prints `reachable` if it works):

```bash
bash -c 'exec 3<>/dev/tcp/127.0.0.1/5432 && echo reachable'
```

Save your rules for the record. `tee` shows them **and** writes them into `ufw-rules.txt`, replacing the placeholder in this repo:

```bash
sudo ufw status numbered | tee ufw-rules.txt
```

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Verify

```bash
sudo ./verify.sh
```

It scans from both places and checks the firewall settings and your `ufw-rules.txt`. Each line starts with `PASS` or `FAIL`, grouped by place, for example `FAIL  cannot reach the metrics on 9100` under the outsider section. Keep going until it ends with **ALL CHECKS PASSED (15/15)**.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **Rate-limit the admin port.** `sudo ufw limit from 10.78.0.2 to any port 2200 proto tcp`. What does it do after six connections in thirty seconds?
- **Logging.** `sudo ufw logging on`, then scan again and read `/var/log/ufw.log`. What does a blocked packet look like?
- **From ufw to AWS.** Write the same policy as a Security Group: what are the inbound rules? Why does a Security Group not need a "deny" rule?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=0022b9f9" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 7 of 7"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It disables and resets `ufw`, removes both virtual networks and stops the lab services.

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `ufw-rules.txt`: the output of `sudo ufw status numbered` for your final rules, committed to the repo

**Questions to answer**

1. Paste the port scan from the outsider before and after. Which ports were exposed that should never have been?
2. Why is "default deny incoming" a better starting point than "allow everything and block the bad ports"?
3. You enabled the firewall while a connection from the office was open. Did it survive? Could the office open a *new* connection? Explain using the idea of connection state.
4. Why does the order of `ufw allow` and `ufw enable` matter on a remote server? What would a lockout cost on a cloud VM?
5. Where would these rules live in AWS instead of ufw? Name the equivalent object and one difference.
6. Paste the output of `sudo ./verify.sh`. It must end with **ALL CHECKS PASSED**.
7. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
