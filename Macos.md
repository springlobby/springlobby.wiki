# Compile On Mac

## Getting Spring

Follow this guide: http://springrts.com/wiki/Spring_on_MacOSX

## Getting dependecies

If you installed Spring from the above guide you should have installed almost all things required for SpringLobby, with the exception of wxWidgets and some "optional deps":http://springlobby.info/projects/springlobby/wiki/InstallFromSource#Optional

### Getting wxWidgets

The version in Macports does -- at the time of writing -- not even compile, so we need to get a development version from SVN. The latest SVN revision was broken for me, YMMV. r62866 is reported to be working.
<pre>
mkdir wxWidgets
cd wxWidgets
svn co -r 62866 http://svn.wxwidgets.org/svn/wx/wxWidgets/trunk/ .
</pre>

Since we use the SVN version we need to generate makefiles, and Snow Leopard Requires that we use the Cocoa version:
<pre>
./autogen.sh
mkdir builddir
cd builddir
../configure --enable-unicode --with-osx_cocoa
make
</pre>

If all went well you can now run @sudo make install@ to finish of.

Mac OS X includes its own broken version of wx, so we need to rename wx-config and wxrc so that SpringLobby will find our fresh version.
<pre>
sudo mv /usr/bin/wx-config /usr/bin/wx-config28
sudo rm /usr/bin/wxrc #this is actually a symlink to /usr/bin/wxrc-28
</pre>

## Getting SpringLobby

SpringLobby version 0.63 did not compile on my computer. Unless there is a new version you might want to use the fixed version by BrainDamage.

We're going to get the latest git revision and pull in the fixes made by BrainDamage:
<pre>
git clone git://springlobby.info/git/buildbot/springlobby.git
cd springlobby
git remote add bd git://springlobby.info/git/BrainDamage/springlobby.git
git pull bd master
</pre>

## Building SpringLobby

Building is nothing special, but often fails, and if it does, you can return to "Getting wxWidgets" and start all over again, changing things like one tiny parameter.
You can try to build with support for torrent, sound and translate on, but I found it very problematic, so left them off.
<pre>
mkdir builddir
cd builddir
cmake .. -DOPTION_TORRENT_SYSTEM=OFF -DOPTION_TRANSLATION_SUPPORT=OFF -DOPTION_SOUND=OFF
make
</pre>


## Snow Leopard:

Active forum thread with install instructions: http://springrts.com/phpbb/viewtopic.php?f=65&t=23455

The latest wxWidgets beta (2.9.x) seems now to compile correctly under Snow Leopard, though getting springlobby to work with it is a dreadful nightmare. That's as far as I get for now:

* download the latest wxWidgets via svn (the Mac OS port is under active - almost daily - change). I'm using svn version 1.6.5 (shipping with Mac OS).
* if you want springlobby to start, you'll have to edit the wxWidgets/src/common/wincmn.cpp file, and hack function wxWindowBase::GetFont() as follows:
<pre>
//    if ( !m_font.IsOk() )
//    {
//        wxASSERT_MSG( !m_hasFont, wxT("we have invalid explicit font?") );
        wxFont font = GetDefaultAttributes().font;
        if ( !font.IsOk() )
            font = GetClassDefaultAttributes().font;
        return font;
//    }
//    else
//        return m_font;
</pre>
* configure wxWidgets as follows:
<pre>
./configure --with-cocoa --with-macosx-version-min=10.6 --enable-debug-gdb --enable-debugreport  --without-subdirs
</pre>
(the 3 last flags are not necessary, though the 2 former may be useful if you feel like sending us debug info, while the latter should reduce build time substantially by not generating demos and samples)
* run a @make@ (better use the -jX option to run some stuff in parallel, just replace X by the number of cpu cores you have. Even with this it takes a *long* time, trust me, e.g. 20 minutes on a Late 2007 C2D 2GHz MBP).
* Once built (hurray!), make sure to tell springlobby where to find your wx install (open CMakeCache.txt and set wxWidgets_CONFIG_EXECUTABLE:FILEPATH=/your/path/to/wxWidgets/wx-config, or pass this variable whilst calling cmake, using the '-D' switch).
* Get the osx branch of SpringLobby, which should build both springlobby and springsettings apps fine.
* You may now run the springlobby.app, and will receive several on-screen assertion errors, most of which you can discard using the "Cancel" button.
* Once (if) you (manage to) get to the main interface, you should be able to connect to the lobby server, launch a local game or type commands in the server console.
* Current issue: any command attempting to open a new window (e.g. a /join #channel) will crash the app, for some weird pointer-not-being-freed error. Therefore if you set springlobby to automatically join your favorite channel on startup, you might be frustrated by seeing it crash right after startup... you've been warned
* Disclaimer: this is work in progress, a lot remains to be done, but we're finally getting somewhere... stay tuned !

### Random Mac related issues


*** if no application bundle is build SpringLobby is unable to get focus. AFAIK it is a "feature" of [[MacOS]] X and apple's permanent wontfix.
*** there's no wxToggleButton in wxCarbon (yet?)
*** unitsync loading is a big issue

### The other wiki page...

[[CompileOnMac]] delete/keep/merge/link?

*We welcome anybody who has tried building SpringLobby on Mac to add to this page.*