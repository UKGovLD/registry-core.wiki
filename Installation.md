## Obtaining the application

The registry-core application runs as a web application archive (war) under standard sevlet containers such as Apache Tomcat.

The registry core project may be built from source in this repo by using Apache Maven.

Alternatively prepared released war files are available from the UKGovLD repository:
   * [Release 2.3.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/2.3.0/registry-core-2.3.0.war) - [Release Notes 2.3.0](https://github.com/UKGovLD/registry-core/wiki/Release-2.3.0)
   * [Release 2.2.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/2.2.0/registry-core-2.2.0.war) - [Release Notes 2.2.0](https://github.com/UKGovLD/registry-core/wiki/Release-2.2.0)
   * [Release 2.1.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/2.1.0/registry-core-2.1.0.war) - [Release Notes 2.1.0](https://github.com/UKGovLD/registry-core/wiki/Release-2.1.0)
   * [Release 2.0.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/2.0.0/registry-core-2.0.0.war) - [Release Notes 2.0.0](https://github.com/UKGovLD/registry-core/wiki/Release-2.0.0)
   * [Release 1.2.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/1.2.0/registry-core-1.2.0.war)
   * [Release 1.1.0](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/1.1.0/registry-core-1.1.0.war)
   * [Release 0.0.6](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/0.0.6/registry-core-0.0.6.war)
   * [Release 0.0.2](https://s3-eu-west-1.amazonaws.com/ukgovld/release/com/github/ukgovld/registry-core/0.0.2/registry-core-0.0.2.war)

## Configuration files and UI templates

The war file includes minimal bootstrap registry, configuration settings and UI templates.

However, in most deployments a customized set of configuration and UI files is deployed `/opt/ldregistry`. On start up the war will check there for configuration detail and only fallback on the configuration built into the war if the external configuration cannot be found.

For information on configuration see [[Configuration]].

For a starting set of configuration files see [registry-config-base](https://github.com/UKGovLD/registry-config-base). Most deployments should start with a fork of that repository, maintaining it as a upstream source so that fixes to the UI templates can be merged as necessary.

