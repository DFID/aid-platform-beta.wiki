### Whats' the aip-beta-platform job
This is the job that is run to build the site.  It is kicked off when you merge code into master. 

### Whats' the aid-platform-site-hook job
This is the job that is run to deploy the latest data and code to the aip beta site. It is kicked off when you hit the deploy button on the admin tool

### I've done a merge or a deploy but can't see any progress
Don't panic, Jenkins picks up at a certain part of the build or deploy process so things will be working away nicely in the background.  You will see the build executer status progress at this stage.  It can take 20 - 30 minutes from merging or deploying the site for this to be picked up within Jenkins.  If things are not progressing after a longer period of time ask around to see another merge was done around the same time as you carried out your merge or deploy.
