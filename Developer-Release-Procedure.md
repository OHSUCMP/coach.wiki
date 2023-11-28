## Step 1: Merge and test the master branch

COACH changes are completed in a branch and then merged up to master for server testing. Github Actions will create a [Docker image](https://github.com/OHSUCMP/coach/pkgs/container/coach) and a jar when a push to master occurs.

Once the action completes successfully, ssh to coach-dev and do the following:

```
cd /usr/local/public-coach
docker compose pull
```

Make any necessary changes to application.properties at /usr/local/public-coach/docker_data/coach. You only need to make changes here if you need to override values that differ from the source application properties file at src/main/resources in the COACH repository.

```
sudo systemctl restart coach-docker
```

Update the [Testing Notes](https://github.com/OHSUCMP/coach/wiki/Testing-Notes) document. The new candidate version should follow [semantic versioning principles](https://semver.org/) and should go at the top of the page. Add testing instructions for the sandbox and other environments. Let the OHSU team know the sandbox is ready for testing, and provide a deadline of one week for completion. **During this time, no additional commits should be made to master except bug fixes.** (Epic team will not need notification at this point, but we might want to include other sites if they want to test.) If bugs are found, repeat this step with new commits to master.

## Step 2: Release COACH and deploy to POC

Once sandbox testing is complete, make a release for POC. Edit the COACH pom version to match the new release version. (e.g. Change 1.4.0-SNAPSHOT to 1.4.0). Commit and push to master. Draft a new release at this [link](https://github.com/OHSUCMP/coach/releases/new).

Under "Choose a Tag", type in the new release version and select 'Create a new Tag':

<img src="https://github.com/OHSUCMP/coach/blob/master/images/create-a-new-tag.png" width="50%"></img>

Provide a release name following this format:

```
COACH Version 1.4.0
```
Press the "Generate Release Notes" button to populate the change information. Additional notes should also be added here if there are breaking changes. For example, for release 1.4.0, which includes changes to the REDCap integration, the changes to application.properties should be documented here.

Publish the release. Once Github actions have completed, update the COACH pom to a new snapshot version assuming only patches will be needed (e.g. 1.4.1-SNAPSHOT) and commit and push to master. This version does not have to match what the next release version will actually be. Make your best guess, then adjust the version in your next release if more than patches were done.

To deploy the release to POC, ssh to coach-dev and do the following, checking out a new branch for the tagged release:

```
cd /usr/local/coach/coach
git pull
git checkout tags/v1.4.0 -b v1.4.0
```
Make any necessary changes to application.properties at /usr/local/coach/conf/coach. This file is used IN PLACE of the application properties file at src/main/resources in the COACH repository, so all key/value pairs must be present. Then restart:

```
sudo systemctl restart coach-forking
```

Update the [Testing Notes](https://github.com/OHSUCMP/coach/wiki/Testing-Notes) document if needed, and let the team know that POC is ready for testing. This communication should include the Epic team. If additional bugs are found, make changes to the repository and start the process over with sandbox testing.

## Step 3: Deploy to Production

Once the sandbox is thoroughly tested, push the release to production. This will be essentially the same process as the POC deployment. Check out the tagged version of the release. Update the application properties file for production, which may have different settings than POC. Restart the app. This may need to be timed after hours to avoid interruption. If there are additional things that require production testing, update the notes and let all parties know, including other sites.


