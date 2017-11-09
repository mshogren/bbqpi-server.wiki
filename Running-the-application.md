The easiest way to run BBQ-Pi is to get a preconfigured SD card running an image from [Resin.io](https://resin.io)  The image will help you get on a wifi network and allow you to upgrade the device software as updates become available.  The is further information on running in resin.io [here](../Resin.io).

Another option is to download and run a [Docker](https://www.docker.com) from [Docker Hub](https://hub.docker.com).  Further information on that is available [here](../Docker).

Read on to find out more about running your own development version of the [node](https://nodejs.org/) bbqpi-server application.

### Dependencies

* [nodejs](https://nodejs.org/) > v8
* [wiringpi](http://wiringpi.com/)

### Development server

There were just a few steps required to create an environment suitable for this code to run in on my Raspberry Pi: - I started by installing [NOOBS Lite](https://www.raspberrypi.org/documentation/installation/noobs.md) on my SDCard and then installing Raspbian Jessie Lite.

* Then I installed [nodejs](https://nodejs.org) using these commands

```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```

* Then I installed [Wiring-Pi](http://wiringpi.com/)

```
sudo apt-get install wiringpi
```

#### Running

First get the source and install the dependencies:

```
git clone https://github.com/mshogren/bbqpi-server.git
cd bbqpi-server
npm install
```

To run the service you will require a file called `config.json` in the root of the project directory. That file should contain the information required to initialize the [Firebase SDK](https://firebase.google.com/docs/web/setup) and to authenticate using [Google OAuth Device Flow](https://developers.google.com/identity/sign-in/devices).

This is what it should look like:

```
{
  "firebaseConfig": {
    "apiKey": "<API_KEY>",
    "databaseURL": "https://<DATABASE_NAME>.firebaseio.com"
  },
  "googleOAuthConfig": {
    "deviceRequestUrl": "https://accounts.google.com/o/oauth2/device/code",
    "client_id": "<CLIENT_ID>",
    "client_secret": "<CLIENT_SECRET>",
    "scope": "email profile",
    "tokenRequestUrl": "https://www.googleapis.com/oauth2/v4/token"
  }
}
```

I use [pm2](http://pm2.keymetrics.io/) to run the service and have it restarted between machine restarts

```
pm2 start src/server.js --watch --ignore-watch="config.json node_modules .git coverage .stryker-tmp" --log-date-format="YYYY-MM-DD HH:mm:ss"
```

Then I can use the following command to monitor the logs in a console window

```
pm2 logs --timestamp
```