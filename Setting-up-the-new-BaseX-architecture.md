The new architecture uses three modules:
- **synchroniser** - puts all the data in a BaseX repository, synchronised on a regular schedule
- **api** - API layer to pull the data from the repository
- **site** - site pages

This page describes the steps to set up a version of the new architecture on a Development machine:

### Clone the environment
Create a new folder on your machine, call it something like devtracker-new and cd into that directory, then clone the aid-platform-beta repository into that folder
    
    mkdir devtracker-new
    cd devtracker-new
    git clone https://github.com/DFID/aid-platform-beta.git
    cd aid-platform-beta
    
### Checkout the `pipeline-refactor` git branch

    git checkout pipeline-refactor

### Start the synchroniser application

    cd research/pipeline/synchroniser/
    ./sbt run

This should start the synchroniser app successfully. You should then see the synchroniser app starting to crawl the IATI Registry and bring back data.

_Note:_ It may not start because of a compile error with `java.nio.file`. If that is the case, check your java version (using `java -version`), and upgrade if it is not JDK 1.7 or above.

### Start the API application
In a new Terminal tab, start the API application by:

    cd research/pipeline/api
    ./sbt run

You should now be able to query the API directly:

    # to get the API routes
    http://localhost:9000/api/
    
    # to get all the countries and their descriptions
    http://localhost:9000/api/countries