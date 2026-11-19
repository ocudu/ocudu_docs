---
description: "Connecting a SOLiD 2600F distributed antenna system to OCUDU over the split 7.2 Open Fronthaul interface."
---

# SOLiD 2600F DAS

:::warning
This document is intended to be used as a guide. Variances in firmware and software versions in local setups may require the sample configuration files provided to be changed. As a result please closely follow the specific users guides of your DAS in conjunction with this guide.
:::

## Overview

This guide provides further details on connecting the OCUDU CU/DU to the SOLiD 2600F distributed antenna system (DAS) using the O-RAN 7.2 split.
The 2600F DAS unit (part number DIU_26FM2) terminates the Open Fronthaul interface from the DU and distributes the signal for band 7 (n7) FDD. From the point of view of the DU, it behaves like a single O-RU.

The integration was tested jointly by SOLiD, SRS and the i14y Lab during the O-RAN Global PlugFest Fall 2026. All applicable mandatory O-RAN WG4 IOT test cases passed with the DAS as the device under test. The results were presented in the Venue 04 session on 2026-11-17. The session slides are available on the [PlugFest Fall 2026 Venue 04 page](https://oranalliance.atlassian.net/wiki/spaces/PLUG/pages/5404819594/Venue+04+-+Communication+inputs+-+PF+Fall+2026).

### DAS specification

| Parameter | Value |
| --- | --- |
| Part number | DIU_26FM2 |
| Air technology | LTE and 5G NR, FDD |
| Frequency range | Tx 2620 MHz to 2690 MHz, Rx 2500 MHz to 2570 MHz (B7/n7) |
| Instantaneous / occupied bandwidth | 70 MHz / 40 MHz |
| Carrier bandwidth | 5, 10, 15 or 20 MHz |
| Numerology | 15 kHz |
| Modulation | Up to 1024QAM |
| Carriers | Up to 2 per band |
| Antennas | 2T2R |
| Tx power | +10 dBm per TRx port, +13 dBm total for 2 TRx ports |
| Fronthaul | O-RAN WG4 CUS and M-plane specification v6.0, category A |
| Synchronization | PTP (ITU-T G.8275.1 full timing support) and/or SyncE |
| Clock topology | LLS-C1, LLS-C2 or LLS-C3 |

### Test setup

The test was run in conducted mode:

- **DU host:** OCUDU CU/DU and the Open5GS 5G core, both on an NVIDIA DGX Spark (ARM).
- **DAS:** SOLiD 2600F, connected to the DU over O-RAN 7.2 eCPRI fronthaul.
- **UE:** Amarisoft UE emulator, connected to the DAS over band 7 RF cables.
- **Synchronization:** ITU-T G.8275.1 profile over a bridged network (LLS-C3).
- **M-plane:** the DAS was configured with a NETCONF M-plane client in hierarchical mode.

### Test results

The following O-RAN WG4 IOT and TIFG E2E test cases passed:

| Category | Test case | Result |
| --- | --- | --- |
| M-plane IOT | Start-up in hierarchical mode | Pass |
| S-plane IOT | O-DU, bridged network and O-RU with the ITU-T G.8275.1 profile (LLS-C3) | Pass |
| C/U-plane IOT | Radio layer 3 C-plane establishment and initial radio U-plane data transfer | Pass |
| E2E TIFG | 5G SA registration and deregistration of a single UE and multiple UEs | Pass |
| E2E TIFG | DL/UL peak throughput for a single UE | Pass |

---

## Configuration

### CU/DU

The verified cell is a 20 MHz FDD 2T2R cell in band n7, with a 15 kHz subcarrier spacing:

| Parameter | Value |
| --- | --- |
| Mode | SA, FDD |
| Band | n7 (FR1) |
| Bandwidth | 20 MHz, 106 PRBs |
| Subcarrier spacing | 15 kHz |
| DL frequency | 2650.0 MHz (NR-ARFCN 530000) |
| UL frequency | 2530.0 MHz |
| MIMO | 2T2R |
| Beams | 1 |
| Power control | Open loop |

Download the [sample gNB configuration file](assets/gnb_ru_solid_fdd_n7_20mhz.yml) used at the PlugFest. The fronthaul ran over DPDK; set the PCI address of your fronthaul NIC in `hal.eal_args` and `network_interface`.

The `ru_ofh` section of the sample configuration is:

```yaml
ru_ofh:
  ru_bandwidth_MHz: 20
  t1a_max_cp_dl: 571
  t1a_min_cp_dl: 331
  t1a_max_cp_ul: 357
  t1a_min_cp_ul: 125
  t1a_max_up: 437
  t1a_min_up: 206
  ta4_max: 1500
  ta4_min: 100
  is_prach_cp_enabled: true
  cplane_prach_fft_len: 1024
  compr_method_ul: none
  compr_bitwidth_ul: 16
  compr_method_dl: none
  compr_bitwidth_dl: 16
  compr_method_prach: none
  compr_bitwidth_prach: 16
  enable_ul_static_compr_hdr: true
  enable_dl_static_compr_hdr: true
  ru_reference_level_dBFS: -15.0
  subcarrier_rms_backoff_dB: 8.0
  cells:
    - network_interface: "0000:01:00.2"
      enable_promiscuous: true
      ru_mac_addr: DC:C1:01:00:D0:7D
      du_mac_addr: 4c:bb:47:e8:1e:21
      vlan_tag_cp: 10
      vlan_tag_up: 10
      prach_port_id: [3, 4]
      dl_port_id: [1, 2]
      ul_port_id: [1, 2]
```

The following settings are specific to the DAS:

- **Compression:** IQ data is uncompressed with 16-bit samples, and the compression headers are static (`enable_ul_static_compr_hdr` and `enable_dl_static_compr_hdr`).
- **PRACH:** PRACH is requested over the C-plane (`is_prach_cp_enabled`) with a PRACH FFT size of 1024 (`cplane_prach_fft_len`). The PRACH eAxC ports are 3 and 4; DL and UL use ports 1 and 2.
- **Ta4 window:** the cell uses the long PRACH format 0 (`prach_config_index: 16`). `ta4_max` is set to 1500 µs so that the PRACH U-plane packets from the DAS fall into the reception window.
- **VLAN:** C-plane and U-plane both use VLAN 10.

These values must match the fronthaul settings that the M-plane client pushes to the DAS. For background on the timing windows, see the [integration guide](integration_guide.md#timing-windows).

The `cell_cfg` section of the sample configuration sets the cell parameters above. The SSB power and the `p0_nominal` values for PUCCH and PUSCH were tuned for the conducted setup with the UE emulator, and must be adjusted for over-the-air operation.

### DAS

The DAS is managed over the O-RAN M-plane and is brought up in hierarchical mode: it connects to a NETCONF client, which writes the U-plane configuration and activates the carriers. Make sure the configuration pushed to the DAS matches the DU configuration:

- DL and UL center frequencies, bandwidth and subcarrier spacing of the cell.
- DU and DAS MAC addresses, and the VLAN tag for C-plane and U-plane.
- eAxC IDs for DL, UL and PRACH.
- Compression method and IQ bitwidth.

The DAS must be locked to the same PTP grandmaster as the DU.

---

## Initializing and connecting to the network

### Initializing the network

1. Start the M-plane client and wait until the DAS has connected and its carriers are active.
2. Make sure the DAS and the DU are both locked to PTP.
3. Run the CU/DU:

   ```bash
   sudo ./gnb -c gnb_ru_solid_fdd_n7_20mhz.yml
   ```

### Connecting to the network

You can now connect a UE to the network. See the main RU guide for details.

The following console metrics show a single UE with 2 DL layers during peak throughput testing, at about 168 Mbps in DL and 22 Mbps in UL:

```console
          |--------------------DL---------------------|-------------------------------UL------------------------------
pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  rsrp  ri  mcs  brate   ok  nok  (%)    bsr     ta  phr
134 460d |  15 2.0   25   168M  908   92   9%  5.06M |   9.8 -49.0 1.0   12  22.5M  991    9   0%   700k   446n   38
134 460d |  15 2.0   25   165M  901   99   9%  5.38M |   9.8 -49.0 1.0   12  22.1M  990    9   0%   700k   446n   38
134 460d |  15 2.0   25   167M  901   99   9%  5.34M |   9.8 -49.0 1.0   12  21.7M  985   15   1%   700k   446n   38
134 460d |  15 2.0   25   168M  908   92   9%  5.04M |   9.8 -49.0 1.0   12  21.6M  994    6   0%   700k   446n   38
134 460d |  15 2.0   25   169M  910   90   9%  5.19M |   9.8 -49.0 1.0   12  21.9M  990   10   1%   700k   446n   38
134 460d |  15 2.0   25   168M  906   94   9%  5.18M |   9.8 -49.0 1.0   12  22.4M  990   10   1%   700k   446n   38
```

The multi-UE test registered six emulated UEs on the cell at the same time.

---

## Known restrictions

- The verified configuration is a 20 MHz FDD 2T2R cell on band n7. The DAS supports carriers of 5 MHz to 20 MHz and up to two carriers per band; only one 20 MHz carrier has been tested.
- The test was run in conducted mode with an Amarisoft UE emulator. Over-the-air operation with COTS UEs has not been documented.
- The long PRACH format requires `ta4_max: 1500`. Short PRACH formats have not been documented.
- Only the DPDK fronthaul path was tested.
- UL ran with a single layer at MCS 12. Higher UL MCS values have not been documented.
- M-plane was tested with a generic NETCONF client. M-plane with the OCUDU [O1 adapter](https://gitlab.com/ocudu/ocudu_elements/ocudu_oran_apps/ocudu_o1_adapter) has not been documented.
