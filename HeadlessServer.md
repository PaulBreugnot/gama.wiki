# Server
Launch a Headless SERVER
- From Eclipse: 
Instantiate a headless server by running ```msi.gama.headless.id4_full``` with the following the argument ```-os ${target.os} -ws ${target.ws} -arch ${target.arch} -nl ${target.nl} -socket 6868``` (you can specify any other port)

- From the release 
  - Mac OS

```cd Gama.app/Contents/headless```

```bash gama-headless.sh -socket 6868```


# Javascript Client
The current javascript client version is being developed in this repository [gama.client](https://github.com/gama-platform/gama.client)

## Hello World Visualization in MapBox
- Clone the repository [gama.client](https://github.com/gama-platform/gama.client)
- In ```Javascript/gama_client.js``` edit the following variable ```ABSOLUTE_PATH_TO_GAMA``` to your local path (e.g ```var ABSOLUTE_PATH_TO_GAMA = '/Users/arno/';``` 
- open ```Javascript/index.html```in a browser

## Hello World Message example 
- In ``` chain_messages.js``` edit the following variable ```ABSOLUTE_PATH_TO_GAMA``` to your local path (e.g ```var ABSOLUTE_PATH_TO_GAMA = '/Users/arno/';``` 
- open ```Javascript/message_example```in a browser

 