# Decisions behind the git 2.43.7 cygport

Recorded 2026-08-18, the day the port was built. Each entry states what was
chosen, what it was chosen over, and what would have to change for the answer
to change. The cygport carries the same reasoning inline at each site; this
file is the index and the argument, the cygport is the implementation.

## Target version: git 2.43.7, not 2.21.0

RHEL 8.10 rebased git from 2.39 to 2.43.0 at GA, and the stream now sits at
`git-2.43.7-1.el8_10`. The replica had 2.21.0, which is what the 2019 Cygwin
Time Machine snapshot offers and the newest it offers. That number is an
artifact of the snapshot date, not of the deployment target, so treating it as
the pinned version confused a build-environment constraint with a parity
requirement. Matching the target won.

The snapshot cannot supply anything newer, and a package from the current
Cygwin mirror cannot be borrowed: git 2.43-era Cygwin binaries link
`cygwin1.dll` 3.4 or later, Cygwin binaries are backward compatible rather than
forward compatible, and the replica runs 3.0.7. Building from source was the
only route.

## Source: AlmaLinux SRPM, not the upstream tarball alone

Considered and briefly chosen: build the plain upstream tarball, on the grounds
that the version is what matters. Rejected once it was clear that Red Hat's
delta is not cosmetic.

Source0 in `git-2.43.7-1.el8_10.src.rpm` is byte-for-byte the upstream
kernel.org tarball, sha256
`657e2374455d9e62f6cdb3e7c55d867b6db5404d744e97e112cc5b0db687a19f`. So SRC_URI
points at upstream, and the entire RHEL delta lives in nine patches plus a
`config.mak`. Three of those patches change runtime behavior:

- `git-2.43.0-core-crypto-hmac` routes HMAC through OpenSSL rather than git's
  bundled implementation. This is the one that matters most here, given the
  FIPS 140-2 context the replica exists to serve.
- `git-2.43.0-slow-shallow-clones` fixes a fetch slowdown against shallow
  repositories.
- `git-2.43.5-sanitize-sideband-channel-messages` strips control characters
  from remote sideband output.

The remaining six are test-harness port selection, a cvsimport compatibility
tweak, and the instaweb default httpd. They are carried anyway so the tree
matches RHEL's exactly and a test failure means the same thing in both places.

An upstream-only build was completed first and briefly installed under
`/usr/local` as a reference. It has since been removed, because it shadowed
`/usr/bin` on PATH.

## Cygwin vendor patches: reviewed, none carried

Cygwin's own git package was examined rather than assumed irrelevant. Its
current source package is `git-2.51.0-1`, and `git-2.45.1-1` is the newest
still compressed with xz rather than zstd, which the replica's 2019 tar cannot
read. That recipe carries two patches, and neither touches runtime behavior:
`expect-cygwin-test-failures.patch` adjusts test expectations, and
`github-actions-memory.patch` is upstream CI. Modern git supports Cygwin
natively through `config.mak.uname`, so there was nothing to port.

For contrast, the snapshot's own git 2.21.0-1 still carried
`1.8.5.2-cygwin.patch`. It is eleven lines against `git-gui/Makefile`, and moot
here because this port sets `NO_TCLTK`.

Two things the vendor recipe did supply were adopted, and both were defects
until they were:

- `perllibdir = ${PERL_VENDORLIB}` with `INSTALLDIRS=vendor`. Left alone, git
  installs `Git.pm` and `Git/SVN` into `/usr/share/perl5`, which is not this
  perl's vendor directory, so `use Git` from anything other than git itself
  fails. RHEL solves it the same way, with its own `%{perl_vendorlib}`.
- `DEPS_PATH=/usr/libexec/git-core`, so cygport can resolve the helper
  binaries while computing dependencies.

## Build settings: RHEL's config.mak, with four named deviations

RHEL writes its settings into `config.mak` during `%prep` and reuses the file
for every make invocation, so the install pass cannot quietly rebuild with
different flags. The port does the same. Copied verbatim:
`NEEDS_CRYPTO_WITH_SSL`, `USE_LIBPCRE`, `ETC_GITCONFIG=/etc/gitconfig`,
`INSTALL_SYMLINKS`, `GNU_ROFF`, `NO_PERL_CPAN_FALLBACKS`, `NO_PYTHON`,
`prefix=/usr`.

`NO_PERL_CPAN_FALLBACKS` survives intact because the snapshot happens to carry
every module git wants: Error, Mail::Address, Term::ReadKey, Authen::SASL and
Net::SMTP::SSL all resolve. Had any been missing, the fallbacks would have had
to come back and the deviation would be recorded here instead.

The deviations:

- `NO_TCLTK`. gitk and git-gui are separate RPMs on RHEL and are outside this
  port's package split, so there is nothing to build. tcl and tcl-tk are in the
  snapshot if that changes.
- `NO_GITWEB`. Likewise its own RPM on RHEL, and out of scope.
- Documentation. RHEL builds man pages from source with asciidoc. The
  snapshot's asciidoc pulls in dblatex and the whole of TeX Live for that one
  dependency, several hundred megabytes for output that upstream already
  publishes. The port unpacks upstream's prebuilt `git-manpages-2.43.7.tar.xz`
  instead. Same release, same source text, different toolchain.
- CFLAGS. RHEL passes its hardened rpm build flags, which reference gcc spec
  files that do not exist here. cygport's own flags apply.

`git-subtree.1` is the one gap that created: it is generated from `contrib/`
during RHEL's `%prep`, so upstream's tarball has no copy. Rather than install
asciidoc for a single page, it is taken from Red Hat's own
`git-subtree-2.43.7-1.el8_10` binary RPM, which owns it.

## Package split: core, not RHEL's full set

RHEL divides git across roughly a dozen packages. This port ships five:
`git`, `git-doc`, `git-svn`, `git-email`, `git-subtree`.

Not shipped, and why: `gitweb` needs a web server the replica does not run;
`gitk` and `git-gui` need X and tcl/tk; `git-p4` needs Perforce and is excluded
anyway by `NO_PYTHON`; `git-daemon` and `git-instaweb` are services nobody on
this box would start; `perl-Git` and `perl-Git-SVN` as separate packages buy
nothing when their only consumer is git itself. The granularity matches what
the postfix port settled on, which was three.

## Install prefix: /usr, superseding the snapshot package

The alternative was `/usr/local`, which shadows rather than replaces and is
trivially reversible. It was rejected because it splits the answer: scripts
naming `/usr/bin/git` would still reach 2.21, and `ETC_GITCONFIG` would land at
`/usr/local/etc/gitconfig` rather than the `/etc/gitconfig` RHEL uses. Parity
was the whole point, so `/usr` won, exactly as postfix 3.5.8 superseded the
frozen 2.11.9.

Deploying that way needs care the `/usr/local` route would not have:

- The snapshot package's payload is removed file by file from
  `/etc/setup/git.lst.gz` before the new packages are unpacked, so no orphaned
  2.21 file survives.
- `/etc/setup/installed.db` is rewritten to record 2.43.7-1, and fresh
  `.lst.gz` manifests are generated for all five packages. Without that, a
  later `setup.exe` run would see the mirror's 2.21.0-1 as the only known
  version. Registering the real version is what prevents a downgrade. This has
  not been proven by actually running setup, and remains an open item.

## Test suite: target added, full run deferred

`src_test` exists in the cygport and is not part of a routine build; the suite
takes hours on this hardware. Two scripts are skipped by default, both learned
from Cygwin's package rather than discovered here: `t0021.12` and `t5562`,
cygporter/git issues 53 and 54.

Cygwin also carries `expect-cygwin-test-failures.patch`, which converts four
credential-cache socket assertions into expected failures. That patch is
deliberately not applied. It rewrites test expectations, and this port keeps
the test tree identical to RHEL's, so that a failure here means the same thing
it would mean on a RHEL host. Those four are expected to fail, and that is
information rather than noise.

What has been run is the subset Red Hat's patches actually touch, which is
where a bad interaction would surface first.

## Things deliberately left alone

`git svn` needs `SVN::Core`, from `subversion-perl`, which is not installed.
RHEL expresses the same dependency and Cygwin's own port has the identical gap,
listing only `git` in its `git_svn_REQUIRES`. Deferred rather than solved; see
the deviations list in cyg-rhel-8.10 doc/replica-definition.md.

The duplicate `perl-TermReadKey` in the generated `git` hint is cosmetic. It
appears once from cygport's automatic scan of the Perl scripts and once from
the explicit `REQUIRES`, and setup deduplicates on read.

## Where the artifacts live

- `/usr/src/git-rhel/` is the working port: cygport, the nine patches, both
  tarballs, `git-subtree.1.gz`, and RHEL's spec kept as
  `git.spec.rhel-reference` so the choices above can be checked against their
  source.
- `github.com/phdye-cygwin/git` is the published port, staged from
  `~/stage-git-repo`, matching the postfix and heirloom-mailx repositories.
- `packages/git/` in this repository holds the five built packages and their
  hints, matching how postfix and heirloom-mailx are carried.
