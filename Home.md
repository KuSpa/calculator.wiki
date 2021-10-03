This Repo contains a small calculator service that expects a simple formula (+-*/, positive numbers, parentheses) base64 encoded as input and returns the result as JSON.

As the expected load was "low/moderate" I chose python for its simplicity. I used Flask/Gunicorn which should easily be able to handle thousands of requests a second according to their docs.

For the calculator itself, I implemented a custom parser, as `eval(input)`, well, is not that secure^^. However, with this parser, attackers could (to the best of my knowledge) do no more than calculate their taxes with this service.

For the majority, I developed this app in a local python environment. Once I was happy, I added a staging environment on Heroku. As soon as the service behaved as intended, I set up a pipeline to push/promote/mirror the staging branch to the production system. I did this using the Heroku git, however, if this was a serious project I would have involved GitHub to be able to restrain push rights to the production system and include CI. I set up a little CI as an example on GitHub that runs autotests for the calculator itself for a commit (or PR). Furthermore, I allowed merges to the main branch (that represents the staging area) to be only possible if all tests succeeded. Depending on the release cycle one could either automate a mirror from `main`-> `production` or manually promote the branch. 

A feature lifecycle looks like this: `branch feature_branch` -> `pr feature_branch` -> `merge on review and passed CI into staging` -> `roll out feature automatically with next release`