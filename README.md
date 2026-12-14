# MercaMiner GPU — downloads

Solo **and pool** OpenCL GPU miner for **Mercatura (MCA)**: MercaHash V1 and V2,
NVIDIA and AMD, Windows and Linux. This repository hosts the ready-to-run
downloads and the user manual. It does not contain source code.

> ⚠️ **Use at your own risk** — GPU mining stresses hardware and can damage it. No warranty, no liability. See [Disclaimer](#disclaimer).

## Download — v0.17.0

| Platform | File |
| --- | --- |
| Windows (64-bit) | [`MercaMiner-GPU-v0.17.0-windows-x64.zip`](https://github.com/CodeGenesisAI/MercaMiner-GPU-Releases/releases/download/v0.17.0/MercaMiner-GPU-v0.17.0-windows-x64.zip) |
| Linux (64-bit) | [`MercaMiner-GPU-v0.17.0-linux-x64.tar.gz`](https://github.com/CodeGenesisAI/MercaMiner-GPU-Releases/releases/download/v0.17.0/MercaMiner-GPU-v0.17.0-linux-x64.tar.gz) |

Every build is on the [Releases page](https://github.com/CodeGenesisAI/MercaMiner-GPU-Releases/releases).

**v0.17.0 brings the native CUDA engine to Linux.** NVIDIA 30/40‑series cards now
run the CUDA kernels on Linux as well as Windows — an RTX 3090 goes from roughly
9 kH/s (OpenCL) to roughly 15 kH/s. Kernel choice is automatic: Ampere/Ada use
CUDA, while RTX 20‑series (Turing) and AMD use OpenCL, with an automatic fallback
so a mixed rig never loses a card. Pool and solo mining (the mode is chosen by the
`-o` URL), per‑GPU settings and the 2.5% disclosed developer fee are unchanged. On
a mining OS, add `--no-color` to your arguments.

The Linux build is portable (glibc 2.17+, so Ubuntu 18.04 and newer and the
common mining OSes); the Windows build is a single static `.exe` with no extra
DLLs. Unzip or untar it and run.

## Features

- **MercaHash V2** — the Mercatura mainnet algorithm
- **Solo** mining straight to your own Mercatura Core node, **or pool** mining via Stratum (`stratum+tcp://`) — chosen by the `-o` URL (a 2.5% developer fee applies in both modes — see below)
- **Single-line** command style, per-GPU settings, optional config file
- **NVIDIA + AMD**, multiple GPUs, automatic VRAM sizing
- NVIDIA core/memory clock, power and fan control; per-GPU **temperature pause** (NVIDIA, and AMD on Linux)
- **JSON statistics API** and a standard console output format — works with HiveOS-style mining OSes and dashboards
- Safety built in: GPU self-test against the official vectors at every start, CPU re-check of every found block, automatic recovery
- Tools: `gpu-autotune`, `gpu-bench`, `gpu-stress`

## Performance

Real‑world results on **MercaHash V2** (mainnet), at stable 24/7 settings — not
pushed to the limit. MercaHash is memory‑heavy, so hashrate tracks memory
bandwidth more than core clock, and undervolting for efficiency costs very
little. Power is the card's own measured draw (not wall power). Sorted by
hashrate.

| GPU | Hashrate | Power | Efficiency | Overclock | Temp |
| --- | ---: | ---: | ---: | --- | ---: |
| RTX&nbsp;3090&nbsp;Ti&nbsp;(24&nbsp;GB) | 16.6&nbsp;kH/s | 313&nbsp;W | 53&nbsp;H/s/W | core&nbsp;1710&nbsp;·&nbsp;mem&nbsp;10251&nbsp;·&nbsp;fan&nbsp;66% | 62&nbsp;°C |
| RTX&nbsp;3090&nbsp;(24&nbsp;GB) | 15.3&nbsp;kH/s | 311&nbsp;W | 49&nbsp;H/s/W | core&nbsp;1710&nbsp;·&nbsp;mem&nbsp;9501&nbsp;·&nbsp;fan&nbsp;95% | 64&nbsp;°C |
| RTX&nbsp;3080&nbsp;(10&nbsp;GB) | 9.8&nbsp;kH/s | 202&nbsp;W | 49&nbsp;H/s/W | core&nbsp;1710&nbsp;·&nbsp;mem&nbsp;9251&nbsp;·&nbsp;fan&nbsp;90% | 55&nbsp;°C |
| RTX&nbsp;3060&nbsp;Ti&nbsp;(8&nbsp;GB) | 6.8&nbsp;kH/s | 135&nbsp;W | 50&nbsp;H/s/W | core&nbsp;1800&nbsp;·&nbsp;mem&nbsp;6801&nbsp;·&nbsp;fan&nbsp;90% | 41&nbsp;°C |
| RX&nbsp;6800&nbsp;XT&nbsp;(16&nbsp;GB) | 3.6&nbsp;kH/s | 114&nbsp;W | 32&nbsp;H/s/W | core&nbsp;1500&nbsp;·&nbsp;mem&nbsp;1075&nbsp;·&nbsp;725&nbsp;mV&nbsp;·&nbsp;fan&nbsp;80% | 38&nbsp;°C |
| RTX&nbsp;2070&nbsp;(8&nbsp;GB) | 2.6&nbsp;kH/s | 108&nbsp;W | 24&nbsp;H/s/W | PL&nbsp;125&nbsp;W&nbsp;·&nbsp;core&nbsp;1470&nbsp;·&nbsp;fan&nbsp;100% | 64&nbsp;°C |
| RX&nbsp;5700&nbsp;XT&nbsp;(8&nbsp;GB) | 2.1&nbsp;kH/s | 65&nbsp;W | 32&nbsp;H/s/W | core&nbsp;1500&nbsp;·&nbsp;mem&nbsp;910&nbsp;·&nbsp;800&nbsp;mV&nbsp;·&nbsp;fan&nbsp;80% | 43&nbsp;°C |

**Fastest:** the **RTX 3090 Ti (16.6 kH/s)** and **RTX 3090 (15.3 kH/s)** lead on
raw speed, and the whole NVIDIA 30‑series now also tops hash‑per‑watt
(≈48–53 H/s/W) running the native CUDA engine. Because MercaHash is
memory‑bound, memory clock is where most of the remaining gains are — the
3090 Ti above picks up more than a kH/s purely from a higher memory clock.
RTX 20‑series (Turing) and AMD cards run the OpenCL engine.

The miner's own clock control is NVIDIA‑focused (NVML); the AMD figures above are
tuned through the mining OS's overclock page. Because MercaHash is memory‑bound,
the big efficiency win on AMD is **undervolting and capping the core** (it barely
uses the core) while pushing memory — e.g. the RX 6800 XT above drops from 184 W
to 114 W for nearly the same hashrate. On Linux the miner still reads AMD
temperature and power through the amdgpu driver.

**Running MercaMiner?** Share your GPU, hashrate and settings on Discord and
we'll add them to the table.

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

   To **pool mine** instead, point `-o` at a Stratum pool, set `-u` to your
   wallet (optionally `.worker`), and `-p` to the pool password:

   ```
   ./mercaminer -a mercahash -o stratum+tcp://POOL_HOST:PORT \
     -u YOUR_ADDRESS.myrig -p x --gpu-max-temp 71 --api-enable
   ```

### Mining OS / flight sheets

Put the command line in the flight sheet's arguments field; the dashboard reads
the hashrate from the miner's console output or its JSON API (port
21550). Set clocks **either** in the mining OS **or** with the miner's
`--gpu-cclock` / `--gpu-fan` options, not both.

The complete option reference, API fields and troubleshooting are in
[**MANUAL.txt**](MANUAL.txt).

## Developer fee

This miner includes a **2.5% developer fee**: for about 2.5% of the time it is running, it mines to the developer's address instead of yours; the other 97.5% goes to your wallet. It applies in **both solo and pool** mode — in solo it is taken in the coinbase, in pool mode it mines a short round to the developer's address on the same pool. It is shown at startup on the `Dev fee:` line and noted in the log when it switches. The fee is active on mainnet; on testnet it is testnet coins (no value) and there is no fee on regtest.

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
