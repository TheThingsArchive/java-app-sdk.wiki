## One Time

1.  Install [GNU PG](https://www.gnupg.org/download/).
2.  [Import](https://lists.gnupg.org/pipermail/gnupg-users/2004-July/022930.html) our secret key into your keychain.
3.  Create `~/.m2/settings.xml` with:

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!--
       User-specific configuration for maven. Includes things that should not 
       be distributed with the pom.xml file, such as developer identity, along with 
       local settings, like proxy information. The default location for the
       settings file is ~/.m2/settings.xml 
    -->
    <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
       <servers>
           <server>
               <id>ossrh</id>
               <username>fokkezb</username>
               <password>XXX</password>
           </server>
       </servers>
       <profiles>
           <profile>
               <id>ossrh</id>
               <activation>
                   <activeByDefault>true</activeByDefault>
               </activation>
               <properties>
                   <gpg.executable>gpg2</gpg.executable>
                   <gpg.keyname>E4536054</gpg.keyname>
                   <gpg.passphrase>XXX</gpg.passphrase>
               </properties>
           </profile>
       </profiles>
    </settings>
    ```

4. In the above file set your username and password for https://issues.sonatype.org/
5. In the above file set the `gpg.passphrase` with ours.

## Release

1. Unless you are already on a different branch then the secured `master`, checkout a new `publish/[version]` branch: `git checkout -b publish/[version]`.
2. Bump the `<version>[version]</version>` in `pom.xml`.
3. Run: `mvn clean package deploy`.
4. Add and commit all changes: `git add . && git commit -am "[version]"`.
5. Tag the release with the same version: `git tag [version]`.
6. Push: `git push --set-upstream origin publish/[version]`
7. Create a PR to merge the branch to `master`.
8. Go to: https://oss.sonatype.org/#stagingRepositories
9. On the right search for `thethingsnetwork`
10. Select the result.
11. On the toolbar select `Close` and once that has processed `Release`.
12. Verify the release at: https://oss.sonatype.org/#nexus-search;quick~TheThingsNetwork
13. 🎉

## Notes

* This kind off follows https://dzone.com/articles/publish-your-artifacts-to-maven-central
* Our JIRA ticket: https://issues.sonatype.org/browse/OSSRH-25140