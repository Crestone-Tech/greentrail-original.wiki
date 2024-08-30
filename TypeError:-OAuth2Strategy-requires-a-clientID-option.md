Problem: when you try to start the server, it fails like this
image

Steps to reproduce the problem
Start the server, probably like this:

cd to root of server
npm run start
Problem
The OAuth code needs some values in order to initialize. These are usually set in environmental variables, either

Local Machine in the .env file
On a deployment platform such as Render in the Environmental Variables feature
See below for the [settings that OAuth is looking for](https://github.com/ChacalaGT/Greentrail/wiki/TypeError:-OAuth2Strategy-requires-a-clientID-option#OAuth-Variables)

Probable Cause
On your local machine

If you have just downloaded/cloned the repo, you likely do not have a .env file because it is ignored by Git

verify you have the file
if you don't have it, copy the example .env file (don't delete it) like this: cp .env.EXAMPLE .env
WARNING if you rename .env.EXAMPLE, Git will think that you want to delete it from the repo. Don't do that =)
On a platform like Render

in your deployment settings, find the Environmental Variables
add/fix the missing variable(s)
OAuth needs these settings
GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET

EXPRESS_SECRET
See .env.EXAMPLE for appropriate values