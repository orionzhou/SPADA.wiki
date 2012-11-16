## I get an error in running SPADA, why?
First, please make sure you have read the [wiki page](https://github.com/orionzhou/SPADA/wiki), and are using the latest version of SPADA. If you are not sure, just do an update:

    cd spada
    git pull

If the error persists, please post to our [Google Group](https://groups.google.com/forum/#!forum/spada).

## My "conf.txt" file is in conflict, how do I resolve it?
A simple way is to rename your _conf.txt_ and update again, e.g.:

    mv conf.txt conf.txt.bak
    svn update
 
A new _conf.txt_ will be created, then you can manually edit this file using information from the old _conf.txt.bak_.

For more detailed instructions on resolving SVN conflict, check [here](http://www.logicaltrinkets.com/wordpress/?p=178).

## Making error in building GeneWise
If you get this error when making genewise:

    sqio.c:232: error: conflicting types for 'getline'
    /usr/include/stdio.h:653: note: previous declaration of 'getline' was here
    make[1]: *** [sqio.o] Error 1
    make[1]: Leaving directory `/PATH/src/HMMer2'
    make: *** [realall] Error 2

Do this:

    cd wise2.2.0/src/HMMer2
    mv sqio.c sqio.c.bak
    sed 's/getline/getline_new/' sqio.c.bak  > sqio.c

Then:
    cd ..
    make all
