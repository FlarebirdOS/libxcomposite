pkgname=libxcomposite
pkgver=0.4.6
pkgrel=1
pkgdesc="X11 Composite extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'MIT'
    'HPND-sell-variant'
)
depends=(
    'glibc'
    'libx11'
    'libxfixes'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXcomposite-${pkgver}.tar.xz)
sha256sums=(fe40bcf0ae1a09070eba24088a5eb9810efe57453779ec1e20a55080c6dc2c87)

build() {
    cd libXcomposite-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXcomposite-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXcomposite-${pkgver}

    make DESTDIR=${pkgdir} install
}

