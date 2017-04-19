# How to deploy

## Step 1: Add the azure remote to git

```bash
git remote add azure https://sparkclips@sparkclips.scm.azurewebsites.net:443/sparkclips.git
```

## Step 2: Push to master branch to the azure remote

```bash
git push azure master
```

**NOTE:** You will be prompted for the username and password. There are *not* your personal username and password.

Check the pinned post in our Slack team's private channel for the secret credentials.

## Step 3: Check it out

http://sparkclips.azurewebsites.net/