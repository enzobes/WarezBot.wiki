### This guide assume you have Python 3.X installed already. Python 2.x is not supported.
In this tutorial WarezBot will be installed in ``/app/WarezBot``

***

### Operating Systems available: 
* [Linux](#Linux)

* [Docker](#Docker)

* [Windows](#Windows)

***

## Linux <a id="Linux"></a>

- Open Terminal
- Install required
  - `$ python3 -m pip install -U discord.py`
  - `$ python3 -m pip install -r requirements.txt`

- Install **Git**
  - Ubuntu: `$ sudo apt-get install git`
  - RedHat/CentOS : ` $ sudo yum install git `

- Type the following commands:

```
$ git clone https://github.com/enzobes/WarezBot.git
$ cd WarezBot
$ python3 WarezBot.py -k YOUR_LAYER13_API_KEY -b YOUR_DISCORD_BOT_TOKEN
```




## Docker<a id="Docker"></a>
You can install WarezBot on device that support Docker or Kitematic with [the official Docker Container](https://hub.docker.com/r/enzobes/warezbot/)

### To run container in _CLI_:
```
$ docker pull enzobes/warezbot
$ docker run -d --name warezbot -e LAYER13_API:YOUR_API_KEY -e TOKEN_BOT=YOUR_DISCORD_BOT_TOKEN  enzobes/warezbot:latest
```
### To build container from _GitHub_ repo:
Installation directory : `/app/Warezbot`
- Open Terminal
- Install **Git**
  - Ubuntu: `$ sudo apt-get install git`
  - RedHat/CentOS : ` $ sudo yum install git `

- Type the following commands:

```
$ git clone https://github.com/enzobes/WarezBot.git
$ cd WarezBot
$ docker build -t warezbot:latest .
$ docker run -d --name warezbot -e LAYER13_API:YOUR_API_KEY -e TOKEN_BOT=YOUR_DISCORD_BOT_TOKEN  enzobes/warezbot:latest 
```

- If you using **Kitematic** don't forget to put your layer13 api key and your bot token in Environment Variables: 

![See here](https://i.imgur.com/R74eO56.png)


## Windows<a id="Windows"></a>

Try Docker with [Kitematic](#Docker) it's a beautiful thing !