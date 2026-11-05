---
description: "Connecting a Viavi TM500 RU and UE emulator to the OCUDU gNB over the split 7.2 Open Fronthaul interface for single cell UE testing."
---

# Viavi TM500

:::warning
This document is intended to be used as a guide. Variances in firmware and software versions in local setups may require the sample configuration files provided to be changed. As a result please closely follow the Viavi TM500 documentation in conjunction with this guide.
:::

## Overview

This guide shows how to connect the OCUDU gNB to a [Viavi TM500](https://www.viavisolutions.com/) for UE testing. In this setup the TM500 emulates both the O-RAN 7.2 radio unit and the UEs, so the gNB talks to it over the Open Fronthaul (OFH) interface exactly as it would to a real RU. The 5G core can be provided by the TM500 test setup itself or by any other core reachable from the gNB.

The configuration files in this guide are for **single cell** scenarios. They have been used to run the TIFG end-to-end test cases for single cell scenarios.

:::info
Please refer to the Viavi TM500 user documentation for up-to-date configuration and usage guidelines of the test equipment. Contact [Viavi](https://www.viavisolutions.com/) for more information.
:::

---

## Setup

The setup follows the [O-RAN 7.2 RU tutorial](../../tutorials/oranru/index.md), with the TM500 taking the place of the RU:

- **CU/DU:** A single server running the OCUDU gNB with a DPDK-bound NIC for the fronthaul. The tested server used an AMD EPYC 7763 (2 x 64 cores) and an Intel X710 NIC, with the NIC attached to NUMA node 1.
- **TM500:** Connected to the DU through a PTP-aware fronthaul switch. It acts as the RU and as the UE emulator.
- **5G core:** Reached from the gNB over N2 and N3 on a separate interface.
- **Synchronization:** LLS-C3, with the switch distributing PTP to the DU and to the TM500. See the [synchronization section](../../tutorials/oranru/index.md#synchronization) of the RU tutorial.

Before starting, tune the server for real-time operation as described in [Tuning a host for real-time performance](../../tutorials/tuning/index.md), and configure DPDK and hugepages as described in [Configuring DPDK for the Open Fronthaul](../../tutorials/dpdk/index.md). The gNB needs at least 2 GB of 1 GB hugepages.

---

## Configuration

### CU/DU

Two gNB configuration files are provided. Both configure a single TDD cell in band n78 with 100 MHz bandwidth, 30 kHz subcarrier spacing and 4T4R:

- [gnb_viavi_tm500_tdd_n78_100mhz_4x4.yml](assets/gnb_viavi_tm500_tdd_n78_100mhz_4x4.yml): TDD pattern DDDSU (5 slots). This is the configuration used for most test cases. It is dimensioned for a large number of UEs, with up to 1400 UEs in the CU-CP, and an enlarged PUCCH resource pool and CORESET#0.
- [gnb_viavi_tm500_tdd_n78_100mhz_4x4_max_tput.yml](assets/gnb_viavi_tm500_tdd_n78_100mhz_4x4_max_tput.yml): TDD pattern DDDDDDDSUU (10 slots). This is the configuration used for the peak throughput test cases.

The following excerpt shows how the DU is configured to communicate with the TM500:

```yaml
ru_ofh:
  t1a_max_cp_dl: 500
  t1a_min_cp_dl: 268
  t1a_max_cp_ul: 350
  t1a_min_cp_ul: 220
  t1a_max_up: 350
  t1a_min_up: 70
  ta4_max: 1000
  ta4_min: 10
  is_prach_cp_enabled: true
  ignore_ecpri_payload_size: true
  compr_method_ul: bfp
  compr_bitwidth_ul: 9
  compr_method_dl: bfp
  compr_bitwidth_dl: 9
  compr_method_prach: bfp
  compr_bitwidth_prach: 9
  enable_ul_static_compr_hdr: true
  enable_dl_static_compr_hdr: true
  warn_unreceived_ru_frames: never
  iq_scaling: 20
  cells:
    - network_interface: 0000:a1:02.0
      ru_mac_addr: 58:a2:e1:61:a2:53
      du_mac_addr: 6c:fe:54:04:77:70
      vlan_tag_cp: 330
      vlan_tag_up: 330
      prach_port_id: [4, 5, 6, 7]
      dl_port_id: [0, 1, 2, 3]
      ul_port_id: [0, 1, 2, 3]
      check_link_status: true

hal:
  eal_args: "--lcores (0-1)@(64-127)"
```

To expand on this:

- `network_interface`: PCI address of the DPDK-bound VF used for the fronthaul.
- `ru_mac_addr`: MAC address of the TM500 fronthaul port.
- `du_mac_addr`: MAC address of the DU fronthaul interface.
- `vlan_tag_cp/vlan_tag_up`: VLAN identifier. It must match the VLAN configured on the TM500 and on the switch.
- `prach_port_id`, `dl_port_id`, `ul_port_id`: eAxC IDs for four antennas in each direction. They must match the eAxC mapping configured on the TM500.
- `enable_ul_static_compr_hdr/enable_dl_static_compr_hdr`: Static BFP9 compression is used in both directions, so no compression header is carried in the U-plane messages.
- `ignore_ecpri_payload_size`: Accept U-plane packets whose eCPRI payload size field does not match the packet length.
- `warn_unreceived_ru_frames: never`: The TM500 RU emulation only runs while a test case is active, so missing uplink packets between test cases are expected and not reported.
- `eal_args`: Pins the DPDK threads to the CPUs of the NUMA node the fronthaul NIC is attached to. Adjust it to your server.

Adjust the following to match your setup before running the gNB:

- The AMF address (`cu_cp.amf.addrs`), the local N2 address (`cu_cp.amf.bind_addrs`), and the N3 socket (`cu_up.ngu.socket`).
- The PLMN, TAC and slices (`supported_tracking_areas`). The provided files use PLMN `00101`, TAC `1`, and the slices SST 1/SD 1 and SST 2/SD 2. They must match the core and the TM500 UE configuration.
- The fronthaul interface, MAC addresses and VLAN in `ru_ofh.cells`.
- The number of worker threads (`expert_execution.threads.main_pool.nof_threads`) and the DPDK CPU set (`hal.eal_args`) to fit the number of cores of your server.
- `pusch.p0_nominal_with_grant` and `ru_ofh.iq_scaling` to fit the power levels configured on the TM500.

:::note
For the TIFG test runs the per-5QI RLC TX queues were reduced to half their default size (`queue-size: 8192`, `queue-bytes: 3086336`) to bound the memory usage with a large number of UEs. The provided files use the default QoS configuration. To apply the same change, start from [qos.yml](https://gitlab.com/ocudu/ocudu/-/blob/dev/configs/qos.yml) in the OCUDU repository and append it to the gNB configuration.
:::

### TM500

Refer to the Viavi TM500 documentation to configure the RU emulation so that it matches the gNB configuration. In particular:

- `MAC address and VLAN`: The DU MAC address and the VLAN tag of the C-plane and U-plane traffic.
- `Compression`: Static BFP9 compression for downlink, uplink and PRACH.
- `eAxC IDs`: Ports 0 to 3 for downlink and uplink, ports 4 to 7 for PRACH.
- `Cell`: Band n78, ARFCN 647004, 100 MHz bandwidth, 30 kHz subcarrier spacing, PCI 1, and the TDD pattern of the gNB configuration file in use.
- `Timing`: The TM500 must be synchronized to the same PTP grandmaster as the DU.

---

## Initializing and connecting to the network

1. Ensure the PTP grandmaster is running and that both the DU and the TM500 are synchronized to it.
2. Ensure the 5G core is running and reachable from the gNB.
3. Run the gNB:
   ```bash
   sudo ./gnb -c gnb_viavi_tm500_tdd_n78_100mhz_4x4.yml
   ```
4. Start the test case on the TM500. The emulated UEs will attach to the cell and the gNB will report them in the console metrics.

---

## Known restrictions

- The provided configurations cover single cell scenarios only.
- The configurations were tested with the OCUDU nightly build `20260720_951355e3`. The TM500 software version was not recorded.
- The verified configuration is 4T4R at 100 MHz in band n78, with static BFP9 compression. Other parameter combinations are untested.
