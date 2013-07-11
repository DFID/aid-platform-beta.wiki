## High Level Description

The Dev Tracker platform aims to provide transparent access to 

- UK Aid Spend from Reporting Organisations down to the recipient regions & countries in a visual manner
- access to all IATI data via the API

## Architecture Overview

The currently deployed solution looks roughly like this,

![As Is](http://farm8.staticflickr.com/7395/9262281696_c36fc5cd5a_c.jpg)

There are some problems with the current solution due to a high level of technical debt.  Some technologies have become less useful as the architecture evolved and are causing performance bottle necks and needless complexity.

There is an ongoing process of architectural refactoring to reduce this debt and complexity by automating as much of the process as possible and reducing the amount of data transformation required.  The new vision looks like this,

![To Be](http://farm4.staticflickr.com/3799/9262283434_bd6281c8f8_c.jpg)

Or from a slightly different point of view,

![To Be](http://farm8.staticflickr.com/7371/9260441601_20f62c68ae_c.jpg)

## Data Flow

The admin site is the main control point for the system.  This set of steps covers what needs done on a new/fresh machine.

- Admin user logs into the 
- User selects Organisation sources by first loading them (Refresh Sources) and then selecting them and hitting save
- User does the same for activity sources
- User updates the CMS content (country/region names etc.) - this data will already be seeded from the migration step of the install but there may be extra changes if the user desires.
- Select "Load Data".  This downloads, validates and loads selected Org/Activity sources into Neo4J/Mongo, indexes the data for search purposes and exposes the new data via the APi
- After the data is fully loaded the user can select to "Deploy the Site" - this process takes data aggregated into Mongo and builds the static site.
- Once the site is generated it is committed to the `aid-platform-site` repo and eventually Jenkins will trigger an update - and deploy the site into the root of Apache.

Some basic data flow visualisations

### As Is Flow

![As Is](http://farm4.staticflickr.com/3815/9262710324_17e8bd4a94_c.jpg)

### To Be Flow

![To Be](http://farm8.staticflickr.com/7307/9262711004_d57ac19080_c.jpg)