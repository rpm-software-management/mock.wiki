Released on TBD.

* 3723a7c (HEAD -> devel, origin/devel, origin/HEAD) Fix python2-devel build require
* cf86fb1 temporary do not make errors from createrepo_c fatal [GH#249]
* e6676a6 allow to configure disabled DNF plugins [GH#210]
* 922b8a9 print warning when user is not in the mock group [GH#244]


## Mock new features:

- Mock supports [Dynamic Build Requires](https://fedoraproject.org/wiki/Changes/DynamicBuildRequires). There is still on going work in `rpmbuild`, therefore you cannot use it yet. Once the new rpmbuild will land in Fedora you can immediately use it with Mock. [GH#245](https://github.com/rpm-software-management/mock/issues/245)

- I have seen people who do not knew about [setup](https://github.com/rpm-software-management/mock/wiki#setup). Now, when you are not in `mock` group and Mock asks you via `consolehelper` for root password it prints this banner: `You are not in the `mock` group. See https://github.com/rpm-software-management/mock/wiki#setup` [GH#244](https://github.com/rpm-software-management/mock/issues/228)

- Previously when Mock executed DNF, then Mock disabled DNF plugin `local`. Now the list of plugins which will be disabled ccan be configured via:

```
config_opts['dnf_disable_plugins'] = ['local', 'spacewalk']
```

The above is the new default, i.e. the plugin `spacewalk` is now disabled as well. [GH#210](https://github.com/rpm-software-management/mock/issues/210)

This change simplified `dnf_common_opts` default, which is now:

```
config_opts['dnf_common_opts'] = ['--setopt=deltarpm=False']
```

## Known issues:

- On Fedora 30+, the createrepo_c prints its output to STDERR, which is fatal to mockchain. For the time being, I changed the mockchain behaviour and creterepo_c errors are not fatal. However mockchain print them as error even there is no error at all. [GH#249](https://github.com/rpm-software-management/mock/issues/249)

Following contributors contributed to this release:

* Igor Gnatenko
* Jeroen van Meeuwen (Kolab Systems)
* Jo Shields
* Martin Kutlák
* Neal Gompa
* Pat Riehecky
* Toshio Kuratomi

Thank you.
