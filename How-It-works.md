####General 
The deployment system consists of two different parts:
1. The CloudConductor, providing the configuration and control mechanism.
2. The CloudConductor-Agent, providing the installation and handling routines on each host.

The CloudConductor-Agent contacts the CloudConductor in a 2 minute time interval, providing the following data:

Phase 1:
- Hostname
- Template
- Installed packages of the given repository

CloudConductor checks whether the installed packages match those defined within the corresponding template. The reply to the CloudConductor-Agent consists of install, remove and update commands for every package not matching the template.

Phase 2:
- Hostname
- Template
- Running services

CloudConductor matches the reported service states with those defined for the host. The reply consists of start, stop and restart commands, if any needed. In addition a list of all files associated with the template will be added, leaving the decision whether to overwrite an existing file to the CloudConductor-Agent. By default, the CloudConductor-Agent's decision is based on a md5-checksums comparison.

####Packages
All packages available within the package manager are listed in this area, sorted by package and version. Installing a specific package or downgrading already installed packages to older versions may be done via this overview.

For a how to on adding packages please see **How To add Packages**.

####Templates
A template provides the configuration of a host type. It specifies all installed packages and the default status of services associated with those packages. Additionally a list of hosts, using the template is provided.

The name of a template has to be unique.
The associated package source will be communicated to the CloudConductor-Agent.
If Auto Update is enabled, packages used by the template will be updated to the newest version if additional packages are added.

####Hosts
The "Hosts" page provides a list of all hosts, which communicated with the CloudConductor within the last three hours.

Each host displays a list of running services and their state. The state may be out of sync up to two minutes (CloudConductor-Agent provides the current states every two minutes by default). It's possible to change the state of a service, again taking up to two minutes until the changes takes effect.

The *Package differences to template* section differs between the last provided package versions and the versions defined within the template.
If any discrepancies were found, a list of packages will be displayed, providing additional information on the differences. Otherwise *In sync with template.* will be displayed.

If a hosts stops communicating with the CloudConductor for longer than three hours, it will be deleted from the "Hosts" list. This prevents flooding of the hosts list in an environment utilising autoscaling.

####Services
A service is the named init script of a package. It has to be associated with one or more packages. If the associated package is added to a template, the service will be available for every host using this template.

The default state of a newly added service within a template is "stopped".

####Config
CloudConductor provides the option to define key-value pairs, based on a template and/or services.
E.g. share some information on which database to use:
- `database.host`  = localhost
- `database.port` = 5432

These values may now be accessed by any program or script utilising the CloudConductor API.  
To provide some additional functionality, it's possible to define and overwrite the kv pairs in an hierarchical manner.

**Example:**
- GLOBAL: `logger.level` = ERROR
- GLOBAL SERVICE-A:`logger.level` = WARNING
- TEMPLATE-A: `logger.level` = INFO
- TEMPLATE-A SERVICE-A`logger.level` = DEBUG

This config would lead to: 
- SERVICE-A for TEMPLATE-A logging in DEBUG mode
- Everything in TEMPLATE-A logging INFOs
- Every SERVICE-A on hosts NOT using TEMPLATE-A logging WARNINGs
- Everything else logging only ERRORs

The CloudConductor API returns a list of kv pairs based on the dissolved hierarchy layers. 

####Files
CloudConductor supports the possibility to add additional scripts or configuration files for each template. It's possible to define the target path, fileowner, filegroup and filemode. Additionally the file content supports Velocity styled variables.
The CloudConductor-Agent  uses the md5 checksum of a file to guarantee the latest file version.

####SSHKeys
It's possible to manage multiple ssh keys for every template to provide support for access management to the host itself.

####Package Servers
CloudConductor supports the use of multiple package servers.

####Options
Provides some options to individualize CloudConductor's Web Frontend.
