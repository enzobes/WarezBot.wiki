### This guide assume you have Python 3.X installed already. Python 2.x is not supported.

***

Praesent commodo cursus magna[^note], Sed posuere consectetur est at
lobortis. Vel scelerisque nisl consectetur et[^othernote].

### Operating Systems available: 
* [Linux](#Linux)

* [Docker](#Docker)

* [Windows](#Windows)

***

## Linux <a id="Linux"></a>
In this tutorial WarezBot will be installed in ``/app/WarezBot``


- Open Terminal
  - Test



## Docker<a id="Docker"></a>
You can install WarezBot on device that support Docker or Kitematic with [the official Docker Container](https://hub.docker.com/r/enzobes/warezbot/)

- To run container in **CLI** do the following:
```
$ docker pull enzobes/warezbot
$ docker run -d --name warezbot -e LAYER13_API:YOUR_API_KEY enzobes/warezbot:latest
```
If you had clone the repo and you want to build container for Dockerfile do the following: 
```
$ docker build -t warezbot:latest .
$ docker run -d --name warezbot -e LAYER13_API:YOUR_API_KEY enzobes/warezbot:latest
```

- If you using **Kitematic** don't forget to put your LAYER13 API KEY in Environment Variables: 

![See here](https://i.imgur.com/jhM2MZf.png)


## Windows<a id="Windows"></a>
