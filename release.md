# Releasing files

<!--
Kmos, stay away from this page. It currently only ment for me (wimpunk). See discussion.

For the others out there: as I'm release ddclient not very often, it became handy to have
some notes howto release ddclient in a proper way so it would be done the same every time.

I'm realising I've made this process to complex. It would be nicer if I just could tag the
repository
-->

  * updating RELEASENOTE
  * upddate ChangeLog: `svn2cl --group-by-day -i`
  * updating version number in ddclient
  * tag the current version in git and push it:

        git tag -a v3.8.2 -m 'Release of version 3.8.2'
        git push origin v3.8.2

  * tagging current version: see [svn book](http://svnbook.red-bean.com/nightly/en/svn-book.html#svn.branchmerge.tags.mkcomplex)

        svn copy https://ddclient.svn.sourceforge.net/svnroot/ddclient/trunk \
          https://ddclient.svn.sourceforge.net/svnroot/ddclient/tags/release-3.8.2

  * Creating bz2 and gz file and tetten:

        cp ChangeLog trunk/release/ddclient-3.8.2
        cp tags/release-3.8.1 trunk/release/ddclient-3.8.2
        cd trunk/release
        # remove unneeded files
        rm -Rf release patches
        # creating archives
        tar -cvzf ddclient-3.8.1.tar.gz ddclient-3.8.1
        tar -cvjf ddclient-3.8.1.tar.bz2 ddclient-3.8.1
  * transfert using project page
  * creating release:

    Release Notes 3.6.5    | 2004-11-24
    ---------------------- | -----------------------
    ddclient-3.6.5.tar.bz2 | 33311 | 0 | Any | .bz2
    ddclient-3.6.5.tar.gz  | 35726 | 0 | Any | .gz
  * update news
  * mail to ddclient-support
  * update freshmeat
  * check wikipages for version number and adding new features if needed
  * [dyndns update](https://www.dyndns.com/developers/listings/3)

# website

  * recentste routers
  * postscript

# rss feeds

  * see https://sourceforge.net/export/rss2_project.php?group_id=116817
