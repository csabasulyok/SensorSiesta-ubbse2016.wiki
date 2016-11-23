Welcome to the architecture page of the [SensorSiesta project](https://github.com/csabasulyok/SensorSiesta-ubbse2016). This project is an example for *software engineering* steps and is intended for curricular use only.

# Document scope

This document contains the overview of the architecture of the [SensorSiesta project](https://github.com/csabasulyok/SensorSiesta-ubbse2016) example project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

For further details about the project requirements, consult the [README page of the project](https://github.com/csabasulyok/SensorSiesta-ubbse2016/blob/master/README.md).

# Process topology

The following diagram lays out the process topology of the project:

<img src='https://cdn.rawgit.com/csabasulyok/SensorSiesta-ubbse2016/master/doc/process-topology.svg' width=300>

## Processes

The project consists of the following processes:

1. **Backend** - a server managing a file-based database (running within the same process).
1. **Raspberry Pi frontend** - a compact client running on Raspberry Pis, publishing data to the server.
1. **Web-based frontend** - a web client displaying information from the server.

## Communication between processes

The processes communicate using the following protocols:

- the *Database* uses [sqlite3](https://sqlite.org/), which is directly managed by Python's [sqlite3](https://docs.python.org/2/library/sqlite3.html) library;
- the *Raspberry Pi* communicates with the *Backend* using [RPyC](https://rpyc.readthedocs.io/en/latest/), a Python implementation of RMI;
- the *Web frontend* communicates with the *Backend* using **REST** services.

# Components

The following diagram presents the main components per process:

<img src='https://cdn.rawgit.com/csabasulyok/SensorSiesta-ubbse2016/master/doc/component-diagram.svg' width=600>

The components' descriptions:

- **Server**
  - *Entities* - the model classes we store in the database and expose for the services;
  - *DAO* - takes care of CRUD operations with the database for the model objects;
  - *RPyC Service* - service layer accessible through RPyC; only exposes necessary methods;
  - *REST Service* - service layer accessible through http; serves static web-pages and connects REST API endpoints to the DAOs;
- **RPi client**
  - *Sensor DSP* - collects and quantizes data from sensors;
  - *Data Broadcast* - takes collected data and publishes to server through the *RPyC Service*;
- **Web client**
  - *View* - the static HTML/CSS webpage served by the *REST Service*;
  - *ViewModel* - observable JavaScript representation of the model classes in the server;
  - *Controller* - performs calls to *REST Service* to manage *ViewModel* and *View*.

# Significant decisions

1. Use [Python](https://www.python.org/) for the backend and RPi frontend.
1. Use [sqlite](https://sqlite.org/) in file-based mode as database.
1. Expose 2 types of connections for server: [RPyC](https://rpyc.readthedocs.io/) for Python clients, and [Flask](http://flask.pocoo.org) with REST for web clients.
1. RPi client uses the [RPi.GPIO library](https://pypi.python.org/pypi/RPi.GPIO) to gather sensor readings.
1. Web client uses [Bootstrap](http://getbootstrap.com/) for CSS, [jQuery](https://jquery.com/) for asynchronous server calls and [Knockout.js](knockoutjs.com/) for data binding.
1. Web client managed with [Grunt](http://gruntjs.com/).
1. Use [git](https://git-scm.com/) as version control system.
1. Host code open-source on [gitHub](https://github.com/).
1. Use [Travis CI](https://travis-ci.org/) for continuous integration.
1. Host [Docker](https://www.docker.com/) image on [Heroku](https://www.heroku.com/) for continuous deployment.