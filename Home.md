![](https://raw.githubusercontent.com/JDingle77/UCLAnus/main/frontend/src/Components/Images/poop.png) 
# UCLAnus

1. [Getting Started](#installation)
2. [Logging In](#log)

<a name="installation"/>

## Getting Started

### System Requirements
* [Node](https://nodejs.org/en/download)
* [MongoDB](https://www.mongodb.com/docs/manual/installation/)

### Deployment
1. Clone the repository using `git@github.com:JDingle77/UCLAnus.git`
2. Started MongoDB using the command `mongod` inside terminal
3. Create two terminal windows, one inside the folder `/frontend` and the other inside the folder `/backend`
4. In both terminal windows, `npm install` to install the dependencies
5. In both terminal windows, run `npm start` to started the webpage

In order to run the app with GithubSSO, you must place your Github API key information in a file at `/backend/githubsso.json` in the following format.
```
{
    "clientID": "placeholder",
    "clientSecret": "placeholder",
    "apiToken" : "placeholder"
}
```

In order to run the app with Google Maps API, you must place your Google API key information in a file at `/frontend/src/Components/mapsapikey.json` in the following format.
```
{
    "mapsApiKey": "placeholder",
    "mapSignature": "placeholder"
}
```

<a name="log"/>

## Logging In
UCLAnus currently uses Github Single Sign On to handle login procedures.