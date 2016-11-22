# Helpful Git Commands #
## Create A New Branch ##
1. git checkout develop

2. git checkout -b FMQ-storynumber-storydescription

3. git push --set-upstream origin FMQ-storynumber-storydescription

## Push Changes to Repo ##
1. git push

    - If git says that it does not have a branch to push to, try git push --set-upstream origin FMQ-storynumber-storydescription instead

## Merge with develop ##
1. git checkout FMQ-storynumber-storydescription

2. git merge --no-ff develop

 - if you are pushing the changes to the online repo, then execute the following the two commands as well

3. git checkout develop

4. git push