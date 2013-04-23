Each country which receives aid from the UK tax payer has some information and general stats. This information appears on the countries summary page. And can be updated via the admin tool of the AIP.

## Adding a new country
So you suddenly have a new country which is about to receive funding or has just received funding. 

1. Check if the country exists.  You can do this by appending the following to the AIP beta url '/countries/XX/, where 'XX' is the two character ISO country code.  If you get the country page and all the information is there as you expect, then everything is OK you don't need to do any more work.
1. Log into the AIP Admin tool. The url, username and password will be provided to you by the AIP administrator
1. Click the "Countries" icon within the Administration section
1. You will see a screen with a full list of countries.  Click on the 'New country' button at the top of the page. 
1. Complete the details and click 'Save'
1. A flag will also need to be added

## Adding/Updating a new flag
1. Ensure the image you have is a .png and scaled to 32x32
1. name the image with the two character ISO country code
1. Place the image in github.  The Flags images can be found under prototyping/source/images/flags

## Updating a countries information
1. Log into the AIP Admin tool. The url, username and password will be provided to you by the AIP administrator
1. Click the "Countries" icon within the Administration section
1. You will see a screen with a full list of countries. Locate your country and click 'Edit'
1. Update the details and click 'Save'

## Deleting a country
1. Log into the AIP Admin tool. The url, username and password will be provided to you by the AIP administrator
1. Click the "Countries" icon within the Administration section
1. You will see a screen with a full list of countries. Locate your country and click 'Delete'

## Deploy the site
After you have added or updated any country information, including their flags, you need to [deploy the site](https://github.com/DFID/aid-platform-beta/wiki/Deploying-the-site) in order to see the changes.

You should also deploy the site if you have deleted a country