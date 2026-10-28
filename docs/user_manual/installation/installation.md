---
description: Install OCUDU from source on Linux, including clone, build, and configuration options.
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Installation

Use this page as the shared entry point for installing OCUDU from source. Platform-specific dependency and package instructions are split into separate guides:

- [Ubuntu](./ubuntu.md)
- [Arch Linux](./arch.md)
- [Red Hat Enterprise Linux](./rhel.md)
- [Fedora](./fedora.md)

In general, the installation flow is:

1. Follow your platform guide to install the compiler, libraries, and optional support packages.
2. Return to this page to clone the repository.
3. Choose the build configuration that matches your deployment.
4. Build, test, and install OCUDU.

OCUDU is not packaged for Ubuntu, Fedora, RHEL, or Arch Linux. Always build OCUDU itself from source.

---

:::note
OCUDU runs on Linux. For production or other latency-sensitive deployments, use a host with realtime kernel support.
:::

:::tip Coming from srsRAN Project?
Complete this installation first, then follow the [Migration Guide](/migration/) to port your existing srsRAN Project modifications to OCUDU.
:::

## Platform-specific dependency guides

Choose the guide that matches your environment:

- **Ubuntu 26.04:** [Installing OCUDU on Ubuntu](./ubuntu.md)
- **Arch Linux:** [Installing OCUDU on Arch Linux](./arch.md)
- **Red Hat Enterprise Linux:** [Installing OCUDU on Red Hat Enterprise Linux 10.2](./rhel.md)
- **Fedora:** [Installing OCUDU on Fedora 44](./fedora.md)

Those pages cover package manager commands, compiler selection, optional UHD / DPDK / ROHC support, and optional distro-specific realtime-kernel notes.

## Common prerequisites

Regardless of platform, OCUDU uses:

- [cmake](https://cmake.org/)
- [gcc](https://gcc.gnu.org/) **15.2.0 or later** or [Clang](https://clang.llvm.org/) **14.0.0 or later**
- [libsctp](https://github.com/sctp/lksctp-tools)
- [yaml-cpp](https://github.com/jbeder/yaml-cpp)
- [mbedTLS](https://www.trustedfirmware.org/projects/mbed-tls/)
- an FFT library such as FFTW

Optional dependencies:

- [Eigen](https://libeigen.gitlab.io/) for DOA estimation features
- [GoogleTest](https://github.com/google/googletest/) when building tests with `-DBUILD_TESTING=On`
- UHD for Split 8 radio support
- DPDK for kernel-bypass packet I/O
- ROHC if your deployment enables it
- ZeroMQ when you want ZMQ-based drivers or simulated connectivity

## Clone the repository

```bash
git clone https://gitlab.com/ocudu/ocudu.git
cd ocudu
mkdir build
cd build
```

## Build options

OCUDU supports multiple build configurations. The default build enables both Split 7.2 and Split 8 support.

<Tabs>
  <TabItem value="vanilla" label="Vanilla Build" default>

Build OCUDU with the default feature set:

```bash
cmake ../
make -j "$(nproc)"
make test -j "$(nproc)"
sudo make install
```

The installed binaries are placed under `/usr/local` unless you set `-DCMAKE_INSTALL_PREFIX`.

  </TabItem>

  <TabItem value="split72" label="Split 7.2 Only">

Build only the Split 7.2 variant:

```bash
cmake -DDU_SPLIT_TYPE=SPLIT_7_2 ../
make -j "$(nproc)"
make test -j "$(nproc)"
sudo make install
```

  </TabItem>

  <TabItem value="split8" label="Split 8 Only">

Build only the Split 8 variant:

```bash
cmake -DDU_SPLIT_TYPE=SPLIT_8 ../
make -j "$(nproc)"
make test -j "$(nproc)"
sudo make install
```

  </TabItem>

  <TabItem value="zmq" label="ZeroMQ Enabled">

If your platform guide installed the ZeroMQ development packages, enable ZMQ support at configure time:

```bash
cmake ../ \
  -DENABLE_EXPORT=ON \
  -DENABLE_ZEROMQ=ON
make -j "$(nproc)"
make test -j "$(nproc)"
sudo make install
```

:::note
ZeroMQ is disabled by default. Enable it by passing `-DENABLE_EXPORT=ON -DENABLE_ZEROMQ=ON` to `cmake`.
:::

Verify ZMQ was detected in the CMake output:

```bash
...
-- FINDING ZEROMQ.
-- Checking for module 'ZeroMQ'
--   No package 'ZeroMQ' found
-- Found libZEROMQ: /usr/local/include, /usr/local/lib/libzmq.so
...
```

  </TabItem>

  <TabItem value="full" label="UHD + DPDK + ZMQ">

If your deployment uses UHD, DPDK, and ZeroMQ together, configure them explicitly:

```bash
cmake ../ \
  -DENABLE_UHD=ON \
  -DENABLE_ZEROMQ=ON \
  -DENABLE_EXPORT=ON \
  -DENABLE_DPDK=ON \
  -DBUILD_TESTING=On
make -j "$(nproc)"
make test -j "$(nproc)"
sudo make install
```

Set `UHD_DIR`, `DPDK_DIR`, or `ROHC_DIR` in the shell before running `cmake` if those components were installed under non-standard prefixes.

  </TabItem>
</Tabs>

## Configuration-related options

The most common CMake configuration options are:

- `-DDU_SPLIT_TYPE=SPLIT_7_2` to build only the Split 7.2 configuration
- `-DDU_SPLIT_TYPE=SPLIT_8` to build only the Split 8 configuration
- `-DENABLE_EXPORT=ON` to enable exported interfaces required by some integrations
- `-DENABLE_ZEROMQ=ON` to enable ZeroMQ support
- `-DENABLE_UHD=ON` to enable UHD radio support
- `-DENABLE_DPDK=ON` to enable DPDK support
- `-DBUILD_TESTING=On` to build unit tests
- `-DCMAKE_INSTALL_PREFIX=<path>` to change the install destination

For optional dependencies installed under `/opt` or another non-standard location, export the matching variables before configuration, for example:

```bash
export ROHC_DIR=/opt/rohc
export UHD_DIR=/opt/uhd/4.9.0.1
export DPDK_DIR=/opt/dpdk/25.11.2
```

## Installation notes

The `gnb` binary is built under:

```text
ocudu/build/apps/gnb/
```

On hosts with limited RAM, reduce the parallelism:

```bash
cmake --build . --target gnb -j1
```

If you installed or changed optional dependencies after an earlier build, delete the build directory or re-run CMake before compiling again so dependency detection is refreshed.

## File capabilities for non-root deployments

If you plan to run `gnb` or `odu` as a **non-root** user and still need realtime scheduling, locked memory, or performance-sensitive packet-processing features, set file capabilities after installation:

```bash
sudo setcap cap_sys_nice,cap_ipc_lock,cap_perfmon+p /usr/local/bin/gnb
sudo setcap cap_sys_nice,cap_ipc_lock,cap_perfmon+p /usr/local/bin/odu
getcap /usr/local/bin/gnb /usr/local/bin/odu
```

These capabilities are typically needed when a non-root process must:

- use realtime scheduling policies and priorities (`cap_sys_nice`)
- lock memory to avoid paging (`cap_ipc_lock`)
- access performance-monitoring features used by some optimized deployments (`cap_perfmon`)

You can usually **skip** this step when:

- you run `gnb` or `odu` as `root`
- your systemd unit already grants equivalent capabilities
- your container runtime already provides the required privileges
- your deployment does not need those privileged runtime features

If you install to a custom prefix with `-DCMAKE_INSTALL_PREFIX`, update the paths in the `setcap` commands accordingly.

## Next steps

After installation:

- continue to [Running OCUDU](/user_manual/running/) for runtime setup
- consult your platform page again if you need distro-specific UHD / DPDK / ROHC troubleshooting
- use the configuration reference for deployment-specific YAML settings


## Vector Tests

Most PHY components, as well as a few components from other layers, are tested by injecting vectors of input data and comparing the results with vectors of expected output data. Since data vectors can be quite heavy, vector tests are not included in the main repository and, instead, are offered as an external plugin that is part of the [OCUDU MATLAB](https://gitlab.com/ocudu/ocudu_elements/ocudu-matlab) companion repository. All the details for installing and running the vector tests are explained in our [MATLAB integration tutorial](../../tutorials/matlab).