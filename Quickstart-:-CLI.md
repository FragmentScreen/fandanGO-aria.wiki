# CLI Quickstart

## Overview

This guide will cover the basics for the FandanGO ARIA plugin CLI tool.

 

### Commands Glance
* `fandango`

* `fandango login`

* `fandango create-bucket`

* `fandango create-record`

* `fandango create-field`

* `fandango list-buckets`

* `fandango list-records`

* `fandango list-fields`

### Login

`fandango login`

The user will be prompted to enter a username and password.

Upon login, a token will attempted to be stored on the users device.

 
<img width="450" alt="Logging in, CLI" src="https://github.com/FragmentScreen/fandango-aria-plugin/assets/164496776/b05bd379-1d66-4f35-b7d1-9c6fa2107477">
 

### Creating a `DataManager()` Instance
 

Creating a `DataManager()` instance is done automatically when performing CLI commands. The user will be prompted (on each data-interacting command) to enter an `entity_id` and `entity_type`, which will create the instance.

 
<img width="450" alt="New datamanager CLI" src="https://github.com/FragmentScreen/fandango-aria-plugin/assets/164496776/5d98fd77-be4a-43e3-bcaa-4086ef923907">
