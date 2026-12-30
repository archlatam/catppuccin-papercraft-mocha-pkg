# Maintainer: ArchLatam <https://github.com/archlatam>

pkgname=catppuccin-papercraft-mocha-icon-theme
pkgver=r4.42da6e4
pkgrel=1
pkgdesc="Tema de iconos Catppuccin Papercraft Mocha para KDE Plasma"
arch=('any')
url="https://github.com/archlatam/catppuccin-papercraft-mocha"
license=('MIT' 'Apache-2.0')
depends=('breeze-icons' 'hicolor-icon-theme')
makedepends=('git')
options=('!strip')
install="$pkgname.install"
source=("$pkgname::git+$url.git" "LICENSE")
sha256sums=('SKIP' 'SKIP')

pkgver() {
  cd "$pkgname"
  printf 'r%s.%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

package() {
  cd "$pkgname"
  install -d "$pkgdir/usr/share/icons"
  cp -r --no-preserve=ownership Catppuccin-Papercraft-Mocha "$pkgdir/usr/share/icons/"
  install -Dm644 -t "$pkgdir/usr/share/licenses/$pkgname/" "$srcdir/LICENSE" LICENSE-omarchy
}
