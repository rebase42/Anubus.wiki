### Branches
There are 2 main branches in the Anubus repo
* master
* upstream

The -master- branch will be the one where all the forward versioned Azure Service Bus changes are implemented for Anubus.

The -upstream- branch will be our local mirror of Nimbus/master. i.e. If there are bug fixes or features pushed to Nimbus/master by the Nimbus contributors, we will pull them down into Anubus/upstream, and then merge them into Anubus/master.

e.g. Nimbus/master -> Anubus/upstream -> Anubus/master

If we want to make any changes or bug fixes to Nimbus proper, we will do this in Anubus/upstream, and then submit a pull request to Nimbus for merging our changes upstream.

i.e. Nimbus/master <- Anubus/upstream

Anubus/master should never be merged into Anubus/upstream.

i.e. Anubus/upstream |< Anubus/master

So at a high level, the commit flow would look like this:

Nimbus/master <-> Anubus/upstream -> Anubus/master

To pull the latest version of Nimbus/master into Anubus/upstream, do the following (in the Anubus repo):
* git checkout upstream (make sure you pull the latest version)
* git pull https://github.com/NimbusAPI/Nimbus.git master

To get those same changes into Anubus/master, do the following (in the Anubus repo):
* git checkout master (make sure you pull the latest version)
* git merge upstream