## Step 1: Merge and test the master branch

COACH changes are completed in a branch and then merged up to master for server testing. Github Actions will create a [Docker image](https://github.com/OHSUCMP/coach/pkgs/container/coach) and a jar when a push to master occurs.

Once the action completes successfully, ssh to coach-dev and do the following:

```
cd /usr/local/public-coach
docker compose pull
sudo systemctl restart coach-docker
```

Update the [Testing Notes](https://github.com/OHSUCMP/coach/wiki/Testing-Notes) document. The new candidate version should go at the top, and you should add testing instructions for the sandbox and other environments. Let the team know the sandbox is ready for testing.

## Step 2: Release COACH and deploy to POC

Edit the pom version to match the new release version. (e.g. Change 1.4.0-SNASHOT to 1.4.0). Commit and push to master. Draft a new release at this [link](https://github.com/OHSUCMP/coach/releases/new).

Under "Choose a Tag", type in the new release version and select 'Create a new Tag':

![Create a New Tag](https://github.com/OHSUCMP/coach/blob/master/images/create-a-new-tag.png | width=50)


