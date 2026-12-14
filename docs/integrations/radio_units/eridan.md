---
description: "Connecting an Eridan ER2035 outdoor O-RAN radio unit to OCUDU over the split 7.2 Open Fronthaul interface, configured from a settings file or over the M-plane."
---

# Eridan ER2035

:::warning
This document is intended to be used as a guide. Variances in firmware and software versions in local setups may require the sample configuration files provided to be changed. As a result please closely follow the specific users guides of your RU in conjunction with this guide.
:::

## Overview

This guide provides further details on connecting the OCUDU CU/DU to the ER2035 radio unit from [Eridan](https://eridan.io), using the O-RAN 7.2 split.
The ER2035 is an outdoor 2T2R RU for band n48 with a rated output power of 23 to 25 dBm per port.
Over the M-plane, the tested unit reports the model name `ER2035`, the product code `M1-n48` and the hardware revision `R02`.

The RU was tested with Eridan RU software v4.5.0, against OCUDU 26.10.0 (commit `7d28b1ec3e`).

The reference setup is a 40 MHz TDD 2T2R cell in band n48 at 3651.78 MHz, with uncompressed IQ samples.
[Tested configurations](#tested-configurations) lists the other bandwidths, compression settings and TDD patterns that were verified.
The RU can be configured either from its settings file or over the M-plane with the OCUDU [O1 adapter](https://gitlab.com/ocudu/ocudu_elements/ocudu_oran_apps/ocudu_o1_adapter).

The DU ran on an NVIDIA DGX Spark, with the Open Fronthaul on an SR-IOV virtual function of an NVIDIA ConnectX-7 NIC using DPDK.
The DU and the RU were both synchronized over PTP to a Fibrolan Falcon-RX/812/G grandmaster in an LLS-C3 topology, with SyncE enabled towards the RU.

:::info
Please refer to the Eridan user documentation for up-to-date configuration and usage guidelines. Contact [Eridan](https://eridan.io) for more information.
:::

---

## Configuration

### CU/DU

You can download a sample gNB configuration file that is compatible with the ER2035 [here](assets/gnb_ru_eridan_er2035_tdd_n48_40mhz.yml).

The following excerpt shows how the DU is configured to communicate with the RU:

```yaml
ru_ofh:
  t1a_max_cp_dl: 535
  t1a_min_cp_dl: 495
  t1a_max_cp_ul: 300
  t1a_min_cp_ul: 220
  t1a_max_up: 390
  t1a_min_up: 315
  ta4_max: 1300
  ta4_min: 114
  is_prach_cp_enabled: true
  compr_method_ul: none
  compr_bitwidth_ul: 16
  compr_method_dl: none
  compr_bitwidth_dl: 16
  compr_method_prach: none
  compr_bitwidth_prach: 16
  enable_ul_static_compr_hdr: true
  enable_dl_static_compr_hdr: true
  ru_reference_level_dBFS: 0
  subcarrier_rms_backoff_dB: 8.8
  cells:
    - network_interface: "0000:01:00.2"
      enable_promiscuous: true
      mtu: 1500
      ru_mac_addr: 8c:1f:64:xx:xx:xx
      du_mac_addr: 00:11:22:33:44:55
      vlan_tag_cp: 11
      vlan_tag_up: 11
      prach_port_id: [2, 3]
      dl_port_id: [0, 1]
      ul_port_id: [0, 1]
```

The RU-specific settings are:

- `ta4_max: 1300` : With heavy UL traffic, the RU sent UL U-plane messages up to about 890 µs after their symbol. With `ta4_max: 274`, the DU reported up to 0.2% of the UL messages as late in the [OFH metrics](../../user_manual/outputs/outputs.md#ofh-metrics). With 1300, no late messages were reported in any tested configuration.
- `compr_method_*: none` with `compr_bitwidth_*: 16` and static compression headers in both directions: the reference configuration uses uncompressed 16-bit IQ samples. BFP compression and dynamic compression headers also work, see [Tested configurations](#tested-configurations).
- `is_prach_cp_enabled: true` with `prach_port_id: [2, 3]` : PRACH is requested with C-plane messages and received on eAxC ports 2 and 3. PDSCH and PUSCH use eAxC ports 0 and 1.
- `ru_reference_level_dBFS: 0` with `subcarrier_rms_backoff_dB: 8.8` : The fixed back-off keeps the DL power per subcarrier the same at 20 MHz and 40 MHz, so the same values work for both bandwidths. With `subcarrier_rms_backoff_dB: auto`, the RU needs a reference level of about +22 dBFS at 40 MHz, which is above the allowed maximum of 0 dBFS. With these values the RU reported a DL digital input power of about −23.5 dBFS at full DL load, and no DL saturation.

Set `network_interface`, `ru_mac_addr`, `du_mac_addr` and the VLAN tags to match your setup and the RU configuration.
In the tested setup, `network_interface` is the PCI address of the SR-IOV virtual function, and `enable_promiscuous` is set to `true`.

In the `cell_cfg` section, the frequency, bandwidth and band must match the RU configuration:

```yaml
cell_cfg:
  dl_arfcn: 643452
  band: 48
  channel_bandwidth_MHz: 40
  common_scs: 30
  nof_antennas_dl: 2
  nof_antennas_ul: 2
  ssb:
    ssb_block_power_dbm: -7
  prach:
    prach_config_index: 159
    prach_root_sequence_index: 2
    zero_correlation_zone: 0
  pdsch:
    olla_target_bler: 0.005
  pucch:
    min_k1: 4
  pusch:
    min_k2: 4
  tdd_ul_dl_cfg:
    dl_ul_tx_period: 10
    nof_dl_slots: 7
    nof_dl_symbols: 6
    nof_ul_slots: 2
    nof_ul_symbols: 4
```

- `band: 48` : The RU reports band n48 in its M-plane capabilities, and the UE configuration must use the same band. With the UE configured for a different band than the cell, the UE reported no feature sets and the UL stayed at one layer.
- `ssb_block_power_dbm: -7` : Approximated from 24 dBm per port at 40 MHz, as described in [RF calibration](integration_guide.md#rf-calibration): 24 dBm − 10·log10(106 × 12) ≈ −7 dBm. It has not been measured.
- `prach_frequency_start` is left unset so that the DU chooses the PRACH position. With `prach_frequency_start: 47`, the PRACH split the PUSCH allocation in the UL slot and limited it to 44 PRBs. With the default position the PUSCH gets 76 PRBs.
- `pdsch.olla_target_bler: 0.005` kept the DL BLER below 1% with simultaneous DL and UL traffic.

The TDD pattern is DDDDDDDSUU: 7 DL slots, a special slot with 6 DL and 4 UL symbols, and 2 UL slots.
The PRACH uses a short preamble format (`prach_config_index: 159`).

### RU

Without the M-plane, the RU reads its Open Fronthaul and RF settings from the JSON file `/usr/share/oran-scripts/default_settings.json`. You can download the settings file used for this guide [here](assets/eridan_er2035_default_settings.json).

```json
{
  "fh" : {
    "destinationMacAddress"     : "00:11:22:33:44:55",
    "cuPlaneExternalVlanId"     :  11,
    "MTU"                       :  1500,
    "dynamicDecompressionDl"    :  false,
    "dynamicCompressionUl"      :  false,
    "bfpDecompressionIqWidthDl" :  0,
    "bfpCompressionIqWidthUl"   :  0
  },
  "rf" : {
    "bandwidth"                 : "40MHz",
    "rfFrequency"               : "3.65178GHz",
    "phaseCompDlEnable"         :  true,
    "phaseCompUlEnable"         :  true,
    "ruPortsData"               : [0, 1],
    "ruPortsPrach"              : [2, 3]
  },
  "scaling" : {
    "dlGain4AnalogRfOutput1"    : "0dB",
    "dlGain4AnalogRfOutput2"    : "0dB"
  },
  "enable" : {
    "dl1Enable"                 :  true,
    "dl2Enable"                 :  true,
    "ul1Enable"                 :  true,
    "ul2Enable"                 :  true
  }
}
```

Make sure the following settings match the DU configuration:

| RU settings file | DU configuration |
| --- | --- |
| `destinationMacAddress` | `du_mac_addr` |
| `cuPlaneExternalVlanId` | `vlan_tag_cp` and `vlan_tag_up` |
| `MTU` | `mtu` |
| `bandwidth`, `rfFrequency` | `channel_bandwidth_MHz`, `dl_arfcn` |
| `ruPortsData`, `ruPortsPrach` | `dl_port_id` and `ul_port_id`, `prach_port_id` |
| `bfpDecompressionIqWidthDl`, `bfpCompressionIqWidthUl`: `0` for uncompressed, or 8, 9, 12, 14 for BFP | `compr_method_*` and `compr_bitwidth_*` |
| `dynamicDecompressionDl`, `dynamicCompressionUl`: `false` for a static, `true` for a dynamic compression header | `enable_dl_static_compr_hdr`, `enable_ul_static_compr_hdr` set to the opposite value |

The RU takes the TDD pattern from the C-plane messages of the DU, so the settings file has no TDD setting.

Apply the settings file on the RU:

```bash
ru_app writeConfig
```

The settings file is reset to its default values when the RU restarts. Keep a copy of the edited file so that you can copy it back.

To read the RU fronthaul MAC address for `ru_mac_addr`, run:

```bash
ru-serial --sfpmac1
```

The RU expects an M-plane client even when it is configured from the settings file. Without a NETCONF session, the tested RU restarted after about one minute. In the tested setup, the O1 adapter ran without a provision profile to keep a supervised session while the settings file configured the RU.

### M-plane

The RU was also configured over the M-plane by the OCUDU O1 adapter (commit `dc40447`), in the `sudo` role, with the settings file not applied.
Configuration management (CM), fault management (FM) and performance management (PM) were verified, following the [M-plane step](integration_guide.md#5-m-plane) of the onboarding guide.

#### RU side

- The RU gets its M-plane IP address over DHCP, on VLAN 100 of the fronthaul port. The DHCP server also provides the call-home client address.
- The RU does not accept incoming NETCONF connections. It calls home over SSH to port 4334, so start the adapter with `--ru_callhome`.
- Create an M-plane user in the `sudo` group as described in the Eridan user documentation, and pass it with `--ru_netconf_username`.
- On call home, the RU presents a different SSH host key than on its SSH login port, so a key read with `ssh-keyscan` from port 22 does not match. The tested setup used `--ru_no_hostkey_verify`.

The RU reports M-plane and CUS-plane version 17.0.0. Relevant YANG modules and revisions:

| Module | Revision |
| --- | --- |
| `o-ran-uplane-conf` | 2024-12-23 |
| `o-ran-module-cap` | 2024-12-23 |
| `o-ran-compression-factors` | 2024-08-12 |
| `o-ran-processing-element` | 2024-12-23 |
| `o-ran-performance-management` | 2024-12-23, feature `GRANULARITY-EAXC-ID-MEASUREMENT` |
| `o-ran-fm` | 2024-08-12 |
| `o-ran-sync` | 2024-04-15 |
| `o-ran-supervision` | 2022-12-05 |

#### Provision profile

You can download the provision profile used for this guide [here](assets/eridan_er2035_provision.yaml). It matches the sample gNB configuration. Compared with the example in the onboarding guide, it needs the following settings for this RU:

- The endpoints use the fixed names of the RU static endpoints: `tx-endpoint-1` and `tx-endpoint-2`, `rx-endpoint-1` and `rx-endpoint-2`, and `rx-endpoint-3` and `rx-endpoint-4` for PRACH. TX and RX endpoints of the same antenna share one eAxC ID.
- The PRACH endpoints are listed as `rx-endpoint-4` before `rx-endpoint-3`. The adapter links PRACH endpoint N to the carrier of the other RX endpoint of its pair. The RU allows one carrier per array, so with the endpoints in their natural order the RU rejects the RX links with `Invalid argument`.
- `prach_frame_structure: 193` and `prach_num_prb: 106` : The RU accepts only frame structure 193 and requires the PRB count of every endpoint, including PRACH, to equal the carrier PRB count. With the adapter defaults (frame structure 129, 12 PRBs), the RU rejects the RX endpoints with `Invalid argument`.
- `tx_gain` must be between 20 and 23 dB, the TX array gain range the RU reports.

The adapter endpoint templates write no `compression-method`, and the RU rejects the TX links with `compression-method missing`. In the tested setup, the templates were changed to write `NO_COMPRESSION` for uncompressed IQ:

```bash
sed -i 's#<exponent>4</exponent>#<compression-method>NO_COMPRESSION</compression-method>#' \
  templates/mplane/oran_uplane_tx_endpoints.xml templates/mplane/oran_uplane_rx_endpoints.xml
```

#### Starting the adapter

```bash
.venv/bin/python src/o1_adapter.py --profile ru \
  --ru_supervise --ru_callhome \
  --ru_provision_config eridan_er2035_provision.yaml --ru_pm --ru_sync_timeout 900 \
  --ru_netconf_username <sudo-user> --ru_netconf_password_file <file> \
  --ru_no_hostkey_verify \
  --ves_username <user> --ves_password_file <file> \
  --rpc_log rpc.log --loglevel DEBUG
```

- `--ru_sync_timeout 900` : The adapter activates the carriers only once the RU reports `LOCKED`. After a reboot, the tested RU took between 1.5 and 8 minutes to lock, longer than the default of 300 s.
- The adapter requires VES credentials at start-up even without a VES collector.
- The RU does not advertise `CONFIGURABLE-TDD-PATTERN-SUPPORTED`, so the adapter skips the TDD pattern. The RU takes the pattern from the C-plane.

When provisioning completes, you will see the following output:

```text
RU M-plane session: CONNECTING -> SUPERVISED
O-RU information: {'mfg_name': 'Eridan', 'model_name': 'ER2035', ..., 'product_code': 'M1-n48', ..., 'sync_state': 'LOCKED'}
O-RU provisioned; carrier activation receipt: Rx-Array-Carrier-00=READY, Rx-Array-Carrier-01=READY, Tx-Array-Carrier-00=READY, Tx-Array-Carrier-01=READY
```

#### Verified M-plane functions

- **CM:** with the RU configured only over the M-plane, the UE attached and passed DL and UL traffic. After an RU reboot, the adapter provisioned the RU again and all carriers returned to READY without manual steps.
- **FM:** with PTP disabled on the grandmaster, the RU entered holdover and raised fault 17 (source `sync`, severity `MAJOR`), which the adapter logged as `O-RU fault 17 MAJOR from sync`. With PTP restored, the RU cleared the fault once it was locked again (`O-RU fault 17 cleared from sync`). After an adapter restart while the fault was active, the adapter read it from the active alarm list (`O-RU active-alarm-list: faults [17]`). The adapter reads the active alarm list after provisioning, which waits for the RU sync lock, so for this check the adapter was restarted without `--ru_provision_config`.
- **PM:** with `--ru_pm`, the RU sent the RX window counters every 60 s. During traffic they reported no early, late or corrupted messages, consistent with the DU OFH metrics. The counters resumed after an RU reboot.

---

## Initializing and connecting to the network

### Initializing the network

1. Ensure the RU is powered on and locked to PTP. The network (NET) LED on the RU shows solid green once the RU is locked to the sync source.
2. Configure the RU, either with `ru_app writeConfig` or by starting the O1 adapter.
3. Run the CU/DU, making sure that the DU is also locked to PTP:

   ```bash
   sudo ./gnb -c gnb_ru_eridan_er2035_tdd_n48_40mhz.yml
   ```

   If the DU connects to the RU successfully, you will see the following output:

   ```console
   --== OCUDU gNB (commit 7d28b1ec3e) ==--

   Initializing the Open Fronthaul Interface for sector#0: ul_compr=[none,16], dl_compr=[none,16], prach_compr=[none,16], prach_cp_enabled=true,
   Cell pci=2, bw=40 MHz, 2T2R, dl_arfcn=643452 (n48), dl_freq=3651.78 MHz, dl_ssb_arfcn=642432, ul_freq=3651.78 MHz

   Connected to AMF. Supported PLMNs: 00101
   ==== gNB started ===
   ```

4. Check the RU reception counters with `ru_app readStatus`. With traffic running, the C-plane and U-plane messages should be received on time:

   ```console
   --------------------------------------------------------------------------------------------
   DL ORAN                    Total |      On time |        Early |         Late |    Corrupted
   --------------------------------------------------------------------------------------------
   Layer 0 | C plane |      316,103 |      316,103 |            0 |            0 |            0
           | U plane |   16,536,992 |   16,536,992 |            0 |            0 |            0
   --------------------------------------------------------------------------------------------
   Layer 1 | C plane |      316,113 |      316,113 |            0 |            0 |            0
           | U plane |   16,536,992 |   16,536,988 |            0 |            4 |            0
   ```

   The same output also reports the UL C-plane counters for PUSCH and PRACH, and the DL and UL saturation counters. The counters are cleared on every read.

### Connecting to the network

You can now connect a UE to the network. The tested setup used an Amarisoft UE simulator (`lteue` version 2026-06-12) with 2 DL and 2 UL antennas, cabled to the RU through 50 dB of attenuation, and an Amarisoft core (`ltemme` version 2026-09-11).
The UE cell configuration must use the same band and SSB ARFCN as the gNB. At 20 MHz, the gNB placed the SSB at ARFCN 643104 instead of 642432.

Once the UE is attached, the console metrics show the UE (`t` to toggle the trace) with 2 DL layers. With DL traffic only:

```console
          |--------------------DL---------------------|-------------------------------UL-----------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  rsrp  ri  mcs  brate   ok  nok  (%)    bsr     ta  phr
   2 4602 |  15 2.0   27   275M 1550    0   0%  5.16M |  27.6 -28.7 1.7   27   375k   50    0   0%      0    60n   38
   2 4602 |  15 2.0   27   275M 1550    0   0%  5.17M |  28.1 -28.7 1.7   27   375k   50    0   0%      0    49n   38
   2 4602 |  15 2.0   27   275M 1550    0   0%  5.16M |  28.4 -28.7 1.7   27   375k   50    0   0%      0    60n   38
   2 4602 |  15 2.0   27   274M 1549    1   0%  5.16M |  28.1 -28.7 1.7   27   373k   50    0   0%      0    49n   38
```

### Tested configurations

Each configuration below changes one setting from the reference configuration, both in the DU and in the RU settings file. All were tested with 2T2R, PRACH configuration index 159 and `ta4_max: 1300`. The 20 MHz configuration was tested with `ru_reference_level_dBFS: 0` and `subcarrier_rms_backoff_dB: 8.8`. The 40 MHz configurations were tested with `iq_scaling: 13`, which gives the same DL samples as these values at 40 MHz; the reference configuration was repeated with these values with the same result. In every configuration the UE attached, the DU reported no late UL messages during traffic, and the RU reported no DL or UL saturation.

| Configuration | Compression | DL only | DL and UL together: DL / UL |
| --- | --- | --- | --- |
| 40 MHz, DDDDDDDSUU (reference) | none, 16-bit, static header | 274 Mbit/s, MCS 27 | 254 to 263 / 60 Mbit/s |
| 40 MHz, DDDDDDDSUU | BFP9, static header | 274 Mbit/s, MCS 27 | 254 to 260 / 60 Mbit/s |
| 40 MHz, DDDDDDDSUU | BFP14, static header | 274 Mbit/s, MCS 27 | 256 to 261 / 63 Mbit/s |
| 40 MHz, DDDDDDDSUU | BFP9, dynamic header | 274 Mbit/s, MCS 27 | 254 to 261 / 62 Mbit/s |
| 20 MHz, DDDDDDDSUU | none, 16-bit, static header | 133 Mbit/s, MCS 27 | 117 to 128 / 20 Mbit/s |
| 40 MHz, DDDSU | none, 16-bit, static header | 256 Mbit/s, MCS 27 | 224 to 246 / 54 Mbit/s |

The UL ran at MCS 27 with a BLER below 1% in every configuration. The iperf3 UDP load offered was 400 Mbit/s DL and 200 Mbit/s UL, so the rates are limited by the cell, not by the load.

For DDDSU, the TDD pattern is configured with `dl_ul_tx_period: 5`, `nof_dl_slots: 3`, `nof_dl_symbols: 6`, `nof_ul_slots: 1` and `nof_ul_symbols: 4`. The RU needs no change, as it takes the pattern from the C-plane.

The table below compares the measured rates with the peak rate of 3GPP TS 38.306 clause 4.1.2, for 256QAM with code rate 948/1024, 2 layers, 14% DL and 8% UL overhead, scaled by the share of DL and UL symbols in the TDD pattern:

| Configuration | DL peak formula | DL measured | UL peak formula | UL measured |
| --- | --- | --- | --- | --- |
| 40 MHz, DDDDDDDSUU | 337 Mbit/s | 274 Mbit/s (81%) | 111 Mbit/s | 60 Mbit/s (54%) |
| 20 MHz, DDDDDDDSUU | 162 Mbit/s | 133 Mbit/s (82%) | 53 Mbit/s | 20 Mbit/s (38%) |
| 40 MHz, DDDSU | 311 Mbit/s | 256 Mbit/s (82%) | 125 Mbit/s | 54 Mbit/s (43%) |

The formula does not deduct the SSB, PDCCH, DMRS, PUCCH, PRACH and SRS resources. In the DL, the measured rate is about 82% of the formula value in all configurations, with MCS 27 and a BLER of 0%; the configuration uses 3 DMRS symbols per slot (`dmrs_additional_position: 2`).
In the UL, the gap is larger for three reasons visible in the tested configuration:

- The UL uses only the UL slots and the 4 UL symbols of the special slot, so PUCCH, PRACH and SRS (periodic, 20 ms) take a larger share of the UL resources than the formula assumes. This share grows at 20 MHz, where the PRACH occupies 12 of the 51 PRBs, and with DDDSU, where one UL slot carries the HARQ feedback for 3 DL slots.
- The UL rank reported by the DU averaged 1.6 to 1.8, so the UL did not use 2 layers in every slot.
- The configuration uses 3 DMRS symbols per UL slot (`dmrs_additional_position: 2`).

The UL ran at the highest MCS of the table with a BLER below 1% in every configuration, so the UL rate is limited by the resources the scheduler allocates to the PUSCH, not by the fronthaul or the RU.

---

## Troubleshooting

If the DU fails to connect to the RU or the throughput is lower than expected, check the following:

- **Late UL messages in the DU OFH metrics** (`rx_late` above 0 during traffic): increase `ta4_max`. The tested RU needed values above 890 µs.
- **UL limited to one layer**: check that the UE cell configuration uses the same band as the gNB.
- **RU restarts after about one minute**: the RU needs an M-plane session. Start the O1 adapter, with or without a provision profile.
- **M-plane edits rejected with `Invalid argument`**: check the endpoint names, the PRACH endpoint order, `prach_frame_structure`, `prach_num_prb` and the `compression-method` described in [Provision profile](#provision-profile).
- **`locking running ... Invalid argument` after a quick adapter restart**: the RU can keep the lock of an M-plane session that ended abruptly. Rebooting the RU releases it.

---

## Known restrictions

- Tested with Eridan RU software v4.5.0 and OCUDU 26.10.0.
- The verified configurations are those listed in [Tested configurations](#tested-configurations): band n48 at 3651.78 MHz, 20 and 40 MHz, 2T2R. The RU supports no other bandwidths at 30 kHz. One TX antenna, long PRACH formats and other frequencies have not been tested.
- The UE was an Amarisoft UE simulator in a cabled setup. A COTS UE and over-the-air operation have not been tested.
- The RU occasionally reported isolated late DL U-plane messages, at most about 3 in a million, with no effect on throughput or BLER.
- `ssb_block_power_dbm` is approximated for 40 MHz and has not been measured with RF measurement equipment. The 20 MHz tests used the same value.
- M-plane configuration with the O1 adapter needs the provision profile settings and the template change described in [M-plane](#m-plane). It was tested with uncompressed IQ only.
- The RU did not raise an alarm while it was locking to PTP after a reboot; it raised fault 17 when it lost an existing lock. The alarm notifications carry no fault text.
- The DGX Spark, ConnectX-7, SR-IOV and DPDK values in the sample configuration are a working example from one server. They are not requirements of the RU itself.
