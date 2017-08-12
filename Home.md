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

The simplest install of Elastic Search uses [brew](https://brew.sh):

`$ brew install elasticsearch`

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

To terminate, use Control-C.

## backside-servlet-ks

## TQPortalKs

## Bringing up the Front End

### Registering and Signing In