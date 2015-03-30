# Zanata Release Process for Client

This page shows the release process of packages that required by zanata-client.
Since zanata-server also requires most of the packages list here, so it is also an essential part of server release.

## Preparation
If you are new to the release process, you need to do the following:

### 1 GPG Key
You will need a GPG key, and you will need the GPG agent running. You may want to tell the GPG agent to sign without asking temporarily, or else it will ask you over and over. 

#### 1.1 Create a GPG key
To create GPG key in fedora, see http://fedoraproject.org/wiki/Creating_GPG_Keys

#### 1.2 Test GPG agent
You can test your GPG agent with this:

    gpg --clearsign < /dev/null
    gpg --clearsign < /dev/null

If you tell the GPG agent to remember your passphrase, the second invocation of GPG should not ask for it again.

### 2. Register in [SonaType OSSRH](https://oss.sonatype.org/index.html)
Zanata uses [Sonatype OSS Repository Hosting(OSSRH)](http://central.sonatype.org/pages/ossrh-guide.html) to host project binaries, so you need to register in it.

#### 2.1 Create an account at https://issues.sonatype.org/

#### 2.2 Join the org.zanata group.
Contact Zanata team for further information
If you are interested in the how to creating project in SonaType:

* Zanata:: https://issues.sonatype.org/browse/OSSRH-3981
* OpenProps:: https://issues.sonatype.org/browse/OSSRH-3982
* Tennera:: https://issues.sonatype.org/browse/OSSRH-3983

### 3. Configure `~/.m2/settings.xml`
You will need to add your sonatype credentials to `~/.m2/settings.xml`. To get the user token:

1. Login to https://oss.sonatype.org/index.html
2. Go to [Profile page](https://oss.sonatype.org/index.html#profile)
3. On the drowdown text bar, select **User token**
4. Click **Access User Token**
5. Put the user token to `~/.m2/settings.xml`

## Release to SonaType 
After Release to SonaType, it will be deployed to Maven central for a while

Following steps are recommended to run at the directory that is specifically for release process. (i.e. NOT the one you normally develop upon).

We use environment variable `WORK_ROOT` to represent this directory.

    : ${WORK_ROOT:=${HOME}/tmp}
    export WORK_ROOT
    mkdir -p ${WORK_ROOT}

### 1. Obtains/Update zanata-nexus-staging scripts 
They are in zanata-scripts, so run following:

    ## Get  zanata-scripts if you have not
    if [ ! -d zanata-scripts ];then
         git clone git@github.com:zanata/zanata-scripts.git
    fi
    pushd zanata-scripts
    git pull

    ## If zanata-nexus-staging branch exists
    git checkout zanata-nexus-staging
    popd

### 2. Release [Tennera]([https://github.com/zanata/tennera) (Optional)
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-tennera

#### 2.1 Troubleshooting
If it failed before version tag created, run above script again.

If it failed after version tag is created, append option `-r` , i.e.

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-tennera -r

### 3. Release [JGettext]([https://github.com/zanata/jgettext) (Optional)

### 4. Release [OpenProps]([https://github.com/zanata/openprops)(Optional)
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-openprops

The troubleshooting is similar to [Troubleshooting](#21-troubleshooting).

### 5. Release [zanata-parent](https://github.com/zanata/zanata-parent)
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-parent

The troubleshooting is similar to [Troubleshooting](#21-troubleshooting).

### 6. Release [zanata-api](https://github.com/zanata/zanata-api) (Optional)
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-api

The troubleshooting is similar to [Troubleshooting](#21-troubleshooting).

### 7. Release [zanata-common](https://github.com/zanata/zanata-common) (Optional)
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-common

The troubleshooting is similar to [Troubleshooting](#21-troubleshooting).

### 8. Release [zanata-client](https://github.com/zanata/zanata-client) (Optional for server release)

_If you are doing server release and no new client release is required for that server release,
then you can stop here and back to server release steps._

_For Fedora user: install zanata-parent if you have not_
Run:

    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-client

Note you need to upload the generated `bundle.jar` files to oss.sonatype.org manually.
Follow the steps outputted by `zanata-nexus-staging-client`.

#### 8.1 Trouble shooting
1. If the new tag is pushed to github, then run

    ### Skip release step
    export SKIP_RELEASE_PLUGIN=1
    ${WORK_ROOT}/zanata-scripts/zanata-nexus-staging-client

2. otherwise, git reset to previous commit, fix it, and run `zanata-nexus-staging-client` again.


### 9. Close and Release in oss.sonatype.org
See [Release the deployment in sonatype.org](http://central.sonatype.org/pages/releasing-the-deployment.html) for detail explanation.

1. Log in https://oss.sonatype.org/
2. Click "Staging Repositories"
3. Locate and Examine Your Staging Repository. Your staging repository should normally in **Open** State.
4. Close your repository by check your repository and click **close**, this step will take some time.
5. After close successfully, click **release** to release.


Please read [Build Promotion with the Nexus Staging Suite](http://books.sonatype.com/nexus-book/reference/staging.html) in the book Repository Management with Nexus for more information about the Nexus Staging Maven Plugin.


## Release in Fedora
_If you are doing server release, then you can stop here and back to server release steps._

### 1. Preparation
#### 1.1 Obtain commit access of zanata-client and its dependenciees
##### 1.1.1 Apply a [Fedora account](https://admin.fedoraproject.org/accounts/)
##### 1.1.2 Become a packager
##### 1.1.3 Request commit access of zanata-parent, zanata-api, zanata-common, and zanata-client
#### 1.2 Configure for koji build system
Follow the steps in [Using the Koji build system](https://fedoraproject.org/wiki/Using_the_Koji_build_system)

### 2. Release zanata-parent

### 3. Release zanata-api

### 4. Release zanata-common

### 5. Release zanata-client