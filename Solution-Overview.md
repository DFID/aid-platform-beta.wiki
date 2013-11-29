## High Level Description

The DevTracker platform aims to provide transparent access to 

- UK Aid Spend from Reporting Organisations down to the recipient regions & countries in a visual manner
- access to all IATI data via the API

## Architecture Overview

The currently deployed solution looks roughly like this,

![As Is](http://farm8.staticflickr.com/7395/9262281696_c36fc5cd5a_c.jpg)

## Data Flow

The admin site is the main control point for the system.  This set of steps covers what needs done on a new/fresh machine.

- Admin user logs into the admin functionality
- User selects Organisation sources by first loading them (Refresh Sources) and then selecting them and hitting save
- User does the same for activity sources
- User updates the CMS content (country/region names etc.) - this data will already be seeded from the migration step of the install but there may be extra changes if the user desires.
- Select "Load Data".  This downloads, validates and loads selected Org/Activity sources into Neo4J/Mongo, indexes the data for search purposes and exposes the new data via the APi
- After the data is fully loaded the user can select to "Deploy the Site" - this process takes data aggregated into Mongo and builds the static site.
- Once the site is generated it is committed to the `aid-platform-site` repo and eventually Jenkins will trigger an update - and deploy the site into the root of Apache.

Some basic data flow visualisations

### As Is Flow

![As Is](http://farm4.staticflickr.com/3815/9262710324_17e8bd4a94_c.jpg)

## Architecture layers
Three key layers to the architecture.

The current architecture contains the following elements:

### Content Management System (CMS) `src/platform/modules/admin`
The CMS admin is a user friendly approach to defining what IATI XML files should be loaded as well as providing an area to add static descriptions to countries and regions. 

### Loader and Aggregator `src/platform/modules/loader`
The loader pulls in the IATI XML data and loads it into the data stores of the API and Search.

The application uses two data stores:

* Neo4J - this graph database stores all the IATI XML data in nodes that match the IATI XML structure. This is then interrogated by the Aggregator.
* Mongo - the Aggregator moves data from the Neo4J graph database into a set of Mongo tables that match the key data structures we need for the site, in particular:
    * db.projects - DFID projects
    * db.other-org-projects - projects for other UK government departments
    * db.funded-projects - partner projects (traceability)

### Searcher `src/platform/modules/search`
Provides faceted, fuzzy searching of loaded IATI data using Elastic Search. This is only available to the Platform and not through the API. The rationale for doing this is that it is very much geared towards the aid-platform format rather than arbitrary API calls. 

### API
IATI Data API built against the working draft of the IATI API Standards.

### Site `src/platform/site`
The aid platform uses a set of Ruby templates to generate a static site that can be hosted on any provider. Data is taken from the Mongo database.

 