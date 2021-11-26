# Welcome to the Zula wiki!

This is a project run by the reading tribe, designed to increase diversity in children's literature.

The project is intended to be community driven, i.e. for the community by the community.

We are currently building towards an MVP Web Application, you can follow along with us (or get involved) [here](https://github.com/reading-tribe/zula/projects/1)

To find out how this project is organised, please consult the [product tribe](https://github.com/reading-tribe/zula/wiki/the-product-tribe) page.

## Quickstart: Dev Environment

Prerequisites:
1. Golang (1.16)
2. NPM & Node.js
3. Docker
4. Docker Compose

This assumes you are using a UNIX-like operating system (Linux, MacOS)

### Installing Dependencies

First, we'll install the dependencies for the Golang API server

Change directories to the API folder

    $ cd zula/src/api/

Run the go CLI

    $ go mod tidy

Next, we'll install the frontend libraries and dependencies used by the React SPA

Change directories to the webapp folder

    $ cd zula/src/webapp/

Run the npm cli

    $ npm i

### Running things

Start up mongo and mongo-express using docker-compose.yaml (in the root of the repository)

    $ docker-compose up -d mongo mongo-express

To run the API server, run the following command in the API folder

    $ go run ./cmd/api/main.go

To run the React SPA development server, run the following in the webapp folder

    $ npm run start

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
