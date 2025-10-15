pkgname=ftgl
pkgver=2.4.0
pkgrel=1
pkgdesc="OpenGL library to use arbitrary fonts"
arch=('x86_64')
url="https://github.com/frankheckenbach/ftgl"
license=('MIT')
depends=(
    'freetype2'
    'glu'
)
makedepends=(
    'doxygen'
    'git'
    'graphviz'
    'mesa'
)
source=(https://github.com/frankheckenbach/ftgl/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    ftgl-pkgconfig.patch
    ftgl-fix-no-add-needed.patch
    install-FTVectoriser.h.patch
    fix_type_error.patch)
sha256sums=(aa97da1c3442a8fd3941037655df18016d70b5266381c81d81e8b5335f196ea8
    579134b11a91d570746b81a61795fb5aa50fdf4c8a7e558ed7d6a769ac806801
    f668952e31ddf957a0d7ab083115200a5aedb61f203d3303f6be655e2c60839f
    df8d2c38f51a6a22e5fe8cac459804c5c34d04ad776ff6334b5b2195575660bb
    533cf5bf98d876620e049d5123e2141b7462b249bc85dae9a61e9d80f1501d0f)

prepare() {
    cd ${pkgname}-${pkgver}

    printf '%s\n' >> docs/doxygen.cfg.in HAVE_DOT=yes DOT_IMAGE_FORMAT=svg INTERACTIVE_SVG=yes

    patch -Np1 -i ${srcdir}/ftgl-pkgconfig.patch
    patch -Np1 -i ${srcdir}/ftgl-fix-no-add-needed.patch
    patch -Np1 -i ${srcdir}/install-FTVectoriser.h.patch
    patch -Np1 -i ${srcdir}/fix_type_error.patch

    ./autogen.sh

}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-pic
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # FS#23283: install missing headers for OpenCascade
    install -Dt ${pkgdir}/usr/include/FTGL -m644 src/FT{Face,Size}.h
}
