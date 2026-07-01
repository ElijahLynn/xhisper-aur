# Maintainer: Elijah Lynn <elijah@elijahlynn.net>
pkgname=xhisper-git
pkgver=r1.0000000
pkgrel=1
pkgdesc="Dictate anywhere in Linux via Groq Whisper — transcription at your cursor"
arch=('x86_64')
url="https://github.com/imaginalnika/xhisper"
license=('MIT')
depends=('bash' 'pipewire' 'pipewire-utils' 'wl-clipboard' 'curl' 'jq' 'bc' 'ffmpeg')
makedepends=('git' 'gcc' 'make')
provides=('xhisper')
conflicts=('xhisper')
source=("${pkgname}::git+https://github.com/imaginalnika/xhisper.git")
sha256sums=('SKIP')

pkgver() {
    cd "${pkgname}"
    printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

build() {
    cd "${pkgname}"
    make
}

package() {
    cd "${pkgname}"
    make DESTDIR="${pkgdir}" PREFIX=/usr install
}
