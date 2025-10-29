pkgname=krdp
pkgver=6.5.0
pkgrel=1
pkgdesc="Library and examples for creating an RDP serve"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'freerdp'
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kguiaddons'
    'ki18n'
    'kpipewire'
    'kstatusnotifieritem'
    'libxkbcommon'
    'linux-pam'
    'qt6-qtbase'
    'qtkeychain'
    'wayland'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'plasma-wayland-protocols'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(71065cb742aeadd36ae24e29c5bf1e883cd084d30fb2394215c589274012b58b)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

