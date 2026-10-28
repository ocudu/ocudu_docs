---
description: "Download, compile, and install OCUDU and support programs on Ubuntu 26.04."
sidebar_label: Ubuntu
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Installing OCUDU on Ubuntu

This page is the Ubuntu companion to the [Installation](/user_manual/installation/) guide. It covers package installation on Ubuntu 26.04, optional source builds for support programs, and the Ubuntu-specific details needed before you compile OCUDU from source.

The package steps on this page were spot-checked in `docker.io/library/ubuntu:26.04` on 03 Nov 2026. The base dependency set installed successfully there, and Ubuntu 26.04 resolves GCC **15.2.0** packages directly, confirming that the system GCC is suitable for OCUDU.

OCUDU is not packaged for Ubuntu. Build OCUDU itself from source, and use Ubuntu packages for dependencies whenever they provide a suitable version.

:::note
OCUDU runs on Linux. For production or other latency-sensitive deployments, consider using a realtime kernel. See [Realtime kernel](#realtime-kernel) below.
:::

## Dependencies installation

Install the base build tools and required development packages:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake pkg-config git ca-certificates \
  libmbedtls-dev libsctp-dev libyaml-cpp-dev libgtest-dev \
  libfftw3-dev libeigen3-dev libzmq3-dev
```

These packages cover the default OCUDU build, optional GoogleTest builds, Eigen-based DOA features, FFTW, and ZeroMQ support from the Ubuntu repositories. They align with the general dependency set used by the `ubi10-updates` support scripts, while UHD, DPDK, and ROHC are handled in dedicated sections below.

## Compiler requirements

OCUDU requires **GCC 15.2.0 or later** or **Clang 14.0.0 or later**.

Ubuntu **26.04** ships **GCC 15.2.0**, which satisfies the minimum requirement directly, so the default GCC toolchain is suitable.

- Use the system GCC on Ubuntu 26.04 if you want the default and simplest setup.
- Use Clang 14+ instead if that better matches your local toolchain policy or debugging workflow.

Check the available compiler version before building:

```bash
gcc --version
clang --version
```

When both toolchains are installed, you can explicitly select Clang during configuration:

```bash
export CC=clang
export CXX=clang++
```

## Realtime kernel

Ubuntu's realtime kernel is optional. Install it when your deployment requires lower and more deterministic scheduling latency:

```bash
sudo apt-get install -y linux-image-realtime linux-headers-realtime
```

Ubuntu 26.04 also publishes versioned realtime kernel packages. If you specifically need to inspect or match the available realtime kernel series for the current host, use `uname -r` together with `apt-cache search`:

```bash
KREL="$(uname -r)"
sudo apt-cache search realtime | grep -E "linux-(image|headers)" | grep -F "${KREL%%-*}" || true
```

If you install it, reboot into the realtime kernel after installation.

## UHD (Split 8)

For Split 8 deployments that use UHD-based radios, prefer a distro package only when its version is acceptable. To match the same source version used in the RHEL/Fedora guide, build **UHD 4.9.0.1** from source.

### Package

```bash
sudo apt-get install -y libuhd-dev uhd-host
sudo uhd_images_downloader -y || true
```

Do not set `UHD_DIR` when using the distro package.

### Source (UHD 4.9.0.1) {#uhd-from-source}

Installs to `/opt/uhd/4.9.0.1`. Set `UHD_DIR` afterwards so CMake finds this prefix instead of a system package.

```bash
sudo apt-get install -y \
  curl ca-certificates xz-utils tar gzip cmake build-essential pkg-config \
  libboost-all-dev libusb-1.0-0-dev \
  python3-mako python3-numpy python3-setuptools python3-requests \
  linux-tools-common inetutils-tools libncurses-dev python3-dev

UHD_VERSION=4.9.0.1
cd /tmp
curl -L "https://github.com/EttusResearch/uhd/archive/refs/tags/v${UHD_VERSION}.tar.gz" \
  | tar xzf -
cd /tmp/uhd-${UHD_VERSION}/host
mkdir -p build && cd build
cmake \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DCMAKE_INSTALL_PREFIX=/opt/uhd/${UHD_VERSION} \
  -DENABLE_LIBUHD=On \
  -DENABLE_PYTHON_API=Off \
  -DENABLE_EXAMPLES=Off \
  -DENABLE_TESTS=Off \
  -DBoost_NO_BOOST_CMAKE=ON \
  -DCMAKE_CXX_FLAGS="-march=native" \
  ..
cmake --build . -- -j"$(nproc)"
sudo cmake --install .
export PATH=/opt/uhd/${UHD_VERSION}/bin:$PATH
sudo env PATH="$PATH" uhd_images_downloader -y
export UHD_DIR=/opt/uhd/${UHD_VERSION}
```

`-DCMAKE_POLICY_VERSION_MINIMUM=3.5` is required on CMake 4 and is ignored as an unused cache entry on older CMake releases.

## DPDK (Split 7.2 / Open Fronthaul)

Skip for Split 8-only builds that do not use DPDK.

### Package

Install DPDK from Ubuntu packages when the distro version is sufficient. To align with the RHEL/Fedora source-build guidance, build **DPDK 25.11.2** from source when you need the same version.

```bash
sudo apt-get install -y dpdk dpdk-dev meson ninja-build libnuma-dev python3-pyelftools
```

Do not set `DPDK_DIR` when using the distro package.

### Source (DPDK 25.11.2)

```bash
sudo apt-get install -y \
  curl ca-certificates xz-utils meson ninja-build pkg-config \
  python3-pyelftools libnuma-dev build-essential

DPDK_VERSION=25.11.2
cd /tmp
curl -L "https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz" | tar xJf -
cd /tmp/dpdk-${DPDK_VERSION}
meson setup build \
  --prefix "/opt/dpdk/${DPDK_VERSION}" \
  -Dcpu_instruction_set=native
meson compile -j "$(nproc)" -C build
sudo meson install -C build
export DPDK_DIR=/opt/dpdk/${DPDK_VERSION}
```

## ROHC (source only) {#rohc-source-only}

ROHC 2.3.1 is not reliably available as a suitable distro package for OCUDU. OCUDU's CMake module checks pkg-config for `rohc>=2.3.1`. Release **2.3.1 is not tagged** in the upstream GitHub repository, so the documented build uses commit `8d00cde3bc79740f15ed1062269ae046c8558702`, where `configure.ac` reports version 2.3.1. Libraries typically install into `/opt/rohc/lib` (not `lib64`).

If your deployment needs ROHC, build it from source:

For additional build instructions, refer to the [ROHC install instructions](https://github.com/didier-barvaux/rohc/blob/master/INSTALL.md).

```bash
sudo apt-get install -y \
  autoconf automake libtool libpcap-dev libcmocka-dev \
  tar gzip diffutils

ROHC_GIT_REF=8d00cde3bc79740f15ed1062269ae046c8558702
cd /tmp
git clone https://github.com/didier-barvaux/rohc.git
cd rohc
git checkout "$ROHC_GIT_REF"
./autogen.sh
./configure --prefix=/opt/rohc
make -j"$(nproc)"
sudo make install
sudo ldconfig
export ROHC_DIR=/opt/rohc
```

## Linker configuration for `/opt` prefixes

If you installed UHD, DPDK, or ROHC under `/opt`, register their library paths. File capabilities on `gnb` / `odu` strip `LD_LIBRARY_PATH` at runtime.

```bash
sudo tee /etc/ld.so.conf.d/ocudu.conf << EOF
/opt/rohc/lib
/opt/rohc/lib64
/opt/uhd/4.9.0.1/lib
/opt/uhd/4.9.0.1/lib64
/opt/dpdk/25.11.2/lib
/opt/dpdk/25.11.2/lib64
EOF
sudo ldconfig
```

:::note
Omit entries not created via source installation
:::

## Build OCUDU

After completing the Ubuntu-specific dependency steps on this page, continue with the shared [Installation](/user_manual/installation/#clone-the-repository) page for:

- clone and build steps
- build variants such as Split 7.2-only, Split 8-only, and ZeroMQ-enabled builds
- configuration-related build options and next steps

See [Running OCUDU](/user_manual/running/) for runtime configuration after installation.