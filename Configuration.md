This page describes the configuration values and how to configure the application for yourself.

Configuration file
==================

Each setting, that a user can enter into the application, may also be configured with a configuration file. Besides this the are some more configuration values, that the user can not change directly.


Default configuration file
--------------------------

The file [`src/resources/config_global.ini`](https://github.com/OpenIndex/RemoteSupportTool/blob/master/src/resources/config_global.ini) contains the default configuration of the application and shows all supported values.


Configuration syntax
--------------------

The configuration file uses [INI file syntax](https://en.wikipedia.org/wiki/INI_file) and contains the three main sections `[about]`, `[gui]` and `[settings]`. 

For each main section there are subsections for each supported operating system - e.g. `[about-windows]`, `[gui-windows]` and `[settings-windows]`. If the application is running on Windows, the configuration values from the `[*-windows]` subsections are preferred. If a certain configuration in a `[*-windows]` subsection is not available, the application uses the configuration value from the corresponding main section.


Change configuration
--------------------

There is no need to change the global configuration file ([`src/resources/config_global.ini`](https://github.com/OpenIndex/RemoteSupportTool/blob/master/src/resources/config_global.ini)). Instead you can provide your own configuration file, that overrides the global default values, in one of these ways:

1.  Copy your configuration file with the name `config.ini` next to the executable binary (or directly into the application bundle on Mac OS X). When the application is started, the values from `config.ini` are loaded into the application.

2.  Copy your configuration file with the name `config.ini` into the `misc` folder and build your executable binary via `build.sh`. In this case the configuration file is embedded into the executable file.


Configuration values
--------------------

| Section  | Key                       | Description |
| -------- | ------------------------- | ----------- |
| about    | company-name              | |
| about    | company-website           | |
| about    | authors                   | |
| gui      | color-background          | |
| gui      | color-border              | |
| gui      | color-status              | |
| gui      | font-family               | |
| gui      | font-size-title           | |
| gui      | font-size-subtitle        | |
| gui      | font-size-small           | |
| gui      | font-size-base            | |
| gui      | font-size-dialog          | |
| gui      | font-size-button          | |
| gui      | application-window-width  | |
| gui      | application-window-height | |
| gui      | about-window-width        | |
| gui      | about-window-height       | |
| gui      | settings-window-width     | |
| gui      | settings-window-height    | |
| settings | localhost                 | |
| settings | timeout                   | |
| settings | host                      | |
| settings | port                      | |
| settings | ssh-enabled               | |
| settings | ssh-port                  | |
| settings | ssh-user                  | |
| settings | ssh-password              | |
| settings | ssh-keyfile               | |
| settings | ssh-provided-key-password | |
| settings | vnc-application           | |
| settings | vnc-parameters            | |
