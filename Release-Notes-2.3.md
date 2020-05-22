Released on 2020-05-22.

## Mock 2.3 bugfixes:

 * Fix for doubled log entries in some situations ([#539](../pulls/539),
   [RHBZ#1805631](https://bugzilla.redhat.com/1805631)).

 * the `--resultdir RESULTDIR` directory is bind-mounted to bootstrap chroot, so
   we can use `--postinstalll` even with `--bootstrap-chroot`,
   [#564](../issues/564),

 * easier configuration for `mount` plugin, [#578](../issues/578),

 * mock raises better error message when `%prep` script fails during
   dynamic_biuldrequires resolution, [#570](../issues/570),

 * we automatically pre-create directories for file bind-mounts, this fixes
   local mirror list bind-mounts to bootstrap chroot,
   [RHBZ#1816696](https://bugzilla.redhat.com/1816696),

 * traceback for invalid `getresuid()` call [#571](../issues/571),

 * use-case with `--rootdir` and `--bootstrap-chroot` [#560](../issues/560),

 * avoid using host rpm when producing list of installed packages,
   [PR#568](../pulls/568),, (pmatilai@redhat.com),

 * braced braced dnf variables are now expanded in repo URLs,
   [PR#577](../pulls/577), (dmarshall@gmail.com).

## Mock-core-configs 32.7

 * All the openSUSE configs were changed to use the download redirector
   [#553](../issues/553), (ngompa13@gmail.com)

Following contributors contributed to this release:

 * David Marshall
 * Neal Gompa
 * Panu Matilainen

Thank you.
