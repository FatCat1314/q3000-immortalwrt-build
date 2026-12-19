# q3000-immortalwrt-build

GitHub Actions automated firmware build for **iKuai IK-Q3000** based on [`hanwckf/immortalwrt-mt798x`](https://github.com/hanwckf/immortalwrt-mt798x) with **iStore** (`luci-app-store`) pre-installed.

## Usage

1. Go to the **Actions** tab.
2. Select **Build iKuai Q3000 ImmortalWrt (with iStore)**.
3. Click **Run workflow** and optionally customize:
   - `lan_ip`: Default router LAN IP (default `192.168.1.1`).
   - `branch`: `hanwckf/immortalwrt-mt798x` branch (default `openwrt-21.02`).
   - `enable_release`: Automatically publish firmware to GitHub Release (default `true`).
4. Download the compiled firmware from Actions Artifacts or Releases.
