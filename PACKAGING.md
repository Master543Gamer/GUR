PKGBUILD exists for Arch; this PACKAGING.md documents the PKGBUILD and how to use it.

# PACKAGING.md

PKGBUILD packaging skeleton for Arch Linux
- PKGBUILD: package build script for makepkg
- How to use:
  - Update pkgname/pkgver/source/sha256sums
  - Run makepkg -si to build and install locally

Example PKGBUILD snippet:
# Maintainer: @Master543Gamer
pkgname=examplepkg
pkgver=0.1.0
pkgrel=1
pkgdesc="Example package PKGBUILD template"
arch=(x86_64)
url="https://github.com/Master543Gamer/GUR"
license=(MIT)
source=("https://example.org/${pkgname}-${pkgver}.tar.gz")
sha256sums=("SKIP")

build() {
  cd "$srcdir/$pkgname-$pkgver"
  ./configure --prefix=/usr
  make
}

package() {
  cd "$srcdir/$pkgname-$pkgver"
  make DESTDIR="$pkgdir" install
}