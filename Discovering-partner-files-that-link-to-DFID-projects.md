To discover partner files that link to DFID projects, so that we can load the data and make traceability happen!

## Steps to take

### Step 1: Download data in XML from the [IATI Datastore](http://datastore.iatistandard.org/docs/) using the API:

International NGOs ('reporting-org/type="21"'): 
     
     http://datastore.iatistandard.org/api/1/access/activity.xml?transaction_provider-org=GB-1&reporting-org.type=21&limit=500

Private Sector ('reporting-org/type="70"'): 
     
     http://datastore.iatistandard.org/api/1/access/activity.xml?transaction_provider-org=GB-1&reporting-org.type=70&limit=500

### Step 2: Load these files into BaseX on your local machine

### Step 3: Run an XQuery to extract the list of organisations

     let $orgs:= distinct-values(//reporting-org)
     return
     <reporting-orgs>
     {
       for $org in $orgs 
       order by $org  
       return <org>{$org}</org>
     }
     </reporting-orgs>

