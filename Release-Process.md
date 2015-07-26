To release a new version of Microbrowser:

1. Tag the release:

        mvn release:clean release:prepare

1. Build and deploy the release:

        mvn release:perform -Darguments=-Dgpg.passphrase=<passphrase>

1. Wait for [Sonatype OSSRH](http://central.sonatype.org/pages/ossrh-guide.html) to sync to central (every ten minutes)