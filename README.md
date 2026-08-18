# git (Cygwin port, 2.43.7)

Git 2.43.7 built as a Cygwin package, matching the version RHEL 8.10 ships
(`git-2.43.7-1.el8_10`). It carries Red Hat's patch set and build options, so
git behaves on the replica the way it behaves on the RHEL hosts the work is
bound for.

Built for, and consumed by,
[cyg-rhel-8.10](https://github.com/phdye-cygwin/cyg-rhel-8.10), a no-admin
RHEL 8.10 replica for Cygwin. This repository holds the buildable source: the
pristine upstream tarball, Red Hat's patches, and the `cygport` recipe. It does
not carry built binaries; build them with `cygport git.cygport all` inside a
Cygwin shell with `cygport` installed.

## Why this port exists

The 2019 Cygwin Time Machine snapshot the replica installs from offers exactly
one git, 2.21.0, and nothing newer. That version is an artifact of the snapshot
date rather than of the deployment target, and it is old enough to reject
ordinary usage such as `git init -b`. RHEL 8.10 rebased git from 2.39 to 2.43.0
at GA and the stream now sits at 2.43.7.

Taking a newer git from the current Cygwin mirror is not an option: a 2.43-era
Cygwin binary links `cygwin1.dll` 3.4 or later, and Cygwin binaries are
backward compatible rather than forward compatible, so it will not run on the
snapshot's 3.0.7.

## What's here

- `git.cygport` — the build recipe. Reproduces Red Hat's `config.mak`
  (`NEEDS_CRYPTO_WITH_SSL`, `USE_LIBPCRE`, `ETC_GITCONFIG=/etc/gitconfig`,
  `NO_PERL_CPAN_FALLBACKS`, `NO_PYTHON`, `prefix=/usr`) and builds
  `contrib/subtree` and `contrib/diff-highlight` as RHEL does. Deviations from
  RHEL are named inline with the reason for each.
- Nine `*.patch` files — Red Hat's patch set, copied out of
  `git-2.43.7-1.el8_10.src.rpm` and applied in spec order with `-p1`. Three
  change runtime behavior: `core-crypto-hmac` routes HMAC through OpenSSL,
  which is what makes the binary usable under a FIPS policy;
  `slow-shallow-clones` fixes a fetch slowdown; `sanitize-sideband-channel-
  messages` strips control characters from remote output. The rest are
  test-harness and cvsimport/instaweb fixes, carried so the tree matches RHEL's
  exactly.
- `git-2.43.7.tar.xz` — pristine upstream source (sha256
  `657e2374455d9e62f6cdb3e7c55d867b6db5404d744e97e112cc5b0db687a19f`). Source0
  in the AlmaLinux SRPM is byte-for-byte this file, so the RHEL delta lives
  entirely in the patches and the recipe.
- `git-manpages-2.43.7.tar.xz` — upstream's prebuilt man pages. Building docs
  from source needs asciidoc, which on this snapshot drags in dblatex and all
  of TeX Live for one build dependency.
- `git-subtree.1.gz` — taken from Red Hat's `git-subtree-2.43.7-1.el8_10`
  binary RPM, which owns it. It is absent from the upstream man tarball because
  RHEL generates it from `contrib/` during `%prep`.
- `git.spec.rhel-reference` — RHEL's spec file, unmodified, kept so the recipe's
  choices can be checked against their source.

## Notes

Cygwin's own git package was reviewed for porting patches worth carrying. At
2.45.1 it holds two, and neither touches runtime behavior: one adjusts test
expectations, the other is upstream CI. Modern git supports Cygwin natively
through `config.mak.uname`, so there is nothing to port. What the vendor recipe
did supply is the Cygwin-correct Perl module location (`vendor_perl`, not the
`/usr/share/perl5` git picks by default) and `DEPS_PATH`, both adopted here.

`git svn` additionally needs `SVN::Core`, from the `subversion-perl` package.
RHEL expresses the same dependency.

## License

`LICENSE` is upstream git's own `COPYING`, verbatim: GPL-2.0-only. It governs
the pristine source. Red Hat's patches are a derivative work of that source and
are offered under the same terms.
