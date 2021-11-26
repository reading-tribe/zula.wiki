# Welcome to the Zula wiki!

This is a project run by the reading tribe, designed to increase diversity in children's literature.

The project is intended to be community driven, i.e. for the community by the community.

We are currently building towards an MVP Web Application, you can follow along with us (or get involved) [here](https://github.com/reading-tribe/zula/projects/1)

To find out how this project is organised, please consult the [product tribe](https://github.com/reading-tribe/zula/wiki/the-product-tribe) page.

## Local Development

Running Zula in local development mode requires:
- bash
- go (1.16)
- npm (7.15.1) and node (v16.3.0)

**Note:** Stop any running docker containers for the api, seeder or webapp before starting the system in local development mode

First, start mongo and mongo express

    $ docker-compose up -d --build mongo mongo-express

Next, move into the api folder

    $ cd src/api

If necessary, install go dependencies

    $ go mod download

Run the seeder in development mode (if needed)

    $ ./start-dev -c seeder

Once it has completed, start the api in development mode

    $ ./start-dev -c api

In another terminal we can start the webapp in local development mode

    $ cd ../webapp

If necessary, install NPM dependencies

    $ npm i

Run the webapp server in local development mode

    $ ./start-dev -c webapp

At this point the webapp should be accessible at `localhost:3000` or use the API at `localhost:1323`

## Good pages to get stuck in:
* [Testing](https://github.com/reading-tribe/zula/wiki/Testing)
* [Backend](https://github.com/reading-tribe/zula/wiki/Backend)
* [Frontend](https://github.com/reading-tribe/zula/wiki/Frontend)
* [Database](https://github.com/reading-tribe/zula/wiki/Database)
* [Indexer](https://github.com/reading-tribe/zula/wiki/Indexer)
* [File Storage & Delivery](https://github.com/reading-tribe/zula/wiki/File-Storage-&-Delivery)
* [Authentication & Authorization](https://github.com/reading-tribe/zula/wiki/Authentication-&-Authorization)
* [Data Model](https://github.com/reading-tribe/zula/wiki/Data-Model)
* [CICD](https://github.com/reading-tribe/zula/wiki/CICD)
