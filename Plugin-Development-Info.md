If you want to develop on this plugin you can simply fork the repository and create your changes in a branch and commit the branch and open a pull request to merge the changes into the plugin.

## Wordpress SVN.

To make a Wordpress plugin easily accessible for Wordpress users it's best to host the plugin in Wordpress' Subversion repository. This plugin is also in that repository, but we also have this Github repo to facilitate colaboration and to improve issue tracking.

## Mirroring to the Wordpress SVN.

We made the choice to keep git and svn separate and not use _git-svn_. This means that the initial setup for commiting to both repositories is a bit different. Here's how to set it up.

First clone the GitHub repository.

```bash
git clone git@github.com:jwplayer/wordpress-plugin.git
```

Now checkout the assets directory of our plugin into a temporary directory:

```bash
svn co http://plugins.svn.wordpress.org/jw-player/assets assets-tmp
```

Do the same for the trunk.

```bash
svn co http://plugins.svn.wordpress.org/jw-player/trunk trunk-tmp
```

Now copy the .svn and .svnignore files from both svn checkouts into the git clone:

```bash
mv assets-tmp/.svn assets-tmp/.svnignore wordpress-plugin/assets/
mv trunk-tmp/.svn trunk-tmp/.svnignore wordpress-plugin/jw-player/
```

And finally remove the temporary directories.
```bash
rm -rf assets-tmp trunk-tmp
```

That's it.


