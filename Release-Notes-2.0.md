Released on **TODO**.

## Mock 2.0 new features, important changes:

 * The mock versioning policy (or rather style) has changed from three to
   two-number pattern.  Don't panic, this isn't really special major release -
   the change was only done to move from the `<UNUSED>.<MAJOR>.<MINOR>` pattern
   to `<MAJOR>.<MINOR>`, so practically we just with `v2.0` instead of
   previously planned `v1.5.0`.

 * The `--bootstrap-chroot` option is newly enabled by default, this can be
   disabled by `--no-bootstrap-chroot`, or by
   `config_opts['use_bootstrap'] = False`.  The content of bootstrap chroot
   content is cached by default and never updated, but one can use a new
   `--scrub=bootstrap` to remove the caches.  The `--scrub=all` was fixed
   to clean bootstrap as well (`--clean` doesn't clean bootstrap chroot).

 * The `use_bootstrap_container` configuration option was renamed to
   `use_bootstrap` to better describe it's purpose and align with
   `use_bootstrap_image` option.

 * The output from `--debug-config` option now only shows the differences
   from the mock defaults, and it doesn't expand the jinja template statements.

 * The `--old-chroot` and `--new-chroot` options were obsoleted by
   `--isolation=chroot|nspawn`, defaults to `--isolation=nspawn`.  Please
   migrate your tooling.

 * Loop device files are pre-populated in `--isolation=nspawn` chroots similarly
   to what is done in `--isolation=chroot` (issue/298).

 * The `include()` statement in mock config now accepts relative path names
   (relative against `config_opts['config_path']`).

 * Mock now can now pre-configure DNF variables, e.g.:
   `config_opts['dnf_vars'] = { 'stream': '8-stream' }`.


## Mock 2.0 bugfixes:

 * The local repositories from mock config files (like `baseurl=file://`) are
   now correctly bind-mounted to boostrap chroot.

 * The `--use-bootstrap-image` option was fixed, and should work reliably now
   (`podman` still needs to be installed manually to make it work).

 * Non-interactive commands in chroot are executed through
   `systemd-nspawn --console=pipe` (when `--isolation=nspawn` =default).
   (issue #432) 

 * Better detection of host's package manager (dnf vs. yum), for both
   "bootstrap" and normal chroot.  This should demotivate people from using
   `--dnf` and `--yum` options (issue/233).  More, on Fedora 31+ there's no
   real YUM package manager anymore (there only is `yum.rpm` which actually
   provides `/bin/yum` symlink to `/bin/dnf`).  This situation is detected,
   and the symlink is ignored (we fallback to `dnf`).

 * Better working with, or re-using of dnf/yum caches, in both normal and
   bootstrap chroot.  This is mostly given by previous bullet, but also because
   touching bootstrap chroot configuration can no longer affect the target
   chroot configuration.  To be 100% sure, we rather bind-mount both yum and dnf
   cache directory because sometimes it isn't clear which one is to be used.

 * Installing RPM from host-local repository into chroot through bootstrap
   chroot was fixed (related issue/381).

 * Mock expands the config templates (aka `include()`) completely before
   executing it by eval(), and the implementation is now much simpler and clear.

 * Mock doesn't ignore `cleanup_on_success` configuration option after
   `--postinstall` action

 * `mock --chain` file descriptor leak was fixed, so the descriptor usage is
   constant with multiple builds.

 * The jinja templating is now iteratively re-rendered, till there is something
   to expand.  Also we start the jinja rendering a bit earlier in the code so
   the mock configuration isn't really order-dependant (no matter which
   configuration option occurs first).

 * Fix lvm plugin volume removal feature on modern systems (rhbz#1762728).

 * We don't install `shadow-utils` (we don't need it) and
   `distribution-gpg-keys` (we copy the keys from host), so this makes the
   initial `dnf_install_command` transaction shorter, and 

 * The `--sources` parameter is not mandatory in `--buildsrpm` mode.

 * Mock now copies `/etc/pkg/ca-trust/extracted` into chroot (issue/397).

 * Jinja template expansion is now preferred over `"%(variable)" % ..` expansion
   in mock config files (old `%` occurrences were removed).

 * The `success` and `fail` files are created under mockbuild user, not root.

 * The `compress_logs`, when turned on, have predefined default `gzip` method.

 * We turned `--forcearch` on long time ago, but mock exited with cryptic
   error when `qemu-user-static` wasn't installed.  Mock now detects that
   `qemu-user-static` is missing and throws instructions instead.


## Mock-core-configs 32.0

 * Added configs for Fedora 32, Fedora Rawhide configs moved to F33

 * All the configuration files were modified to use templates, to de-duplicate
   a lot of things.

 * On el7, mock/mock-core-configs automatically enable `use_bootstrap_image`
   feature because otherwise it's not possible to even install bootstrap chroot.

Following contributors contributed to this release:

 * Dominik Tureček
 * Jakub Čajka
 * Jakub Kadlčík
 * Merlin Mathesius
 * Scott K Logan
 * Sérgio M. Basto
 * Silvie Chlupová
 * Tomas Hrnciar

Thank you.