# Maintainer: fromtheeast710 <theeast710@proton.me>
# Contributor: physkets <physkets // at // tutanota dot com>
# Contributor: xpt <user.xpt@gmail.com>
# Contributor: yuhldr <yuhldr@qq.com>

pkgname=lammps
pkgver=20250722
_pkgver="stable_22Jul2025_update4"
deepmdver=3.2.0b0
pkgrel=1
pkgdesc="Public development project of the LAMMPS MD software package, patched with polarizable ion model and DeePMD-kit"
url="https://lammps.org"
arch=('x86_64')
license=('GPL')
depends=('fftw' 'openmpi' 'ffmpeg' 'libpng' 'python')
makedepends=('cmake>=3.1' 'python-pip' 'python-build' 'patchelf')
conflicts=('lammps-git')
provides=('lammps')
source=("${pkgname}-${_pkgver}.zip::https://github.com/${pkgname}/${pkgname}/archive/refs/tags/${_pkgver}.zip" "Polarizable-Ion-Model-for-LAMMPS::git+https://github.com/jiaqic2014/Polarizable-Ion-Model-for-LAMMPS.git" "deepmd-kit-${deepmdver}.zip::https://github.com/deepmodeling/deepmd-kit/archive/refs/tags/v${deepmdver}.zip" "libdeepmd_c.tar.gz::https://github.com/deepmodeling/deepmd-kit/releases/download/v${deepmdver}/libdeepmd_c.tar.gz")
sha256sums=('SKIP' 'SKIP' 'SKIP' 'acf091e2e4fb4fa3d18654e7ab44f3541697ac24e36e9aeeba2b0e3c20dd17a6')
optdepends=('clang' 'python-mpi4py')

# Where we install the DeePMD-kit C++ interface (produces DeePMDConfig.cmake).
# Kept as a shell-level default so both build() and package() can reference it.
_deepmd_root="deepmd_install"

prepare() {
    cd "${pkgname}-${_pkgver}"

    rm -rf build
    mkdir -p build
}

build() {
    deepmd_source_dir="${srcdir}/deepmd-kit-${deepmdver}"
    deepmd_root="${srcdir}/${_deepmd_root}"

    # 1. drop the new styles into src/ (LAMMPS picks up loose style files in src/)
    cp Polarizable-Ion-Model-for-LAMMPS/EXTRA-PAIR/pair_pim.cpp   Polarizable-Ion-Model-for-LAMMPS/EXTRA-PAIR/pair_pim.h   ${pkgname}-${_pkgver}/src/
    cp Polarizable-Ion-Model-for-LAMMPS/EXTRA-FIX/fix_pimreg_cg.cpp Polarizable-Ion-Model-for-LAMMPS/EXTRA-FIX/fix_pimreg_cg.h ${pkgname}-${_pkgver}/src/

    # 2. OVERWRITE the stock ewald with the repo's modified one (back up first!)
    cp ${pkgname}-${_pkgver}/src/KSPACE/ewald.cpp ${pkgname}-${_pkgver}/src/KSPACE/ewald.cpp.orig
    cp ${pkgname}-${_pkgver}/src/KSPACE/ewald.h   ${pkgname}-${_pkgver}/src/KSPACE/ewald.h.orig
    cp Polarizable-Ion-Model-for-LAMMPS/KSPACE/ewald.cpp Polarizable-Ion-Model-for-LAMMPS/KSPACE/ewald.h  ${pkgname}-${_pkgver}/src/KSPACE/

    # DeePMD-kit C++ interface (built-in mode)
    # https://docs.deepmodeling.com/projects/deepmd/en/stable/install/install-lammps.html
    #
    # IMPORTANT: builtin.cmake calls `find_package(DeePMD REQUIRED)`, and that
    # package config (DeePMDConfig.cmake / DeePMDTargets.cmake) is produced only
    # by `make install` of this source tree - NOT by `make lammps`. So we must
    # configure with an install prefix and actually install it, then hand that
    # prefix to LAMMPS via CMAKE_PREFIX_PATH below.
    echo "--------------------------------------------------------------"
    echo "Building & installing DeePMD-kit C++ interface"
    echo "--------------------------------------------------------------"
    cd "$deepmd_source_dir/source"

    mkdir -p build
    cd build
    cmake \
        -DDEEPMD_C_ROOT="${srcdir}/libdeepmd_c" \
        -DCMAKE_INSTALL_PREFIX="${deepmd_root}" \
        ..

    # Building/installing the `install` target is enough here: the deepmd_c lib
    # is imported (pre-compiled), so this mainly generates and installs the CMake
    # package config that find_package(DeePMD) needs.
    make -j"$(nproc)" install

    # Work around a source/binary mismatch in the v3.2.0b0 release: the built-in
    # LAMMPS styles are compiled against the header shipped inside the
    # pre-compiled libdeepmd_c, whose InputNlist constructor does NOT take a
    # trailing `nprocs` argument. pair_deepmd.cpp and pair_deepspin.cpp, however,
    # call it with an extra `comm->nprocs`, giving a 13-argument call with no
    # matching constructor. Drop that extra argument so the calls match the
    # 12-argument constructor the shipped library actually provides. (These are
    # the only two call sites that pass it; the other lmp sources use the 4-arg
    # form.)
    sed -i 's/, comm->nprocs);/);/' \
        "${deepmd_source_dir}/source/lmp/pair_deepmd.cpp" \
        "${deepmd_source_dir}/source/lmp/pair_deepspin.cpp"

    # Build LAMMPS
    echo "--------------------------------------------------------------"
    echo "Building LAMMPS"
    echo "--------------------------------------------------------------"
    cd "${srcdir}/${pkgname}-${_pkgver}/build"

    # Append the DeePMD-kit built-in integration to LAMMPS' CMake config.
    # Guarded so a re-run doesn't append the include line (and thus the deepmd
    # target_sources()) more than once.
    grep -qF "builtin.cmake" ../cmake/CMakeLists.txt || \
        echo "include(${deepmd_source_dir}/source/lmp/builtin.cmake)" >> ../cmake/CMakeLists.txt

    cmake \
        -D CMAKE_PREFIX_PATH="${deepmd_root}" \
        -D LAMMPS_INSTALL_RPATH=on \
        -D PKG_MOLECULE=on \
        -D PKG_PYTHON=on \
        -D PKG_PHONON=on \
        -D PKG_KSPACE=on \
        -D PKG_MANYBODY=on \
        -D PKG_DIPOLE=on \
        -D LAMMPS_EXCEPTIONS=on \
        -D BUILD_LIB=on \
        -D BUILD_SHARED_LIBS=on \
        -D CMAKE_BUILD_TYPE=Release \
        -D CMAKE_INSTALL_PREFIX="/usr" \
        -D CMAKE_INSTALL_LIBDIR="lib" \
        -D CMAKE_INSTALL_LIBEXECDIR="/usr/lib" \
    ../cmake

    # -D BUILD_LAMMPS_GUI=on \

    # Actually compile LAMMPS (the previous `cmake -j N` was not a valid build
    # command - cmake has no top-level -j; use `cmake --build`).
    cmake --build . --parallel "$(nproc)"

    # python lib
    cd ../python/
    rm -rf dist
    python -m build


    # phana
    cd ../tools/phonon/
    cmake -S . -B build
    cmake --build build
}

package() {
    deepmd_root="${srcdir}/${_deepmd_root}"

    cd ${pkgname}-${_pkgver}/build
    make DESTDIR="${pkgdir}" install

    # Bundle the pre-compiled DeePMD-kit C library so the built-in styles can be
    # loaded at runtime. Everything is kept together in one directory so the
    # library's internal $ORIGIN-based lookups (TensorFlow/PyTorch backends)
    # keep resolving.
    install -d "${pkgdir}/usr/lib/deepmd"
    cp -a "${srcdir}/libdeepmd_c/lib/." "${pkgdir}/usr/lib/deepmd/"

    # Point the installed LAMMPS binary/library at the bundled DeePMD libs.
    # (The docs recommend patchelf >= 0.13 for exactly this.)
    for _f in "${pkgdir}/usr/bin/lmp" "${pkgdir}/usr/lib/liblammps.so"*; do
        [ -e "$_f" ] && patchelf --add-rpath '/usr/lib/deepmd' "$_f"
    done

    # mkdir -p "${pkgdir}/usr/share/examples/lammps"
    # cp -r "../examples/." "${pkgdir}/usr/share/examples/lammps/"
    # cp -r "../python/examples" "${pkgdir}/usr/share/examples/lammps/python/more"
    # find "${pkgdir}/usr/share/examples/lammps/" -type f -exec chmod 644 '{}' +

    install -Dm644 "../tools/vim/lammps.vim" "${pkgdir}/usr/share/vim/vimfiles/syntax/lammps.vim"
    install -Dm644 "../tools/vim/filetype.vim" "${pkgdir}/usr/share/vim/vimfiles/ftdetect/lammps.vim"

    install -Dm755 "../tools/phonon/build/phana" "${pkgdir}/usr/bin/phana"

    # python lib
    PIP_CONFIG_FILE=/dev/null pip install --isolated --root="$pkgdir" --ignore-installed --no-deps ../python/dist/*.whl

}
