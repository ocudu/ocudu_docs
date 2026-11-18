---
description: "Connecting an Andrew ERA distributed antenna system with an ORD card to OCUDU over the split 7.2 Open Fronthaul interface."
---

# Andrew ERA ORD-Card

:::warning
This document is intended to be used as a guide. Variances in firmware and software versions in local setups may require the sample configuration files provided to be changed. As a result please closely follow the specific users guides of your DAS in conjunction with this guide.
:::

## Overview

This guide provides further details on connecting the OCUDU CU/DU to the ERA distributed antenna system (DAS) from Andrew (formerly CommScope), using the O-RAN 7.2 split.
ERA is an indoor DAS that is extended with plug-in cards. O-RAN 7.2 support requires the [ORD card](https://de.andrew.com/products/in-building/distributed-antenna-system-das/head-end-distribution-modules/item7851464-00/), which terminates the Open Fronthaul interface from the DU. The DAS distributes the signal to its connected power amplifiers, which are available for indoor and outdoor use. From the point of view of the DU, the DAS behaves like a single O-RU.

The system was tested with ERA software version v26rB. The cards automatically receive the firmware version that matches the system software.

The verified setup is a 40 MHz TDD 2T2R cell in band n77 at 3750 MHz, with uncompressed IQ samples.
The Open Fronthaul ran over a standard Linux network interface using the kernel socket path, not DPDK. See [Configuring DPDK for the Open Fronthaul](../../tutorials/dpdk/index.md) if you want to use DPDK instead.

---

## Configuration

### CU/DU

You can download a sample gNB configuration file that is compatible with the Andrew ERA ORD card [here](assets/gnb_ru_andrew_era_tdd_n77_40mhz.yml).

The following excerpt shows how the DU is configured to communicate with the DAS:

```yaml
ru_ofh:
  t1a_max_cp_dl: 535
  t1a_min_cp_dl: 286
  t1a_max_cp_ul: 535
  t1a_min_cp_ul: 286
  t1a_max_up: 390
  t1a_min_up: 80
  ta4_max: 1200
  ta4_min: 25
  is_prach_cp_enabled: true
  ignore_ecpri_payload_size: true
  compr_method_ul: none
  compr_bitwidth_ul: 16
  compr_method_dl: none
  compr_bitwidth_dl: 16
  compr_method_prach: none
  compr_bitwidth_prach: 16
  enable_ul_static_compr_hdr: true
  enable_dl_static_compr_hdr: true
  iq_scaling: 1
  cells:
    - network_interface: enp25s0f0
      ru_mac_addr: 00:05:B9:55:14:84
      du_mac_addr: 3c:fd:fe:c8:dd:80
      vlan_tag_cp: 1
      vlan_tag_up: 1
      prach_port_id: [4, 5]
      dl_port_id: [0, 1]
      ul_port_id: [0, 1]
```

The DAS-specific settings are:

- `ta4_max: 1200` : The DAS sends the PRACH U-plane packets between about 930 µs and 1040 µs after the start symbol of the PRACH occasion. The configuration uses a long PRACH format, whose preamble lasts about 0.9 ms, so the DAS appears to send the PRACH samples only once it has received the whole preamble. With a `ta4_max` of 600, the DU reports every PRACH packet as late (`rx_late` equal to `rx_total` and `latest_msg_us=1035.71` in the OFH metrics before a UE is attached) and no UE can attach. A value of 1200 removes all late UL packets. See [Step 4: UL window at the DU](integration_guide.md#step-4-ul-window-at-the-du) for the calibration procedure.

  The large window is not caused by the kernel socket path. Over the same interface, the PUSCH packets arrive on time, from about 70 µs after the symbol, and the DU's Ethernet receiver reports a maximum latency of about 12 µs.
- `compr_method_*: none` with `compr_bitwidth_*: 16` and static compression headers in both directions: the DAS is configured for uncompressed 16-bit IQ samples.
- `ignore_ecpri_payload_size: true` : The DU does not check the eCPRI payload size field of the messages received from the DAS.
- `is_prach_cp_enabled: true` with `prach_port_id: [4, 5]` : PRACH is requested with C-plane messages and received on its own eAxC ports, separate from the PUSCH ports.

Set `network_interface`, `ru_mac_addr`, `du_mac_addr` and the VLAN tags to match your setup and the DAS configuration.

In the `cell_cfg` section, the `prach` and `tdd_ul_dl_cfg` fields must match the DAS configuration:

```yaml
cell_cfg:
  dl_arfcn: 650000
  band: 77
  channel_bandwidth_MHz: 40
  common_scs: 30
  nof_antennas_dl: 2
  nof_antennas_ul: 2

  tdd_ul_dl_cfg:
    dl_ul_tx_period: 6
    nof_dl_slots: 3
    nof_dl_symbols: 6
    nof_ul_slots: 2
    nof_ul_symbols: 4
    pattern2:
      dl_ul_tx_period: 4
      nof_dl_slots: 4
      nof_dl_symbols: 0
      nof_ul_slots: 0
      nof_ul_symbols: 0

  prach:
    prach_config_index: 9
    prach_root_sequence_index: 1
    zero_correlation_zone: 0
```

The TDD configuration uses two patterns, which together repeat every 5 ms: 3 DL slots, a special slot with 6 DL and 4 UL symbols and 2 UL slots, followed by 4 DL slots.
The PRACH uses a long preamble format (`prach_config_index: 9`). Leave `prach_frequency_start` unset so the DU uses its default.

### DAS

The DAS is configured through the Andrew ERA management tools. Make sure the following settings match the DU configuration:

- Center frequency, bandwidth and subcarrier spacing of the cell.
- TDD UL/DL pattern.
- DU and DAS MAC addresses, and the VLAN tag for C-plane and U-plane.
- eAxC IDs for DL, UL and PRACH.
- Compression: none, 16-bit IQ samples.
- Synchronization source: PTP, locked to the same grandmaster as the DU.

---

## Initializing and connecting to the network

### Initializing the network

1. Ensure the DAS is started and has PTP lock.
2. Run the CU/DU, making sure that the DU is also locked to PTP:

   ```bash
   sudo ./gnb -c gnb_ru_andrew_era_tdd_n77_40mhz.yml
   ```

3. Check the OFH metrics of the DU in the log file. The UL packets should now be received on time, with `rx_late=0` and `nof_missed_uplink_symbols=0`:

   ```console
   [METRICS ] OFH sector#0 metrics: pci=123 received messages stats: rx_total=200 rx_early=0 rx_on_time=200 rx_late=0 ...
   ```

   If `rx_late` is equal to `rx_total` before a UE is attached, the PRACH packets are late and `ta4_max` is too small. Increase it as described above.

### Connecting to the network

You can now connect a UE to the network, for example a COTS UE. See the main RU guide for details.

Once the UE is attached, the console metrics show the UE (`t` to toggle the trace) with 2 DL layers and UL traffic:

```console
          |--------------------DL---------------------|-------------------------------UL-----------------------------
pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  rsrp  ri  mcs  brate   ok  nok  (%)    bsr     ta  phr
123 4611 |  13 1.4   21    66M  628    7   1%  21.2k |  26.1 -23.3   1   25   287k   73    6   7%     53   373n   23
123 4611 |  13 2.0   21   125M 1059    8   0%      0 |  27.2 -23.4   1   26   516k   89   12  11%  1.04k   375n   17
123 4611 |  13 2.0   22   130M 1114    9   0%  72.6k |  28.9 -23.6   1   27  1.03M  122   11   8%  1.04k   379n   18
123 4611 |  13 2.0   23   196M 1429    6   0%  60.9k |  28.7 -23.9   1   27  1.06M  125    8   6%  1.04k   378n   18
123 4611 |  14 2.0   24   125M  859   16   1%     14 |  28.0 -24.0   1   27  1.10M  129    5   3%  1.04k   376n   18
123 4611 |  14 2.0   24   179M 1268   13   1%  22.5k |  28.3 -24.9   1   27   976k  115   18  13%  1.04k   374n   18
123 4611 |  14 2.0   24   218M 1412   10   0%   198k |  28.6 -24.4   1   27  1.07M  127    6   4%  1.04k   373n   19
123 4611 |  14 2.0   24   214M 1373   13   0%   285k |  28.2 -24.8   1   27  1.09M  128    6   4%  1.04k   372n   19
123 4611 |  14 2.0   24   181M 1303   15   1%   196k |  28.0 -24.8   1   27  1.03M  121   12   9%  1.04k   372n   18
123 4611 |  14 2.0   24   245M 1539    8   0%   524k |  28.4 -24.9   1   27  1.06M  125    8   6%  1.04k   373n   16
123 4611 |  14 2.0   24   198M 1276   26   1%   849k |  28.8 -23.8   1   25  1.03M  114   22  16%  1.04k   372n   16
```

---

## Known restrictions

- Tested with ERA software version v26rB.
- The verified configuration is a 40 MHz TDD 2T2R cell on band n77 at 3750 MHz. Other bandwidths and bands have not been tested.
- The fronthaul runs uncompressed with 16-bit IQ samples. BFP compression has not been tested.
- The DAS delivers the long-format PRACH about 1 ms after the start of the occasion, so `ta4_max` must be raised to 1200 µs. With a smaller value the DU drops all PRACH packets as late and no UE can attach. Short PRACH formats have not been tested.
- The fronthaul was tested over the Linux kernel socket path. DPDK has not been tested.
- UL was tested with about 1 Mbps of traffic, with a PUSCH BLER between 3% and 16%. Full-rate UL has not been verified.
