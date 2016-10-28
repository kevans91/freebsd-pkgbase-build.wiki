## Extra Information
### But the readme was so awesome, why this?
Because I encountered problems when trying to use `pkgbase` the way I want to, and I hadn't yet figured things out. Consider this my list of problems I've encountered and solved in some way -- there's probably only one problem below, but never fear, it will be added onto as I go.

### Initial Bootstrapping
If you haven't yet, please go read the information on the [FreeBSD Wiki](https://wiki.freebsd.org/PkgBase) about this. It has some good information, but if you are using this project, then not all of it works as well. Specifically, the advice to use:

    # pkg install -g 'FreeBSD-*'

This is good, but it can also lead to a lot of cruft. Specifically, other kernel configurations that I don't want. In my case, I'm building five different kernel configs (+ GENERIC) specific to five different machines -- surely I don't want more than the one for the machine I'm on. Correct! So, here's my way of bootstrapping (w/ $config = strtolower($config)):

    # pkg install -r FreeBSD-base -x 'FreeBSD-[^k].+' 'FreeBSD-kernel-generic$' 'FreeBSD-kernel-$config$'

Obviously you'll need to throw a -debug in there if you want to add in the debug kernel as well, and you don't necessarily *need* the -generic kernel but I like to throw it in anyways in case I screw something up. Also, don't get me wrong, there's still going to be a lot of cruft you probably don't want, so don't take my word for it. Remember to look at what you're actually installing on your system before you blindly install everything.

### Kernel Choice
To someone that actually knows what they're doing (i.e. not me), this is probably an obvious one. However, I am not the brightest potato. If you've made the choice, like me, to go ahead and install GENERIC, then this is going to be the default boot kernel. Therefore, if you don't want this and you don't have a kernel= choice in /boot/loader.conf, a la:

    kernel="kernel.$CONF"

Then now, before your first boot, would be a good time to add such a line. It's not the end of the world if you boot into GENERIC since that should *not* be a machine-killer (except by way of very nasty bug), but it might save you a reboot if you care to change this.