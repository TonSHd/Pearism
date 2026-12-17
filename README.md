# Pearism

Pearism mines PearlHash on NVIDIA Blackwell GPUs with compute capability 12.0. Install a compatible NVIDIA driver, then extract the Linux release package [Release builds](.github/workflows/release-builds.yml)
**Pearism is NVIDIA only**

![Pearism terminal dashboard with mining stats. a share log, and Mochi! in the top-right corner](PearismUse.png)

## Start mining

```sh
./pearism --pool stratum+ssl://sg.pearl.herominers.com:1200 --wallet PRL_ADDRESS
```
For Kryptex
```sh
./pearism --pool stratum+ssl://prl.kryptex.network:8048 --wallet PRL_ADDRESS --worker Rig01
```
On Kryptex account
```
./pearism --pool stratum+ssl://prl.kryptex.network:8048 --wallet YOUR_KRYPTEX_USERNAME --worker Rig01
```

FLAGS:
- "--devices 0,2" This will choose a specific cards to mine!
- "--worker WORKERNAME" This will give name to your gpu worker(Sometimes it doesn't work)
- "--difficulty {diff}" For example: --difficulty 4194304 will set the difficulty to 4194304 **(For Kryptex)**

KNOWN PROBLEM:
--worker might not work when mining on Kryptex account but gladly Kryptex defaults the worker name to "worker" so it still works

## Known Supported Pool
| Pool | Supported? |
| --- | --- |
| Kryptex | Yes! |
| Herominers | Yes! |
| pearlhash.io | Yes! |


Pearism's developer fee is **0.5%** including when you connect through a local pool or proxy. Pearism schedules 36 seconds every 120 minutes with a randomized first slice. Your pool stays connected while the fee pool is active!

## HiveOS

Use the `pearism-hiveos` build artifact or run `scripts/package-hiveos.sh` after building on Ubuntu 20.04 and collecting the license bundle. Host the installer archive as `pearism-<version>.tar.gz` at a direct URL your rig can download. HiveOS uses that filename to identify the miner. [Release workflow](.github/workflows/release-builds.yml) · [HiveOS custom miner integration](https://github.com/minershive/hiveos-linux/blob/master/hive/miners/custom/README.md)

1. In **Wallets**, add a `PRL` wallet with your Pearl payout address.
2. In **Flight Sheets**, set **Coin** to `PRL`, choose that wallet, set **Pool** to **Configure in miner**, and select **Custom** under **Miner**.
3. Open **Setup Miner Config** and enter the settings below. [HiveOS setup guide](https://hiveon.com/knowledge-base/ASIC-Hub/start_custom_miner/)

| Field | Value |
| --- | --- |
| Miner name | `pearism` |
| Installation URL | Direct download URL ending in `pearism-<version>.tar.gz` |
| Hash algorithm | `pearlhash`. If it is unavailable in the dropdown, leave the field blank. Pearism uses PearlHash by default. |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Your Pearl pool URL, for example `stratum+ssl://sg.pearl.herominers.com:1200` for HeroMiners Singapore. [HeroMiners pool guide](https://pearl.herominers.com/how-to-mine-pearl-prl/) |
| Pass | Leave blank. |
| Extra config arguments | Optional. For example, `--devices 0,1` selects GPU 0 and GPU 1. |

Save the miner config, create the flight sheet, and apply it to your rig. Check the miner log for accepted shares.

The adapter reads per-GPU stats from port 4067 and maps cards by PCI bus number. [HiveOS custom miner integration](https://github.com/minershive/hiveos-linux/blob/master/hive/miners/custom/README.md)

## Monitoring and controls

- Interactive Linux sessions show a dashboard. Use `--plain` for scrolling output, `--json` for JSON lines on stdout, or `NO_COLOR=1` for monochrome.
- `curl -fsS http://127.0.0.1:4067/stats` shows uptime, hashrate, telemetry, user share counts. Use `--api-bind` for another loopback port or `--api-bind off` to disable.
- Use `--log pearism.jsonl` to save an event log. Use `--save-proofs` to save the latest accepted user proof beside the log or in the working directory.
- Use `--connect-only` To check pool authorization and job delivery. Use `--stop-after-shares 1` to verify an accepted share.
- `--gpu-cofs {num}` applies a +{num} MHz graphics clock offset to each selected GPU and restores the prior value on graceful shutdown. The NVIDIA driver may require elevated permissions. The quickstart command mines with the current clocks.
- Use `--self-test` to verify GPU proofs offline. Use `--tile-order` with `16`, `32`, or `64` to set the kernel 448 traversal width. Use `--split-blocks` to select the experimental split layout.

Pearism derives from Blackwell Pearl Miner and uses the upstream Pearl verifier. [Blackwell Pearl Miner](https://github.com/pushsoftnow/blackwell_pearl_miner) · [Third-party notices](THIRD_PARTY_NOTICES.md)

# Security Verification
executable: [executable](https://www.virustotal.com/gui/file/80ccbadde76fc852305ac531741f27a0967cfa431a503fbd04aff7f85b809b03/detection)

linux archive: [linuxarchive](https://www.virustotal.com/gui/file/f9f793fce84135262dc7b352de291308092ca6e6b2a022f452b2e4810747de62/detection)

VirusTotal scan results:
- Executable: 0 detections
- Release archive: 1 detection (Kaspersky).
- Detection name: HEUR:Trojan.Script.Miner.gen
- **Pearism is intentionally designed for cryptocurrency mining. This program was made to mine so this detection was expected. Keep in mind that Kaspersky is not wrong. It correctly identified the intended mining functionality.**


## Tested Hardware

Pearism has been tested on the following configuration:

- **GPU:** NVIDIA GeForce RTX 5060 (Blackwell)
- **Operating system:** Linux
- **Compute capability:** 12.0

Other compatible GPUs may work but have not yet been verified.
That's why i need help from you guys to test this miner on other 50-series card to make sure that Pearism works on every 50-series card ^^

Pearism is currently in early beta. Compatibility issues, unexpected errors, and performance variations may occur. Please report any issues through GitHub Issues.

## License

Pearism is distributed under the ISC license as precompiled binaries. The source repository remains private.

Third-party components retain their respective licenses. See `LICENSE` and `THIRD_PARTY_NOTICES.md` for details.
