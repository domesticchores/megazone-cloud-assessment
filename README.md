# Duumori Weather App: Megazone Cloud Assessment

## Overview

Duumori is a simple modular weather application to quickly view the status of the current atmposphere, future changes, and a set of data from individualized favorite locations. This application was created over the span of a week as an assessment for Megazone Cloud.

This application features a frontend using [Vite](https://vite.dev) + [React](https://react.dev), a backend using [Express.js](https://expressjs.com/), and CI testing using [Selenium WebDriver](https://selenium.dev).

All data is pulled from [WeatherAPI](https://www.weatherapi.com/). A Pro+ account is **required** to run this locally, but a free trial of this subscription is avalible with the creation of a free account.

## Local Installation

This application can be set-up to run locally using a variety of methods, though using [Docker Compose](https://docs.docker.com/compose/) is the easiest to set up. 

> All methods require [Node.js/npm](https://nodejs.org) to be installed! This app was developed with version 24.11.0, but any relatively modern version should work as well.

To ensure that this software is correctly installed, verify using the `-v` command:
```shell
node -v
v24.11.0 # or similar version

npm -v
11.6.1 # or similar version
```

### Docker Compose

To begin, clone this repository to the local machine. The root directory should contain a `README.md` file, a hidden `.github` folder for the CI, and the main application directory called `weather-app`. We will be working within the weather app directory for the entirety of this process.
- Start by opening a shell / terminal and enterng the `weather-app` directory:
```shell
cd weather-app
```

- Within this directory should be three folders: `frontend`,`backend`,and `test`. There will be additional files to handle docker operations.

### Environment Variables
Some of the containers require environment variables to be initialized on runtime. 

> To ensure these are loaded correctly, you **MUST** create the environment files and populate them **BEFORE** building the containers!

```shell
~/weather-app: touch frontend/.env
touch backend/.env
touch test/.env
```

#### frontend
The frontend environment file should contain the following variable:
```env
VITE_API=http://localhost:3000
```
- `VITE_API` should be set to the url and the port of the **backend** server is. By default, this is port 3000 on localhost.

#### backend
The backend environment file should contain the following variables:
```env
WEATHER_API_KEY=<INSERT_YOUR_KEY_HERE>
CORS_ALLOW=*
PORT=3000
```
- `WEATHER_API_KEY` should be generated on the creation of a WeatherAPI account. Be warned! This application requires a Pro+ subscription or higher in order to load favorites from bulk data. In theory, the main application will still run with a basic key, but please ensure that an account with the Pro+ plan is being used here!
- `CORS_ALLOW` tells the backend server where to accept any requests from. This should be set to `*` to allow for all hosts to simply the setup process, but is meant to only contain the URL of the frontend (e.g `localhost:8080`).
- `PORT` specifies the port the backend server runs on. This should match the URL in the frontend environment file. 3000 is recommended.

#### test
The test environment file should contain the following variables:
```env
IS_CI=true
FRONTEND=localhost:8080
```
- `IS_CI` is used to determine whether or not to use the container's selenium server or a local server hosted on-device. I actually recommend setting this to `true`, as you will have to manually install the driver found [here](https://github.com/mozilla/geckodriver/releases) and place `geckodriver.exe` into the `test` folder.
- `FRONTEND` specifies the URL to the frontend to run the tests on. By default, this is `localhost:8080`, but if you are using a custom configuration you must change it here.


### Build Containers
    - To run the application, simply run `compose.yaml` using docker compose:

```shell
docker compose up --build
```

This will begin installing the files for three containers within each of the folders. The expected output should begin like so:

```shell
[+] Running 3/0
 ✔ Container weather-app-backend-1   Created                                                                                       0.0s 
 ✔ Container weather-app-selenium-1  Created                                                                                       0.0s 
 ✔ Container weather-app-frontend-1  Created                                                                                       0.0s 
Attaching to backend-1, frontend-1, selenium-1
# ......
```

This process may take a few minutes on first run to sucessfully install all packages. Once this has finished, you are now able to access the application!