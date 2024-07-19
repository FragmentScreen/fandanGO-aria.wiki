# CLI Quickstart

## Overview

This guide will cover the basics for the fandanGO-aria CLI tool.

The base command for all things fandanGO-aria is `goaria`

 

### Commands Glance
* `goaria`

* `goaria login`

* `goaria create-bucket`

* `goaria create-record`

* `goaria create-field`

* `goaria list-buckets`

* `goaria list-records`

* `goaria list-fields`

### Login

`goaria login`

The user will be prompted to enter a username and password. If a username and/or password have been supplied in the `.env` configuration file, this presence will be reflected on the command line and the user will be given the option to use this config instead by simply pressing `Enter`

<img width="450" alt="Screenshot 2024-07-19 at 13 23 21" src="https://github.com/user-attachments/assets/a5d62b07-197d-4fc7-ab5c-9a5f51639281">

Upon login, a token will attempted to be stored on the users device.

<img width="450" alt="Logging in, CLI" src="https://github.com/user-attachments/assets/eda78a5c-a909-4fc8-b04c-9e7db6483103">
 

### Creating a `DataManager()` Instance
 

Creating a `DataManager()` instance is done automatically when performing CLI commands. The user will be prompted (on each data-interacting command) to enter an `entity_id` and `entity_type`, which will create the instance.

 
<img width="450" alt="New datamanager CLI" src="https://github.com/user-attachments/assets/dff5f570-1548-4662-b320-9feca21b12f6">

