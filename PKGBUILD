# Maintainer: Joël Grimberg <joelgrimberg@users.noreply.github.com>
pkgname=projector-cli
pkgver=0.3.14
pkgrel=1
pkgdesc="A CLI application for project and action management"
arch=('x86_64' 'aarch64')
url="https://github.com/joelgrimberg/projector"
license=('MIT')
depends=('glibc')
makedepends=('go' 'git')
source=("projector-${pkgver}.tar.gz::https://github.com/joelgrimberg/projector/archive/v0.3.14.tar.gz")
sha256sums=('31d64a3a45a66ba220d3dc1aa6ef9b2d3c24a18cd8b2719f2095f967dfa695bd')

build() {
  cd "projector-${pkgver}"
  go build -ldflags="-s -w" -o "$pkgname" .
}

package() {
  cd "projector-${pkgver}"
  
  # Install binary
  install -Dm755 "$pkgname" "$pkgdir/usr/bin/$pkgname"
  
  # Install license
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  
  # Install README
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
