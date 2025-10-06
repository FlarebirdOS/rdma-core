pkgname=rdma-core
pkgver=59.0
pkgrel=1
pkgdesc="RDMA core userspace libraries and daemons"
arch=('x86_64')
url="https://github.com/linux-rdma/rdma-core"
license=(
    'GPL-2.0-or-later OR LicenseRef-OpenIB.org-BSD-MIT'
    'GPL-2.0-or-later OR LicenseRef-OpenIB.org-BSD-FreeBSD'
    'GPL-2.0-or-later OR LicenseRef-Intel-BSD-3-Clause'
    'GPL-2.0-or-later OR LicenseRef-PathScale-BSD-Patent-License'
    'CC0-1.0'
    'MIT'
    'BSD-2-Clause'
    'CPL-1.0 OR BSD-2-Clause OR GPL-2.0-or-later'
)
depends=(
    'bash'
    'glibc'
    'libnl'
    'perl'
    'systemd-libs'
)
makedepends=(
    'cmake'
    'python-cython'
    'git'
    'libdrm'
    'ninja'
    'python'
    'python-docutils'
    'systemd'
    'valgrind'
)
backup=(
    etc/rdma/rdma.conf
    etc/rdma/mlx4.conf
)
source=(https://github.com/linux-rdma/rdma-core/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(4dca3dd4eed6e5e1fd21ec32244a753b95109c8a845ebda0e58dac53528808aa)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_RUNDIR=/run
        -D CMAKE_INSTALL_SYSCONFDIR=/etc
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_PERLDIR=/usr/lib64/perl5/5.42/site_perl
        -D NO_MAN_PAGES=1
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    rm -vr ${pkgdir}/etc/init.d
    rm -vr ${pkgdir}/usr/share/doc/${pkgname}/tests

    cd redhat
    install -D --mode=0644 rdma.conf ${pkgdir}/etc/rdma/rdma.conf
    install -D --mode=0644 rdma.mlx4.conf ${pkgdir}/etc/rdma/mlx4.conf
    install -D --mode=0644 rdma.mlx4.sys.modprobe ${pkgdir}/usr/lib/modprobe.d/libmlx4.conf
    install -D --mode=0755 rdma.modules-setup.sh ${pkgdir}/usr/lib/dracut/modules.d/05rdma/module-setup.sh
    install -D --mode=0755 rdma.mlx4-setup.sh ${pkgdir}/usr/libexec/rdma/mlx4-setup.sh
}
