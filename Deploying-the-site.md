To see any data or code changes you will need to deploy the site

1. Log into the AIP Admin tool. The url, username and password will be provided to you by the AIP administrator.
1. Navigate to the AIP Admin tool landing page
1. Click on the "Deploy site" button.  
1. You will be asked for a password.  This is the same as the password used to log into the admin tool
1. The deploy can take 30 - 40 minutes.  You can check on the status of the deploy via Jenkins [**JA NOTE**: how do I do this?]
1.  Check GitHUB https://github.com/DFID/aid-platform-site (when the aip-platform-site repo gets updated, the live site is around 5-10 mins from finishing)
1.  Check the map, a project page, a country page, check GPAF 202035, check GB-CHC-1127488-IN restless Development)

## FAQ's
### The site is deployed but I can't see my changes
Do a refresh of the page on the site. If your changes are still not appearing, check that middleman is building correctly by running the "bundle exec middleman build" command on your local environment. If there are errors, correct these.  Once merged into master deploy the site again.  
### Can I push to master when deploying the site
If this happens the deploy will be cancelled.  Wait until the build is completed and deploy the site again.  You can check the status of the build via Jenkins 