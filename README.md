# MercaMiner GPU — downloads

Solo OpenCL GPU miner for **Mercatura (MCA)**: MercaHash V1 and V2, NVIDIA and
AMD, Windows and Linux. This repository hosts the ready-to-run downloads and the
user manual. It does not contain source code.

> ⚠️ **Use at your own risk** — GPU mining stresses hardware and can damage it. No warranty, no liability. See [Disclaimer](#disclaimer).

## Download — v0.6.2

| Platform | File |
| --- | --- |
| Windows (64-bit) | [`MercaMiner-GPU-v0.6.2-win64.zip`](downloads/v0.6.2/MercaMiner-GPU-v0.6.2-win64.zip) |
| Linux (64-bit) | [`MercaMiner-GPU-v0.6.2-linux-x64.tar.gz`](downloads/v0.6.2/MercaMiner-GPU-v0.6.2-linux-x64.tar.gz) |

SHA-256 checksums: [`downloads/v0.6.2/SHA256SUMS.txt`](downloads/v0.6.2/SHA256SUMS.txt).
On the file's page, use the **Download raw file** button (the download icon).

**v0.6.2 is the first mainnet-ready release.** It sets the Mercatura mainnet
genesis, mines MercaHash **V2 from genesis** on mainnet, and adds `--no-color`
for mining-OS flight sheets (so dashboards parse the hashrate correctly). On a
mining OS, add `--no-color` to your arguments.

The Linux build is portable (glibc 2.17+, so Ubuntu 18.04 and newer and the
common mining OSes); the Windows build is a single static `.exe` with no extra
DLLs. Unzip or untar it and run.

## Features

- MercaHash **V1 and V2**, with an automatic switch at the fork height
- **Solo** mining straight to your own Mercatura Core node, no pool (a 2.5% developer fee applies — see below)
- **Single-line** command style, per-GPU settings, optional config file
- **NVIDIA + AMD**, multiple GPUs, automatic VRAM sizing
- NVIDIA core/memory clock, power and fan control; per-GPU **temperature pause** (NVIDIA, and AMD on Linux)
- **JSON statistics API** and a standard console output format — works with HiveOS-style mining OSes and dashboards
- Safety built in: GPU self-test against the official vectors at every start, CPU re-check of every found block, automatic recovery
- Tools: `gpu-autotune`, `gpu-bench`, `gpu-stress`

## Quick start

1. Run a synced **Mercatura Core node** with RPC enabled (v1.0.0+ for mainnet).
2. Unpack the download for your platform.
3. List your GPUs:
   - Windows: `mercaminer-gpu.exe --list-devices`
   - Linux: `./mercaminer --list-devices`
4. Start mining (replace the address, node IP and RPC login with your own):

   ```
   ./mercaminer -a mercahash -o http://192.168.1.100:27775 \
     -u YOUR_ADDRESS.myrig -p RPCUSER:RPCPASSWORD \
     --gpu-max-temp 71 --api-enable
   ```

   On Windows use `mercaminer-gpu.exe` with the same options, or edit
   `start-mining.bat` (`start-mining-admin.bat` for clock control). On Linux,
   edit `start.sh`.

### Mining OS / flight sheets

Put the command line in the flight sheet's arguments field; the dashboard reads
the hashrate from the miner's console output or its JSON API (port
21550). Set clocks **either** in the mining OS **or** with the miner's
`--gpu-cclock` / `--gpu-fan` options, not both.

The complete option reference, API fields and troubleshooting are in
[**MANUAL.txt**](MANUAL.txt).

## Developer fee

This miner includes a **2.5% developer fee**: for about 2.5% of the time it is running, it mines to the developer's address instead of yours; the other 97.5% goes to your wallet. It is shown at startup on the `Dev fee:` line and noted in the log when it switches. On testnet this is testnet coins (no value); there is no fee on regtest; mainnet has no fee until Mercatura mainnet launches.

## Disclaimer

**Use at your own risk.** MercaMiner GPU is provided "as is", without warranty of any kind, express or implied. By downloading, building, or running this software you accept full responsibility for any outcome.

GPU mining pushes hardware hard. This software can run your GPUs at high load and, where you enable it, adjust clocks, power limits, and fan speeds. That carries real risk of **damage to or failure of GPUs, power supplies, or other components, overheating, electrical fault, increased power costs, or fire.** You are solely responsible for your hardware, cooling, power delivery, temperature limits, and overclock/undervolt settings. The temperature and safety limits in this software are conveniences, not guarantees.

To the maximum extent permitted by law, the author(s) and contributors (including CodeGenesisAI) accept **no liability** for any damage, loss, cost, or injury — direct, indirect, incidental, or consequential — arising from the use, misuse, or inability to use this software, including hardware damage, data loss, downtime, lost or unrecoverable coins, or lost revenue.

Cryptocurrency mining may be regulated or restricted where you live, and mining rewards (including any testnet or mainnet coins) may have no value. Ensuring your use is lawful and that your setup is safe is entirely up to you.

---

## License

MIT; see [LICENSE](LICENSE). MercaMiner GPU is a fork of MercaMiner, the
reference CPU miner for Mercatura. Third-party notices are in
[`licenses/`](licenses).
