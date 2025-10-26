pkgname=vulkan-tools
pkgver=1.4.328.1
pkgrel=1
pkgdesc="Vulkan tools and utilities"
arch=('x86_64')
url="https://www.vulkan.org"
license=('Apache-2.0')
depends=(
    'gcc-libs'
    'glibc'
    'libx11'
    'libxcb'
    'vulkan-loader'
    'wayland'
)
makedepends=(
    'cmake'
    'git'
    'glslang'
    'libxrandr'
    'ninja'
    'python'
    'spirv-tools'
    'volk'
    'vulkan-headers'
    'wayland-protocols'
)
source=(git+ssh://git@github.com/KhronosGroup/Vulkan-Tools#tag=vulkan-sdk-${pkgver})
sha256sums=(c8140c49f316d95abc546eb90b9d7c34a59356f00297f1771adec52bdb4abd5b)

build() {
    cd Vulkan-Tools

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_SYSCONFDIR=/etc
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D VOLK_INSTALL=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd Vulkan-Tools

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
