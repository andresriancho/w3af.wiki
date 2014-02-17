This wiki page is an installation FAQ which aims to help new users in the process of installing w3af in different environments. Feel free to contribute by editing this page.

### How do I install w3af in ... Linux distribution?

We have support for detecting all major linux distributions and generate a script with the commands required to install the software:

```bash
git clone https://github.com/andresriancho/w3af.git
cd w3af
./w3af_console
/tmp/w3af_dependency_install.sh
```

The list of supported distributions is [here](https://github.com/andresriancho/w3af/tree/feature/module/w3af/core/controllers/dependency_check/platforms). If we don't support your distribution, we'll default to ubuntu.

### w3af still says I have missing python dependencies, what should I do?

You will recognize this when this message appears: "Your python installation needs the following modules to run w3af".

First you'll want to check that all the dependencies are installed. To do that just follow these steps:

```console
$ cd w3af
$ ./w3af_console
...
Your python installation needs the following modules to run w3af:
futures
...
$ pip freeze | grep futures
futures==2.1.5
$
```

Replace `futures` with the library that appears in your case. If the `pip freeze | grep futures` command returns an empty result, you'll need to install the dependency using the `/tmp/w3af_dependency_install.sh` command. Take special attention to the output of that command, if installation fails you won't be able to run w3af.

It is important to notice that w3af requires specific versions of the third-party libraries. The specific versions required at `/tmp/w3af_dependency_install.sh` need to match the ones you see in the output of `pip freeze`.

### w3af still says I have missing operating system dependencies, what should I do?

You will recognize this when this message appears: "please install the following operating system packages".

Most likely you're using an unsupported linux distribution. *This doesn't mean that w3af doesn't work with your distribution!* It just means that we haven't defined the steps required for making it run into our code.

What you need to do is:
 * Find a match between the Ubuntu package name given in the list and the one for your distribution
 * Install it
 * Run ./w3af_console again. Repeat until fixed

If you have five minutes, please create a ticket in this repository explaining the packages you installed, your distribution, etc. and we'll add the code necessary for others to be able to install in a faster way.

### How do I ask for support on installation issues?

You can [create a new ticket in this github repository](https://github.com/andresriancho/w3af/issues/new) containing the following information:
 * Your linux distribution (usually the contents of `/etc/lsb-release` will be enough)
 * The contents of the `/tmp/w3af_dependency_install.sh` file
 * The output of `pip freeze`
 * The output of `python --version`

### How do I install w3af in Windows?

While we're not using any Linux specific libraries or Python code, Windows installation is a manual and lengthy process we don't support/recommend.