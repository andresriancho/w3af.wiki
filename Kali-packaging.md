```irc
<muts> $ git clone git://git.kali.org/packages/w3af.git
<muts> $ cd w3af
<muts> # make changes
<muts> $ dpkg-checkbuilddeps # to check for any missing build dependencies.
<muts> $ dpkg-buildpackage -b # -b builds a local binary deb file for testing.
<muts> this is the simplest sequence of packaging you can do.
<muts> then, if you have any specific changes you need to make to the code which is only relevant 
       to kali packaging, you can create a patch:
<muts> dpkg-source --commit
<muts> this should get you up and running with some basic modifications on an existing package 
```