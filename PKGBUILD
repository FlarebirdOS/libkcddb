pkgname=libkcddb
pkgver=25.08.2
pkgrel=1
pkgdesc="KDE CDDB library"
arch=('x86_64')
url="https://www.kde.org"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
)
depends=(
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'ki18n'
    'kio'
    'kwidgetsaddons'
    'libmusicbrainz'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(960235509691c21dfd8ee1c5493aeee585912bdf1806a6b4b59b8f69f995aa71)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D QT_MAJOR_VERSION=6
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
