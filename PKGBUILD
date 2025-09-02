pkgname=python-commonmark
pkgver=0.9.1
pkgrel=1
pkgdesc="Python parser for the CommonMark Markdown spec"
arch=('x86_64')
url="https://pypi.org/project/commonmark"
license=('BSD')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
options=('!makeflags')
source=(https://github.com/readthedocs/commonmark.py/releases/download/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(452f9dc859be7f06631ddcb328b6919c67984aca654e5fefb3914d54691aed60)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -wn
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

}
