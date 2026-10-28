---
description: "Download, compile, and install OCUDU and support programs on Arch Linux."
sidebar_label: Arch Linux
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Installing OCUDU on Arch Linux

This page is the Arch Linux companion to the [Installation](/user_manual/installation/) guide. It covers package installation on Arch, optional source builds for support programs, and Arch-specific notes before compiling OCUDU from source.

The package commands on this page were verified in `docker.io/archlinux:latest` on 03 Nov 2026. The base dependency set installed successfully with GCC **16.2.1** and CMake **4.4.5** available in the container.

OCUDU is not packaged for Arch Linux. Build OCUDU itself from source, and use Arch packages for dependencies whenever they provide suitable versions.

:::note
OCUDU runs on Linux. For production or other latency-sensitive deployments, consider using a realtime kernel. See [Realtime kernel](#realtime-kernel) below.
:::

## Dependencies installation

Install the base build tools and other development packages as needed for intended configuration:

```bash
sudo pacman -Syu --needed \
  base-devel cmake pkgconf git ca-certificates \
  lksctp-tools yaml-cpp mbedtls gtest fftw eigen zeromq
```

Arch typically ships recent toolchain packages, so the repository versions are usually sufficient for OCUDU's compiler requirement.

## Compiler requirements

OCUDU requires **GCC 15.2.0 or later** or **Clang 14.0.0 or later**.

The Arch repositories provide **GCC 16.2.1** and **Clang 23.1.5** ([GCC package](https://archlinux.org/packages/core/x86_64/gcc/), [Clang package](https://archlinux.org/packages/extra/x86_64/clang/)). Both meet the minimum requirement directly, so the default Arch toolchain is suitable.

Check the installed versions:

```bash
gcc --version
clang --version
```

If you want to build with Clang instead of GCC:

```bash
export CC=clang
export CXX=clang++
```

## Realtime kernel

Arch's realtime kernel is optional, but recommended for production or other latency-sensitive deployments. Install it with matching headers when you need lower and more deterministic scheduling latency:

```bash
sudo pacman -S --needed linux-rt linux-rt-headers
```

If you install it, reboot into the realtime kernel before running OCUDU in a production or performance-sensitive environment.

## UHD (Split 8)

Required only for Split 8 USRP deployments. Skip for Split 7.2.

Install the available Arch packages:

```bash
sudo pacman -S --needed libuhd libuhd-utils
sudo uhd_images_downloader -y || true
```

Do not set `UHD_DIR`.

:::note
If you prefer, you can also compile UHD from source instead of using the Arch packages.
:::

### Source build (optional, UHD 4.9.0.1) {#uhd-from-source}

Installs to `/opt/uhd/4.9.0.1`. Set `UHD_DIR` afterwards so CMake finds this prefix instead of a system package.

```bash
sudo pacman -S --needed \
  curl ca-certificates xz cmake base-devel pkgconf \
  boost boost-libs libusb \
  python-mako python-numpy python-setuptools python-requests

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

Install the available Arch packages:

```bash
sudo pacman -S --needed dpdk meson ninja numactl python-pyelftools
```

Do not set `DPDK_DIR`.

:::note
If you prefer, you can also compile DPDK from source instead of using the Arch packages.
:::

### Source build (optional, DPDK 25.11.2)

```bash
sudo pacman -S --needed \
  curl ca-certificates xz meson ninja pkgconf python-pyelftools numactl base-devel

DPDK_VERSION=25.11.2
cd /tmp
curl -L "https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz" | tar xJf -
cd /tmp/dpdk-${DPDK_VERSION}
meson setup build \
  --prefix "/opt/dpdk/${DPDK_VERSION}" \
  -Dcpu_instruction_set=native
meson compile -j "$(nproc)" -C build
sudo meson install -C build
```

## ROHC {#rohc-source-only}

If your deployment needs ROHC, install the available Arch package. OCUDU's CMake module checks pkg-config for `rohc>=2.3.1`.

```bash
sudo pacman -S --needed rohc
pkg-config --modversion rohc
```

If the packaged version is new enough, no `ROHC_DIR` setting is required.

:::note
If you prefer, you can also compile ROHC from source instead of using the Arch package.
:::

### Source build (optional)

If the packaged version is unavailable or older than `2.3.1`, build ROHC from source. Release **2.3.1 is not tagged**; clone the ROHC git repository and check out commit `8d00cde3bc79740f15ed1062269ae046c8558702` (`configure.ac` reports 2.3.1). Libraries typically install into `/opt/rohc/lib` (not `lib64`).

For additional build instructions, refer to the [ROHC install instructions](https://github.com/didier-barvaux/rohc/blob/master/INSTALL.md).

```bash
sudo pacman -S --needed autoconf automake libtool libpcap cmocka tar gzip diffutils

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

If you installed UHD, DPDK, or ROHC under `/opt`, register their library paths:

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

After completing the Arch-specific dependency steps on this page, continue with the shared [Installation](/user_manual/installation/#clone-the-repository) page for:

- clone and build steps
- build variants such as Split 7.2-only, Split 8-only, and ZeroMQ-enabled builds
- configuration-related build options and next steps

See [Running OCUDU](/user_manual/running/) for runtime configuration after installation.