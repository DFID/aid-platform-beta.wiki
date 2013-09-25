The new architecture uses three modules:
- **synchroniser** - puts all the data in a BaseX repository, synchronised on a regular schedule
- **api** - API layer to pull the data from the repository
- **site** - site pages

## Steps to build a new page

### Step 1: Analyse the page you're building

Have a look at the page (both the page.html.erb file and the actual page in DevTracker) and note down all the data elements needed.

Remember to look at the data needed by the partials - much of this data may come from the project. 

### Step 2: Build the XQuery elements needed to retrieve the data from BaseX

Build and test the XQuery code in BaseX client.

Add the XQ file to the folder `api/app/conf/xq` - this holds all the XQ queries to extract the data in XML from BaseX.

A good example is (insert documents XQ)

### Step 3: Start building the pages API to pull back all the data

`api/app/controllers/PagesAPI.scala` - API method calls defined

`api/app/controllers/PagesData.scala` - defines the data structures to be returned (in JSON) from an API call



### Do any data manipulation needed in the Aggregator.scala

`api/app/controllers/Aggregator.scala`

### Wire up the API call to the site pages

`lib/api/country_api_client.rb` Creates objects referencing the JSON objects. Makes it much easier to wire up the pages. This
- calls the API
- creates objects 



`<pagename>.html.erb` pages call the objects referenced in the 

`config.rb` is now cut down to be much lighter.

