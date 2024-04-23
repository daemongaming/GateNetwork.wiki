![GateNetwork plugin for Minecraft, with multiserver multiworld portals support!](https://raw.githubusercontent.com/daemongaming/GateNetwork/main/resources/images/logo-text.png)

***

## Installation

1. Install the plugin jar in the "plugins" folder for each server on your BungeeCord network.
2. Start & stop each server once to generate the default files.
3. Edit each server's "config.yml" file to set the "server_name" setting to its Bungee server name.
4. Edit each server's "database.yml" file to set the database connection credentials.
5. Restart each server and enjoy!

If it does not work, ensure that the database has generated two travels named "gates" and "travel". If not, use the following two SQL queries to create the tables and then restart the servers to check again:

``CREATE TABLE IF NOT EXISTS travel (player varchar(255), destination varchar(255), origin varchar(255))``

``CREATE TABLE IF NOT EXISTS gates (world varchar(255), loc varchar(255), dial varchar(255), address varchar(255), pointoforigin varchar(255), name varchar(255), active varchar(255), start varchar(255), destination varchar(255), dialer varchar(255), server varchar(255))``

Otherwise, please report any issues in the Issues section for the project here on GitHub.

## Setup

*Coming soon.*

***

<< [Home](https://github.com/daemongaming/GateNetwork/wiki) | [Gate network rules](https://github.com/daemongaming/GateNetwork/wiki/Gate-network-rules) >>