# Helpful Git Commands #
## Create A New Branch ##
git checkout develop

git checkout -b FMQ-storynumber-storydescription

git push --set-upstream origin FMQ-storynumber-storydescription

## Push Changes to Repo ##
git push

- If git says that it does not have a branch to push to, try git push --set-upstream origin FMQ-storynumber-storydescription instead

## Merge with develop ##
git checkout FMQ-storynumber-storydescription

git merge --no-ff develop

 - if you are pushing the changes to the online repo, then execute the following the two commands as well

git checkout develop

git push