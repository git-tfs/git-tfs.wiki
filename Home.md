git-tfs is a two-way bridge between TFS and git, similar to git-svn.
It fetches TFS commits into a git repository, and lets you push your updates back to TFS.

## Get git-tfs

Either [[download a binary|https://github.com/spraints/git-tfs/downloads]], or build from source:

    cd where\you\keep\your\code
    git clone git://github.com/spraints/git-tfs.git
    cd git-tfs
    msbuild GitTfs.sln
    set PATH=%PATH%;%cd%\GitTfs\bin\Debug

The last step adds git-tfs.exe to your path. If you download a package, you'll need to complete this step, too.

## Use git-tfs

    cd where\you\keep\your\code
    git tfs clone http://tfs:8080/tfs/DefaultCollection $/some_project
    # wait for a while, or, if you're impatient:
    git tfs quick-clone http://tfs:8080/tfs/DefaultCollection $/some_project
    cd some_project
    git log # shows your TF history, unless you did quick-clone
    tf history # error: no workspace
    # do work, just using git
    git tfs fetch # gets latest from TF to the branch tfs/default
    git tfs shelve MY_AWESOME_CHANGES

## More information

Check out the [[README|https://github.com/spraints/git-tfs#readme]].

If you're migrating a TFS server from 2008 or 2005 to 2010, you might want to [[Specify Alternate TFS URLs]].