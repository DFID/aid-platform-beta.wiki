The new architecture uses three modules:
- **synchroniser** - puts all the data in a BaseX repository, synchronised on a regular schedule
- **api** - API layer to pull the data from the repository
- **site** - site pages

This page describes the steps to set up a version of the new architecture on a Development machine:

_Note:_ This version is still in the early Alpha stages of development and is remarkably unstable!

### Clone the environment
Create a new folder on your machine, call it something like devtracker-new and cd into that directory, then clone the aid-platform-beta repository into that folder
    
    mkdir devtracker-new
    cd devtracker-new
    git clone https://github.com/DFID/aid-platform-beta.git
    cd aid-platform-beta
    
### Checkout the `pipeline-refactor` git branch

    git checkout pipeline-refactor

### Start the Synchroniser application

    cd research/pipeline/synchroniser/
    ./sbt run

This should start the synchroniser app successfully. You should then see the synchroniser app starting to crawl the IATI Registry and bring back data.

_Note 1:_ The JVM may not start because of errors like:

    Invalid maximum heap size: -Xmx4g
    The specified size exceeds the maximum representable size.
    Could not create the Java virtual machine.

To solve this, edit the `sbt` file to adjust the value of `-Xmx` to what your system can support. In Ubuntu, you can find your memory sizes using `cat /proc/meminfo`.

_Note 2:_ sbt may not fully compile because of an error with `java.nio.file`. If that is the case, check your java version (using `java -version`), and upgrade if it is not JDK 1.7 or above. See <http://openjdk.java.net/install/> for instructions on updating OpenJDK.

### Start the API application
In a new Terminal tab, start the API application by:

    cd research/pipeline/api
    ./sbt run

_Note 3:_ You may need to adjust memory settings in sbt - see note 1 above.

You should now be able to query the API directly:

    # to get the API routes
    http://localhost:9000/api/
    
    # to get all the countries and their descriptions
    http://localhost:9000/api/countries

### Start the Site application
Wait until some of the DFID files have loaded in the Synchroniser, then in a new Terminal tab, start the Site application by:

    cd research/pipeline/site
    bundle exec middleman
    # I found that you may need to run the middleman as sudo - but investigation under way

### Now start developing
Now that you've got an environment set up with all three applications running, you can start [developing more pages](wiki/Using-the-new-architecture-to-build-a-new-page)...good luck!