pkgname=breeze-icons
pkgver=6.19.0
pkgrel=1
pkgdesc="Breeze icon theme"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=('LGPL-3.0-or-later')
groups=('kf6')
depends=(
    'glibc'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'python-lxml'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(2caca35c48271fdc641b328129e99448ae1fdabc447262a92e4805321d22aa4c)

build() {
    cd ${pkgname}-${pkgver}


    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BINARY_ICONS_RESOURCE=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build

}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

