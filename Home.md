As of August, 2017, a Minimum Viable Product (MVP) version of the TopicQuests Portal is under development, with the following technology stack:
* ElasticSearch database
* Back-end middleware: [backside-servlet-ks](https://github.com/topicquests/backside-servlet-ks), Java-based
* Front-end server-side: TQPortalKS, Javascript/Node/Express based (soon to get some React code)
* Client: browser

The following instructions for installing and getting under way with the system are Macintosh-based - please amend/add as appropriate for installing on a PC.

# Installing TQPortalKS and its dependencies

## Elastic Search
Requirement: Java 8.

ElasticSearch version: 2.4

The simplest Macintosh install of Elastic Search uses [brew](https://brew.sh):

    $ brew update
    $ brew install elasticsearch

You can also specify a specific version of Elastic Search to install ([this page](http://effectif.com/mac-os-x/installing-specific-version-of-homebrew-formula) might help).

This will result in something like the following (in example below, "szpak" is my username):

    Data:    /usr/local/var/elasticsearch/elasticsearch_szpak/
    Logs:    /usr/local/var/log/elasticsearch/elasticsearch_szpak.log
    Plugins: /usr/local/opt/elasticsearch/libexec/plugins/
    Config:  /usr/local/etc/elasticsearch/
    plugin script: /usr/local/opt/elasticsearch/libexec/bin/elasticsearch-plugin

    To have launchd start elasticsearch now and restart at login:
      brew services start elasticsearch
    Or, if you don't want/need a background service you can just run:
      elasticsearch

To check the Elastic Search version:

    $ elasticsearch -version
    Version: 2.4.5, Build: c849dd1/2017-04-24T16:18:17Z, JVM: 1.8.0_131

Once this is installed, go to Terminal/iTerm, open a tab/window, and give the elasticsearch command (directory doesn't matter):

`$ elasticsearch`

This starts Elastic Search on port 9200.

To terminate, use Control-C.

### Windows Notes

An alternative for Windows is to visit https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-6 and download the latest in the 2.4 series (Note: we do not run the 5+ or 6+ versions yet). Just download the zip, open it, and boot it as is.

Note that if you install ElasticSearch in a directory which has security properties, you might run into  problems booting. ElasticSearch does not want you to run it as root.

## backside-servlet-ks

Requirements: Java 8, Maven

To install Maven on Mac:

    $ brew update
    $ brew install maven

Bring the backside-servlet-ks project down locally (assuming you have a top-level directory called github):

    $ cd /github
    $ git clone https://github.com/topicquests/backside-servlet-ks.git

Build the project:

    $ cd backside-servlet-ks
    $ mvn clean install -Dgpg.skip -DskipTests

To run it, first make sure that Elastic Search is running, and then

`$ ./run.sh`

(On Windows, run.bat)

Backside-servlet-ks will run on port 8080. 

When it boots, it will take a while to configure ElasticSearch with the core topic map, and configure the user database with the default admin.

Building this platform with maven leaves a *fat jar* in the /target directory. The run.bat and run.sh scripts work directly from that. But, it's advised not to boot the system until you have worked through the configuration settings. See the *Setup* page in this wiki for more on that.

Note that you will be configuring a default admin email and password. They do not represent any particular person, but could. When you later boot TQPortal, you will authenticate with the default admin credentials in order to set yourself, as owner, to admin credentials.


## TQPortalKs

Requirement: [Node](https://nodejs.org/) must be installed on your system ([short tutorial](https://nodesource.com/blog/installing-nodejs-tutorial-mac-os-x/) for Mac if you need it).

Bring the TQPortalKS project down locally:

    $ cd /github
    $ git clone https://github.com/topicquests/tqportalks.git

Build the project and install dependencies:

    $ cd TQPortalKS
    $ npm install

To run it, make sure that both Elastic Search and backside-servlet-ks are running, and then

`$ node app.js`

The front end will now be running on port 3000.

It is useful to configure the system before first booting it. See the *Setup* page in this wiki for more.


## Browser

With Elastic Search, backside-servlet-ks, and TQPortalKS running, you can now access the system by pointing your browser to localhost:3000.

### Registering and Signing In

The config.json file in TQPortalKS is set by default to allow anyone to register and then sign in. This is controlled by the line:

    "invitationOnly": false,

Setting that to true means that the portal Admin needs to add a prospective user's email to an invite list before they can successfully register.