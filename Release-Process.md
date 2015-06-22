To release a new version of Microbrowser:

1. Tag the release:

        mvn release:clean release:prepare

1. Build and deploy the release:

        mvn release:perform -Darguments=-Dgpg.passphrase=<passphrase>

1. [Close and release the Nexus staging repository](http://central.sonatype.org/pages/releasing-the-deployment.html)

1. Wait for sync to central (every two hours)