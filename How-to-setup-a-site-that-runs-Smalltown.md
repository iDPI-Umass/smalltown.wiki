There are three steps to setting up a site that runs Smalltown:
1. [Deployment](#deployment)
1. [Initial migration to Smalltown](#initial-migration-to-smalltown)
1. [Development environment](#development-environment)

After finishing steps one and two, you should have a live site that runs Smalltown. If that's all you want, then you're finished! But if you want to make custom changes to your site, step three will walk you through how to set up a development environment.

## Deployment

Follow the [official Mastodon guide](https://docs.joinmastodon.org/user/run-your-own/), or [this guide by Alex Gleason](https://blog.alexgleason.me/fediverse-guide/) to deploy Mastodon. Alex Gleason's guide may be a better resource, especially for administrators with less experience, as it walks through how to deploy using a 1-click install from Digital Ocean, which makes deploying a site much easier. After this step, you should have a live site that is running Mastodon.

## Initial migration to Smalltown

Assuming you are running Mastodon 3.4.0 (you have the `v3.4.0` tag checked out in git and a git log shows your most recent commit is `4c7efdba402b6b8ee0363b6f1dc2c202303d7623`).

To begin, switch to the `mastodon` user and navigate to the Mastodon root directory:
```
su - mastodon
cd /home/mastodon/live
```
First, check that you're on the v3.4.0 tag:
```
git describe --tags 
```
The output should be:
`v3.4.0`

Next, add the Smalltown Github repo as a remote called `smalltown` and make a branch off of `v3.4.0` for your new, modified installation. Then, switch to that new branch.
```
git remote add smalltown https://github.com/chandrn7/civic-logic.git
git branch smalltown-vx.x.x
git checkout smalltown-vx.x.x
```
Next, fetch the `vx.x.x tag` from the Smalltown Github repo and merge it into the current branch.
```
git fetch smalltown
git merge vx.x.x
```
Now, run a database migration:
```
RAILS_ENV=production bundle exec rails db:migrate
```
Next, precompile your static assets:
```
RAILS_ENV=production bundle exec rails assets:precompile
```
And restart your Mastodon services. That should be everything! You should have a live site that is running Smalltown now!
```
systemctl restart mastodon-sidekiq systemctl reload mastodon-web systemctl restart mastodon-streaming
```

## Development environment

Here's the [official Mastodon guide to setting up a development environment](https://docs.joinmastodon.org/dev/setup/). We didn't find it very useful, so here's what we use:

### Step 1: Download Vagrant and VirtualBox

[Instructions on how to download Vagrant](https://www.vagrantup.com/downloads). 

<img src="https://user-images.githubusercontent.com/25374112/122801828-a037c600-d292-11eb-8ce0-56a3daa81401.png" width="60%" height="60%">

[Instructions on how to download VirtualBox](https://www.virtualbox.org).

<img src="https://user-images.githubusercontent.com/25374112/122802031-e2f99e00-d292-11eb-859a-699aa5cef0ca.png" width="60%" height="60%">

### Step 2: Clone Smalltown Github repo
```
git clone https://github.com/chandrn7/civic-logic.git
```

### Step 3: Provision VirtualBox
Make sure you're in the root folder of your local Smalltown repo.

First, provision the VirtualBox:
```
vagrant up
```
Next, start the VirtualBox:
```
vagrant ssh -c "cd /vagrant && foreman start
```
You should now be able to access the site at `http://localhost:3000`.



### Miscellaneous

All code changes on your local repo are mirrored on the VirtualBox in the `/vagrant` folder.

If you want a blank slate, re-provision the server by running:
```
vagrant provision
```

Sometimes you may have to restart the server for changes to take effect. Ctrl-C and then running `vagrant ssh -c "cd /vagrant && foreman start` should suffice.

To run database migrations, you have to SSH into the VirtualBox and run the appropriate commands.