# SOC Attack Simulator ("Checker") (NX220)

A Bash-based attack simulator built to give SOC/detection teams realistic traffic to practice identifying — SYN floods, SSH brute-force attempts, and port scans — run in a controlled lab, with every action logged.

## What it does

1. Verifies required tools (`nmap`, `hping3`, `hydra`) are installed before running.
2. Discovers live hosts on the local subnet (`nmap -sn`).
3. Presents a menu of attack types:
   - **SYN flood** — sends a bounded burst (10,000 packets) of SYN packets at the target to simulate a flood pattern a SOC would need to flag.
   - **SSH brute-force** — attempts to guess SSH credentials using `hydra` and a wordlist.
   - **Port scan** — standard `nmap` scan of the target.
   - **Random** — picks one of the above automatically.
4. Lets you pick a specific target or a random one from the discovered hosts.
5. Logs every attack (type, target, timestamp) to `/var/log/checker.log`.

## Lab setup

Two Linux VMs on an isolated NAT segment with no internet access:
- **Attacker machine:** runs the script.
- **Target machine:** exposes SSH and SMB, deliberately configured to be scanned/attacked.

## Results from testing

- Port scan against the target found 3 open ports: 22 (SSH), 139 (NetBIOS), 445 (SMB).
- SSH brute-force via `hydra` ran as expected and failed against the target's lockout/connection handling — this was the expected outcome, since the goal was to exercise detection, not to achieve access.
- Every run was recorded to the log file with timestamp, attack type, and target.

## Challenges and fixes

- Script initially broke because a wordlist path (`rockyou.txt`) wasn't where expected — added manual checks and clearer error handling.
- Added fallback to a random target when no IP was entered.
- `hping3` ran unbounded on the first attempt — capped it at 10,000 packets.
- Verified logging behavior by repeatedly inspecting the log file during development.

## Tools used

`bash`, `nmap`, `hping3`, `hydra`

## What I learned

- Writing a Bash script that handles user input robustly, including missing/invalid input, without crashing.
- How basic SOC-relevant attack patterns (flood, brute-force, scan) look from the generating side, which helps in recognizing them from the detecting side.
- Structuring attack logic into reusable functions with consistent logging.

## Disclaimer

Built and run entirely inside an isolated lab network as part of a cybersecurity degree project. Never run against systems outside machines I controlled.
