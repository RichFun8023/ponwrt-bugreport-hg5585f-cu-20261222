# FiberHome HG5585F-CU（XG-PON）：v2026.12.22-0800 进入 O5 后被 OLT Deactivate，v2026.12.17-0320 正常

## 设备与固件

- 设备：FiberHome HG5585F-CU（联通），profile `fiberhome,hg5585f-cu`
- 故障固件：`v2026.12.22-0800`，`PonWrt SNAPSHOT r0-d8a83bf`，内核 `6.18.67`
  - 镜像：`ponwrt-airoha-an7581-fiberhome_hg5585f-cu-squashfs-sysupgrade.itb`
  - sha256：`fe196f99ccee6e5c83bc2cb3f0e6e13aee624a95cd4d947bac0f966cde683b3b`
- 正常固件：`v2026.12.17-0320`，`r0-80fcf6d`，内核 `6.18.60`
  - 镜像 sha256：`6eab5e140fe0f91e18d65babb6dfd690399309ef4e5c519e68d0b183671d27fb`
- 线路：XG-PON，序列号认证（无 LOID），SN `48575443FFDE63B3`

## 复现步骤

1. `sysupgrade -n` 清洁安装 `v2026.12.22-0800`
2. 仅写入 `/etc/config/pon` 的 `option serial_number '48575443FFDE63B3'`，其余保持默认
3. 重启设备
4. 查看 `ponctl --device pon0 status --json` 和 `/usr/libexec/airoha-pon-debug log`

## 实际现象

PON 反复经历 `O2_3 → O4 → O5 → 约 0.5 秒后收到 OLT Deactivate（PLOAMd msg-id=0x04/0x05）→ O2_3`，约 10–11 秒循环一次，OMCI 从未建立。

`ponctl --device pon0 status --json`（故障态）：

```json
{
  "frontend": {
    "calibration": "ready",
    "error": 0,
    "rx_power_dbm": -19.5861,
    "temperature_celsius": 26.0312,
    "tx_bias_ma": 0.0000,
    "tx_gate_enabled": false,
    "tx_power_dbm": -40.0000,
    "voltage_volts": 3.3104
  },
  "line": {
    "active_mode": "xgpon",
    "configured_mode": "xgpon",
    "last_start_error": 0,
    "lifecycle": "protocol-activating",
    "optical_signal": true,
    "pcs_profile": "xgpon",
    "pcs_profile_valid": true,
    "phy_ready": true,
    "rx_active": true,
    "xgtc_sync": "in-sync"
  },
  "registration": {
    "mpcp_state": "not-applicable",
    "onu_id_valid": false,
    "onu_state": "O2_3",
    "registration_id_configured": false,
    "serial_configured": true,
    "upstream_tx_armed": false
  },
  "datapath": {
    "data_path_configured": false,
    "service_ready": false
  }
}
```

`pondctl status --line line0`：

```json
{
  "interface": "omci0",
  "channel_available": false,
  "rx_messages": 0,
  "tx_messages": 0,
  "tcont_count": 0,
  "gem_port_count": 0,
  "vlan_rule_count": 0,
  "backend_state": "inactive"
}
```

`/usr/libexec/airoha-pon-debug log`（一次循环）：

```text
[ 20.439695] airoha-xpon 1fb64000.ethernet: XG-PON RX started, irq=56, ONU-ID=1023 (invalid), burst TX remains disabled
[ 20.455734] airoha-xpon 1fb64000.ethernet: XGTC in sync; MAC entered O2_3, SN=configured, BEN/upstream TX remains disabled
[ 20.760972] airoha-xpon 1fb64000.ethernet: XG-PON activation key groups generated: PON-Tag=4648545420504f4e, group1 active; hardware switches to group0 in O4
[ 20.780198] airoha-xpon 1fb64000.ethernet: upstream TX enabled: SN=sysfs-override, PHY/XGTC/profile ready, frontend enable accepted
[ 26.258176] airoha-xpon 1fb64000.ethernet: PLOAM: ONU-ID=53 and matching OMCC GEM committed in stock order; entering O4
[ 26.381810] airoha-xpon 1fb64000.ethernet: PLOAM: entered O5, EqD=0x0006fac7, ACK=0
[ 26.878104] airoha-xpon 1fb64000.ethernet: XG-PON MAC epoch reset (OLT Deactivate); PHY RX retained
[ 26.892091] airoha-xpon 1fb64000.ethernet: XGTC in sync; MAC entered O2_3, SN=configured, BEN/upstream TX remains disabled
```

## 对比：v2026.12.17-0320（同一设备、同一光纤、同一 SN，清洁安装后只填 SN）

```json
{
  "frontend": {
    "rx_power_dbm": -19.5861,
    "tx_bias_ma": 15.0620,
    "tx_power_dbm": 3.4596,
    "tx_gate_enabled": true
  },
  "line": {
    "lifecycle": "operational",
    "optical_signal": true,
    "xgtc_sync": "in-sync"
  },
  "registration": {
    "onu_id": 53,
    "onu_id_valid": true,
    "onu_state": "O5",
    "serial_configured": true,
    "upstream_tx_armed": true
  },
  "datapath": {
    "data_path_configured": true,
    "service_ready": true
  }
}
```

OMCI 状态（旧版）：

```json
{
  "channel_available": true,
  "rx_messages": 326,
  "tx_messages": 326,
  "tcont_count": 2,
  "gem_port_count": 2,
  "gem_iwtp_count": 2,
  "vlan_rule_count": 6,
  "vlan_ids": [41, 46],
  "backend_state": "applied",
  "active_alloc_id": 1236,
  "active_gem_id": 1557
}
```

## 补充线索

- 两版都能收到 ONU-ID=53 并进入 O5，不是 SN 识别问题；新版在进入 O5 后约 0.5 秒被 Deactivate。
- 新版故障态 `tx_power_dbm=-40.0000`、`tx_bias_ma=0.0000`、`tx_gate_enabled=false`、`upstream_tx_armed=false`；`/sys/kernel/debug/airoha-xpon-pon0/frontend` 中 `tx_bias_8472: 0x0000`、`tx_power_8472: 0x0000`。旧版正常时 `tx_power_dbm=3.4596`、`tx_bias_ma=15.0620`、`tx_gate_enabled=true`、`upstream_tx_armed=true`。
- 新版 dmesg 启动阶段有 `i2c-mt7621 1fbf8000.i2c0: I2C reset failed!`，随后 `airoha-paged-bosa 0-0051: UX3363 frontend registered ... calibration ready`。
- 旧版固件的 dmesg 我没有留存，无法确认是否也有同一行 I2C 日志。
- 没有单独刷上游 `pbs05/ponwrt` 原版 22ef18f 做对照。

## 附件

- `pon-debug-v2026.12.22-0800.tar.gz`：在故障状态用 `/usr/libexec/airoha-pon-debug collect` 采集，含 `dmesg.txt`、`logread.txt`、`config/*`、`line-line0/*`、`omci-line0_omci/*`、`system.txt`、`packages.txt` 等。