# Architecture

## Overview

The ARIA plugin primarily handles two things:

* **Entities** eg. Visits, Proposals, Sessions

* **Data** eg. Buckets, Records, Fields

 

User interaction will mainly be with the `EntityManager()` and `DataManager()` classes, with the `AriaClient()` mainly serving as an entry and top level for transferring data between the above classes.

## Authentication

Authentication for making requests to ARIA APIs is currently handled by tokens. Tokens are retrieved by calling the login method in the `AriaClient()` class. Alternatively, for CLI users, token retrieval is done through the command `fandango login`.

## Token Retrieval

Currently, retrieving a token from the login method relies on the end user having an ARIA account, with a username and password

We do understand that some end users log into ARIA via ORCID, an institution or otherwise, and wont necessarily have a username and password. There is not a workaround for this at the moment, but as we iterate on the plugin we intend to be more inclusive for login options.

In the meantime, get in contact with the ARIA team, where we will set you up with an ARIA username/password.

## Storage and Refresh

Upon retrieval, token information is stored using the python keyring package, which stores the token on your local device (not dissimilar from a Mac keyring). This package is cross compatible with many OS backends, as documented in our [homepage](https://github.com/FragmentScreen/fandango-aria-plugin), but if any issues arise please create an issue or contact us directly.

Tokens will automatically refresh when interacting with the ARIA plugin. No thought needs to be given to this functionality by end users.

## API Requests

Two APIs are used in the ARIA plugin:

* ARIA Data Deposition API

* ARIA Visit/Proposal API

 

Clients and their respective functions are handled at `DataManager()` and `EntityManager()` levels. To date, no user interaction with them is required outside the scope of executing class methods. If access, and thus documentation, is required for specific needs, get in touch with the team via our Homepage.

## Plugin Architecture

In the current version of the plugin, the structure is as follows:

 
<img width="1000" alt="FandanGO Aria Plugin Codebase Architecture" src="https://github.com/FragmentScreen/fandango-aria-plugin/assets/164496776/d66e620a-847f-4a29-b11d-2cc1a48046f3">


### Explanation
* `entity_id` and `entity_type` passed to a `DataManager()` class

* `DataManager()` instances handle Buckets, Records and Fields for that ARIA Entity

* The `DataManager()` Client wraps the class for making requests to the Data Deposition API

* `EntityManager()` handles retrieval of Entity data (id, type)

* `DataManager()` instances can be directly created from returned Visits/Proposals


### Caveats

* `entity_id` and `entity_type` are currently manually given to a `DataManager()`, which requires the user to have active interaction with it. Future releases will change this.
