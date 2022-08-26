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

### From the command-line tool

The users who installed gama through a `.deb` file or `aur` have access to the command `gama-headless` and thus only need to open a terminal and run `gama-headless -socket 6868` to run a Gama server on the port `6868`. 

### From the source code
In Eclipse, instantiate a headless server by running ```msi.gama.headless.id4_full``` with the following argument ```-os ${target.os} -ws ${target.ws} -arch ${target.arch} -nl ${target.nl} -socket 6868``` (you can specify any other port)

# Interacting with Gama Server

## API description

### Available commands

Once a client connected, gama-server will send back an id, it is the `socket_id` and represents the current connection. It must be saved by the client and reused in every command sent to gama-server.
All the commands sent to gama-server must be formatted as a `json` object. 

The available commands are:

#### The `launch` command
This command is used to ask the server to initialize a specific experiment in a file in the server's file-system. The command will return an id that represents the `experiment_id` that should be used in all the other commands used to control this specific experiment.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "launch",
  "socket_id": "<socket_id>",
  "model": "<gaml_file_path>",
  "experiment": "<experiment_name>",
  "parameters": "<params>", //optional
  "until": "<end_condition>" //optional
}
```
The `model` parameter indicates the path of the experiment file on the server's file-system, and `experiment` is the actual name of the experiment to run. 
You can add an array of parameters that will be used to initialize the experiment's variables with the values you picked.
The value of `parameters` should be formatted as follows:
```js
[
  {
    "type": "<type of the parameter>",
    "value": "<value of the parameter>",
    "name": "<name of the parameter in the gaml file>"
  },
  {
    "type": "<type of the parameter>",
    "value": "<value of the parameter>",
    "name": "<name of the parameter in the gaml file>"
  },
 ...
]
```

You can also add an ending condition to your simulation with the parameter `until`, the condition must be expressed in gaml.

#### The `play` command

This command is used to actually run an experimented already initialized.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "play",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
}
```

#### The `step` command

This command is used to process one (and only one) step of a simulation.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "step",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
}
```

#### The `stepBack` command

This command is used to rollback the simulation one (and only one) step back. This command only works on certain experiments.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "stepBack",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
}
```



#### The `pause` command

This command is used to pause a running experiment.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "pause",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
}
```

#### The `stop` command

This command is used to stop (kill) a running experiment.
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "stop",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
}
```


#### The `reload` command

This command is used to reload an experiment. The experiment will be stop and the initialization process run again. You can use this command to change the simulation parameters or the ending condition. 
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "reload",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
  "parameters": "<params>", //optional
  "until": "<end_condition>" //optional
}
```
Just like for the `launch` command, the `parameters` and the `until` parameters are optional and must follow the same formatting.


#### The `expression` command

This command is used to ask the server to evaluate a `gaml` expression having an experiment as context.  
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "expression",
  "socket_id": "<socket_id>",
  "exp_id": "<experiment_id>",
  "expr": "<expression to evaluate>",
}
```
For example if you want to know the number of a `people` agents currently present in the simulation represented by the id `123`, you could send this command to gama-server:
```js
{
  "type": "expression",
  "socket_id": "<socket_id>",
  "exp_id": "123",
  "expr": "length(people)",
}
```


#### The `exit` command

This command is used to kill gama-server. 
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "exit",
  "socket_id": "<socket_id>",
}
```



#### The `compile` command

This command is used to ask gama-server to compile a gaml file present on the server's file-system, it is useful to know if your gaml file contains any syntax error. 
It is triggered by sending a json object formatted as follows to the server
```js
{
  "type": "compile",
  "socket_id": "<socket_id>",
  "model": "<gaml_file_path>",
  "experiment": "<experiment_name>",
}
```
Just like for the `launch` command, the `model` and `experiment` parameters represent the path of the gaml file on the server's file-system, and the name of an experiment.


### Answers format



## Python wrapper

A python package is available to interact with Gama server as a client, you can find it [here](https://github.com/gama-platform/Gama-client-python). It will take care of formatting the queries to the server and receiving the answers. You simply have to install the package into your python environment with the command `pip install gama-client` and then import `gama-client` into your python files and instantiate a GamaClient object to start communicating with Gama server. For more informations follow the `README.md` available on the package's github.

Here is an example python program using it to run a gaml file:

```python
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

 