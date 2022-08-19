# Headless Server

## Running a Gama Headless server:

### From the release
Go to the `headless` directory in your Gama installation folder and run the script `gama-headless.sh` (or `gama-headless.bat`) with the argument `-socket` followed by the socket you want your Gama server to run on.

For example on Mac OS you could do:


```
cd Gama.app/Contents/headless
```


to move to the right directory, then run the script to listen on port `6868` with:

```
bash gama-headless.sh -socket 6868
```

### from the command-line tool

The users who installed gama through a `.deb` file or `aur` have access to the command `gama-headless` and thus only need to open a terminal and run `gama-headless -socket 6868` to run a Gama server on the port `6868`. 

### From the source code
In Eclipse, instantiate a headless server by running ```msi.gama.headless.id4_full``` with the following argument ```-os ${target.os} -ws ${target.ws} -arch ${target.arch} -nl ${target.nl} -socket 6868``` (you can specify any other port)

# Interacting with Gama Server

## API description

## Python wrapper

There is a python wrapper that can be used to interact with Gama server, it is available [here](https://github.com/gama-platform/Gama-client-python). It will take care of formatting the queries to the server and receive the answers. You simply have to import the `gama_client.py` file into your project and instantiate a GamaClient object to start communicating with Gama server. 

Here is an example python program using it to run a gaml file:

```Python
import time
import gama_client
import asyncio


async def main():
	MY_SERVER_URL = "localhost"
	MY_SERVER_PORT = 6868
	GAML_FILE_PATH_ON_SERVER = "/opt/gama-platform/headless/samples/predatorPrey/predatorPrey.gaml"
	EXPERIMENT_NAME = "prey_predatorExp"

	client = gama_client.GamaClient(MY_SERVER_URL, MY_SERVER_PORT)

	print("connecting to Gama server")
	await client.connect()

	print("initialize a gaml model")
	experiment_id = await client.init_experiment(GAML_FILE_PATH_ON_SERVER, EXPERIMENT_NAME)
	if experiment_id == "":
		print("error while initializing")
		return

	print("initialization successful, running the model")
	playing = await client.play(experiment_id)
	if not playing:
		print("error while trying to run the experiment", experiment_id)
		return

	print("model running, waiting a bit")
	time.sleep(3)

	print("pausing the model")
	if not await client.pause(experiment_id):
		print("unable to pause the experiment", experiment_id)
		return

	print("asking simulation the value of: cycle=", await client.expression(experiment_id, r"cycle"))
	print("asking simulation the value of: nb_preys/nb_preys_init=", await client.expression(experiment_id, r"nb_preys/nb_preys_init"))

if __name__ == "__main__":
	asyncio.run(main())

```

## Javascript Client
The current javascript client version is being developed in this repository [gama.client](https://github.com/gama-platform/gama.client)

### Hello World Visualization in MapBox
- Clone the repository [gama.client](https://github.com/gama-platform/gama.client)
- In ```Javascript/gama_client.js``` edit the following variable ```ABSOLUTE_PATH_TO_GAMA``` to your local path (e.g ```var ABSOLUTE_PATH_TO_GAMA = '/Users/arno/';``` 
- open ```Javascript/index.html```in a browser

### Hello World Message example 
- In ``` chain_messages.js``` edit the following variable ```ABSOLUTE_PATH_TO_GAMA``` to your local path (e.g ```var ABSOLUTE_PATH_TO_GAMA = '/Users/arno/';``` 
- open ```Javascript/message_example```in a browser

 