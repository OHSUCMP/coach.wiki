## Step 1: Merge and test the master branch

COACH changes are completed in a branch and then merged up to master for server testing. Github Actions will create a [Docker image](https://github.com/OHSUCMP/coach/pkgs/container/coach) and a jar when a push to master occurs.

Once the action completes successfully, ssh to coach-dev and do the following:

```
cd /usr/local/public-coach
docker compose pull
sudo systemctl restart coach-docker
```

Update the [Testing Notes](https://github.com/OHSUCMP/coach/wiki/Testing-Notes) document. The new candidate version should go at the top, and you should add testing instructions for the sandbox and other environments. 