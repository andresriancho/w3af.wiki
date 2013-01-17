# Building a new distributable package

Only core w3af developers and package maintainers (like Debian, Fedora, FreeBSD package maintainers) will find this section useful, these are the main steps that we'll go through:

* Update the CHANGELOG file
* Create a svn tag for the release
* Set the version name w3af's source code
* Create the epydoc documentation
* Run the make_bz2.sh script that will create the bz2 file from the tag
* Upload the files to sourceforge

While updating the CHANGELOG file might seem like a very bureaucratic task, we need to perform this in order to give visibility to our work and inform new users about the project's activity. The file that we need to edit is in "readme/CHANGELOG". If possible, please follow this template:

    (10 Jan 2011)    1.0 - release candidate 5
    ==========================================

    * Using bloom filters instead of disk_list: increased performance ~15%
    * Fixed most of the bugs that cause w3afMustStopExceptions
    * Updated XML output plugin
    * Added doctests and unittests with pymock
    * Updated all scripts in order to pass the ./w3af_console -t test
    * Added new plugin to measure the number of hops for port 80 vs 443

    Details can be found @ Trac:

        * https://sourceforge.net/apps/trac/w3af/query?group=status&milestone=owls-sprint-4
        * https://sourceforge.net/apps/trac/w3af/query?group=status&milestone=owls-sprint-5
        * https://sourceforge.net/apps/trac/w3af/query?group=status&milestone=owls-sprint-6
        * https://sourceforge.net/apps/trac/w3af/query?group=status&milestone=owls-sprint-7

Creating the '''svn tag''' is easy, just run the following command replacing 1.0-rc4 with the correct version.

    svn copy https://w3af.svn.sourceforge.net/svnroot/w3af/trunk \
             https://w3af.svn.sourceforge.net/svnroot/w3af/tags/1.0-rc4 \
             -m "Tagging the 1.0-rc4 release of the 'w3af' project."

That will copy the "trunk" directory to the "tags/1.0-rc4" in our SVN server. The next step is to get that information in our working copy (I'm sure there is a faster way to do this, but I'm a SVN newbie!):

    cd ~/w3af/tags/
    svn up


**Setting the version** is a two step process. First you want to make sure that the tag has the version it's supposed to have (rc4 in this example) and then you want to set the trunk's version to the next planned release. A list of the next releases is defined [here](https://sourceforge.net/apps/trac/w3af/wiki/releases). In the first step go to the trunk and edit **trunk/core/controllers/misc/get_w3af_version.py** file and change this section:


    res = 'w3af - Web Application Attack and Audit Framework'
    res += '\nVersion: 1.0-rc5'
    if revision != -1:
        res += ' (from SVN server)'
        res += '\nRevision: ' + str(revision)

So it points to the next release. Then, go to **tags/1.0-rc4/core/controllers/misc/get_w3af_version.py** and make sure it says rc4.

In order to **create the epydoc documentation** you need to run the following commands in your local box:

    cd ~/w3af/extras/pkg-generation/documentation/
    epydoc --config epydoc.conf
    tar -zcpvf epydoc.tgz epydoc/
    scp epydoc.tgz andresriancho@web.sourceforge.net:/home/project-web/w3af/htdocs/documentation/

And the following commands after connecting to the remote sourceforge shell (ssh -t andresriancho,w3af <at> shell.sourceforge.net create):

    cd /home/project-web/w3af/htdocs/documentation/
    rm -rf epydoc/
    tar -zxpvf epydoc.tgz
    cd epydoc
    rm index.html
    ln -s module-tree.html index.html

# For *nix systems

Back in your dev box we '''create the bz2''' package:

    cd ~/w3af/extras/pkg-generation/
    ./make_bz2.sh 1.0-rc4

After running this command we have a new file named "w3af-1.0-rc4.tar.bz2" in the "pkg-generation" directory. We recommend you to copy this file to "/tmp/", extract it, and run w3af at least once before you upload it to sourceforge.

Finally, we need to **upload the bz2** file to sourceforge's file release system via the project [admin page](https://sourceforge.net/projects/w3af/files/). Please remember to set the new file as the "default download for linux/windows"!

# For Windows

The packaging process for windows is a little more complicated.

 * The first thing to do is checkout the [windows_installer](https://w3af.svn.sourceforge.net/svnroot/w3af/extras/windows_installer/) from our SVN repo.
 * Then install the [NSIS installer](http://nsis.sourceforge.net) and follow the next build notes.

## Build Notes
 * The following directories must be present at the root directory in order to make the installer work:
   * \Graphviz2.24  # Graphviz version may be different
   * \GTK2-Runtime  # At the moment the writing we are using version 2.22
   * \Python26      # py version may be different
   * ..\w3af        # A fresh w3af version downloaded from SVN server (must include .svn directories along the dir. structure)
   * \image         # contains the images that will be embedded in the installer
   * \AddToPath.nsh # NSIS dependency script

 * Shellink plugin must be installed: Decompress **\nsis-plugins\Shelllink.zip** and copy Shellink.dll to Plugins folder in the NSIS installation.

 * Now just simply right click on the w3af-setup.nsi and select "Compile NSIS Script". Wait a few minutes and you'll see the output file look like this: **w3af 1.0 rc6 setup.exe**

## Preparing dependency directories

Needed *only* when you want to upgrade at least one the involved dependencies

 * Graphviz:
   * After installing Graphviz on your machine run the script "dev-portable\copy_graphiz.bat". This will basically copy Graphviz from "Program Files" to the working directory. Feel free to edit the paths in it.
   * GTK2-Runtime:
      * First you should install all the inside prerequisite\py26\gtk\*.exe files (start with gtk2-runtime-xxx-ash.exe)
      * Then decompress the zip files and put the contents inside the created GTK2-Runtime folder.
      * Copy the content of prerequisite\py26\webkit\dlls\*.dll to GTK2-Runtime\bin folder.
      * Be sure to include gtk2_prefs.exe also in GTK2-Runtime\bin as well as the themes folder in GTK2-Runtime\share.
		
   * Python version (2.6.6 when this was written):
      * Install python on your machine.
      * Go through each folder inside prerequisite\py26 and execute the python dependencies installers. First read the '''README.txt''' if exists. Sometimes the dependency will be installed using python's easy_install or maybe you'll need only to copy some files.
      * Finally, run dev-portable\copy_python.bat (Again, feel free to modify the paths at your convenience)

# Community tasks related to a release

Let the community know about this new release!
* Send an email to w3af-users
* Create a new blog entry @ http://www.w3af.org/
* Send an email to full-disclosure
* [Tweet about it](http://www.twitter.com/)