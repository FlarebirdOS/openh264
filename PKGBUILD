pkgname=openh264
pkgver=2.6.0
_gtestver=1.8.1
pkgrel=1
pkgdesc="H.264 encoder and decoder"
arch=('x86_64')
url="https://www.openh264.org/"
license=('BSD-2-Clause')
depends=('gcc-libs')
makedepends=('nasm')
source=(https://github.com/cisco/openh264/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    https://github.com/google/googletest/archive/release-${_gtestver}/googletest-release-${_gtestver}.tar.gz)
sha256sums=(558544ad358283a7ab2930d69a9ceddf913f4a51ee9bf1bfb9e377322af81a69
    9bf1fe5182a604b4135edc1a425ae356c9ad15e9b23f9f12a02e80184c3a249c)

prepare() {
    cd ${pkgname}-${pkgver}

    ln -sf ${srcdir}/googletest-release-${_gtestver} gtest

    sed -i -e 's|^PREFIX=.*$|PREFIX=/usr|' Makefile
    sed -i -e 's|^LIBDIR_NAME=.*$|LIBDIR_NAME=lib64|' Makefile
    sed -i -e 's|^SHAREDLIB_DIR=.*$|SHAREDLIB_DIR=/usr/lib64|' Makefile
    sed -i -e 's|$(PREFIX)/lib|$(PREFIX)/lib64|' Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    export CC="$CHOST-gcc"
    export CXX="$CHOST-g++"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install-shared

    install -D -m755 h264{dec,enc} -t ${pkgdir}/usr/bin
}
