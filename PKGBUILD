# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgbase=cros-fdo-bridges
pkgname=('cros-fdo-bridge-disks' 'cros-fdo-bridge-power' 'cros-fdo-bridge-shill')
pkgver=1.0.0
pkgrel=1
pkgdesc='Reverse D-Bus cross-implementation bridges: ChromeOS to FreeDesktop (UDisks2, UPower, NetworkManager)'
arch=('x86_64' 'aarch64')
url='https://github.com/neo-lacros/cros-fdo-bridges'
license=('Apache-2.0')
depends=('dbus')
makedepends=('dbus' 'gcc' 'git' 'make' 'pkgconf')
source=(
  'cros-fdo-bridges::git+https://github.com/neo-lacros/cros-fdo-bridges.git#tag=v${pkgver}'
)
sha256sums=('SKIP')

build() {
  cd "${srcdir}/cros-fdo-bridges"
  make -j"$(nproc)"
}

check() {
  cd "${srcdir}/cros-fdo-bridges"
  ./cros-fdo-bridge-disks --self-test
  ./cros-fdo-bridge-power --self-test
  ./cros-fdo-bridge-shill --self-test
}

package_cros-fdo-bridge-disks() {
  cd "${srcdir}/cros-fdo-bridges"
  install -Dm755 cros-fdo-bridge-disks "${pkgdir}/usr/bin/cros-fdo-bridge-disks"
  install -Dm644 etc/dbus-1/system.d/cros-fdo-bridge-disks.conf "${pkgdir}/etc/dbus-1/system.d/cros-fdo-bridge-disks.conf"
  install -Dm644 share/dbus-1/services/org.freedesktop.UDisks2.service "${pkgdir}/usr/share/dbus-1/services/org.freedesktop.UDisks2.service"
  install -Dm644 systemd/cros-fdo-bridge-disks.service "${pkgdir}/usr/lib/systemd/system/cros-fdo-bridge-disks.service"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-fdo-bridge-disks/LICENSE"
}

package_cros-fdo-bridge-power() {
  cd "${srcdir}/cros-fdo-bridges"
  install -Dm755 cros-fdo-bridge-power "${pkgdir}/usr/bin/cros-fdo-bridge-power"
  install -Dm644 etc/dbus-1/system.d/cros-fdo-bridge-power.conf "${pkgdir}/etc/dbus-1/system.d/cros-fdo-bridge-power.conf"
  install -Dm644 share/dbus-1/services/org.freedesktop.UPower.service "${pkgdir}/usr/share/dbus-1/services/org.freedesktop.UPower.service"
  install -Dm644 systemd/cros-fdo-bridge-power.service "${pkgdir}/usr/lib/systemd/system/cros-fdo-bridge-power.service"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-fdo-bridge-power/LICENSE"
}

package_cros-fdo-bridge-shill() {
  cd "${srcdir}/cros-fdo-bridges"
  install -Dm755 cros-fdo-bridge-shill "${pkgdir}/usr/bin/cros-fdo-bridge-shill"
  install -Dm644 etc/dbus-1/system.d/cros-fdo-bridge-shill.conf "${pkgdir}/etc/dbus-1/system.d/cros-fdo-bridge-shill.conf"
  install -Dm644 share/dbus-1/services/org.freedesktop.NetworkManager.service "${pkgdir}/usr/share/dbus-1/services/org.freedesktop.NetworkManager.service"
  install -Dm644 systemd/cros-fdo-bridge-shill.service "${pkgdir}/usr/lib/systemd/system/cros-fdo-bridge-shill.service"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-fdo-bridge-shill/LICENSE"
}
