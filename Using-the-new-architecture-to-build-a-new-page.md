The new architecture uses three modules:
- **synchroniser** - puts all the data in a BaseX repository, synchronised on a regular schedule
- **api** - API layer to pull the data from the repository
- **site** - site pages

## Steps to build a new page

### Start building the pages API to pull back all the data

`api/app/controllers/PagesAPI.scala` - API method calls defined

`api/app/controllers/PagesData.scala` - defines the data structures to be returned (in JSON) from an API call

### Build the XQuery elements needed

`api/app/conf/xq` - holds XQ queries to extract the data in XML from BaseX

Test XQ code in BaseX client.

### Do any data manipulation needed in the Aggregator.scala

`api/app/controllers/Aggregator.scala`

### Wire up the API call to the site pages

`lib/api/country_api_client.rb` Creates objects referencing the JSON objects. Makes it much easier to wire up the pages. This
- calls the API
- creates objects 



`<pagename>.html.erb` pages call the objects referenced in the 

`config.rb` is now cut down to be much lighter.


