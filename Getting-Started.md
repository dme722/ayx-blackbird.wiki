## Introduction

So you want to get started using `ayx-blackbird`? Congrats! :+1::tada: You've taken the first step towards making awesome plugins for Alteryx Designer.

This package is designed to make the process of building tools easy. In particular, this package is focused on building the infrastructure and backend Python code for an Alteryx Designer Python SDK tool. If you're interested in learning about how to make the UI for a tool, or want to learn about other information regarding the Alteryx Designer SDK, please read [here](https://help.alteryx.com/developer/current/HTML/Overview.htm?tocpath=SDKs%7CBuild%20Custom%20Tools%7CHTML%20GUI%20SDK%7C_____0).

## Creating the environment to work in

To get started, install [Miniconda3](https://docs.conda.io/en/latest/miniconda.html) for your system. Once that is done, open an `Anaconda Prompt` and create a new virtual environment:

`conda create -n blackbird python=3.6.8`

Then you can activate it:

`conda activate blackbird`

If you are unfamiliar with Anaconda/Miniconda, check out their [docs](https://docs.anaconda.com/anaconda/user-guide/getting-started/).

## Install ayx-blackbird

Next you'll install `ayx-blackbird`: 

`pip install ayx_blackbird`

## Your First Tool
### Create your first tool

Great! Now you at the command line, navigate to the directory where you'd like to keep the tools that you create. 
Once there, you can start interacting with the `ayx_blackbird` CLI interface. The tool we'll be creating in this tutorial is a simple single input anchor, single output anchor passthrough tool (it doesn't do anything! just passes data through).

To do this, run:
`python -m ayx_blackbird create-ayx-plugin --name MyPassthrough`

This will create a `tools` directory, and a `MyPassthrough` directory within that. Additionally, you'll see that all the infrastructure for a tool has been set up for you! We'll talk about these files later.  

### Package your first tool

Now that we have a tools directory set up, we can package it and install our tool into Alteryx Designer!

To package, run the following at the command prompt:

`python -m ayx_blackbird create-yxi`

This command packages our tools into a Alteryx Tools Installer file, or .YXI. 

### Install and run your first tool

You should now see a file called `package.yxi` in the folder that you are working in. Double click that file and you will be prompted by Alteryx Designer to install the tools. Proceed with install, and try them out!

## Walkthrough of a tool

### Create an `Optional` tool
This time, we're going to create a new tool with type `optional`. This tool contains lots of functionality to help us walk you through a large piece of `ayx-blackbird`'s functionality.

`python -m ayx_blackbird create-ayx-plugin --tool_type=optional --name=MyOptional`

### Walkthrough of the code
Open the `main.py` file inside of the `tools/MyOptional` directory.

#### `__init__`
The constructor for the plugin. 

`ayx-blackbird` is based on [inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)). There is a `BasePlugin` class the your custom plugin will be derived from. This inheritance occurs in the class definition for this `AyxPlugin`:

```python
class AyxPlugin(BasePlugin):
    ...
```

This base plugin provides lots of boilerplate code/functionality to make defining new Alteryx Designer plugins easy. In order to make sure that this class is set up properly, we must explicitly call it's `__init__` method through the `super()` functionality of python. This is a consistent concept throughout `ayx-blackbird`, whenever your override a method from `BasePlugin`, you should (in most cases) call the `super()`'s method as well.

After explicitly initializing the base class, we add several custom property's for our class. By convention in Python, all object properties should be defined in the `__init__` even if they aren't used until later.

`input_anchor`: Since the `optional` template comes with one input anchor by default, we can extract it and store it in this variable.

`output_anchor`: Since the `optional` template comes with one input anchor by default, we can extract it and store it in this variable.

#### `tool_name`
This is the name of the tool we are building. It **MUST** match the name of the directory that contains your tool.

#### `record_batch_size`
This is the number of records that will be passed to the `process_incoming_records` function at a time. If you'd like to aggregate all of the records incoming before having `process_incoming_records` gets called, set this parameter to `None`. This should typically be used for development purposes only, as aggregating all records in memory before processing can cause major performance bottlenecks when large datasets are used. 

#### `initialize_plugin`
This method is used to initialize your plugin. 

A natural question might be, "why wouldn't I do all plugin initialization in the constructor?". 

Well, unfortunately, Alteryx Designer doesn't pass all relevant information to your plugin when it constructs it, so we must wait for some additional initialization to occur before all variables can be properly initialized. In particular, the extraction of anchors (using the `get_input_anchor`/`get_output_anchor` methods), and tasks related to the workflow configuration (talked about further down) must wait until `initialize_plugin`.

The `self.workflow_config` object is worth noting at this point. This is an object that contains a parsed version of the XML generated by the tool's front end. This is the mechanism by which the front end and back end plugin code communicate (like a carrier pigeon! :bird:). The `self.workflow_config` operates like a standard Python `dict`. 

In the `optional` tools `initialize_plugin`, we log some information saying that the tool has been initialized and extract our anchors.

#### `initialize_connection`
This method is called when any connection on an input anchor gets initialized. 

The connection which has been initialized is passed as a parameter to this method, and in the case of this tool, we are saving a copy of the incoming record info (or metadata) to use for our output anchor. 

**NOTE:** The `connection.record_info` object is a raw Python SDK object. For more information on available methods, see [the Alteryx Python SDK Class Documentation](https://help.alteryx.com/developer/current/Python/use/ClassesOverview.htm?tocpath=SDKs%7CBuild%20Custom%20Tools%7CPython%20SDK%7CClasses%7C_____0).

#### `process_incoming_records`
This method is called when enough records are received on a given connection to satisfy the `record_batch_size` criterion that was previously configured.

In this method, you can operate on the incoming data and push it to your output anchors. 

In our `optional` tool, we first generate the outgoing metadata using a helper `generate_metadata` function. In this method, we want to generate and push metadata downstream as long as we haven't pushed metadata before. We first check if we have made a copy of an incoming connection metadata (since this is an `optional` input tool, it isn't strictly required that `initialize_connection` was ever called). If we don't have a copy, we create a brand new `RecordInfo` object. If our output anchor metadata is `None` (i.e. we haven't pushed metadata before) we then append a new field to our outgoing metadata with name `optional_value` and type `float` and push the output anchors metadata using the `self.push_all_metadata` helper method.

Now that our metadata has been generated, we can process the actual records that we received. By default, `ayx-blackbird` collects all records and parses all fields in order to make development fast. We can retrieve those records as a [pandas dataframe](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) by accessing the records first `record_container` and calling the `build_dataframe` method. e.g. :

```python
connection.record_containers[0].build_dataframe()
```

**NOTE:** By default, `ayx-blackbird` configures all `ConnectionInterface` objects with a single record container of type `ParsedRecordContainer` that parses all fields. For information on how to change this, see the `Getting Optimal Performance` section. 

Now that we have our dataframe of records, we do our processing. In this case, we are adding a new column with name `optional_value` and setting the value of all rows for that column to the value specified in the tools UI. This is accessed through the `self.workflow_config` property that we talked about earlier. 

We can now push the data to the output anchor. The way we do this is by calling the `push_records` method of our `output_anchor` and passing in an iterable of records. In order to generate those records, we use a utility function that converts a dataframe to records, given the dataframe and the output record info object.

The last thing we do is explicitly clear the connections aggregated records. Since we have finished processing these records, we don't want to hold onto them in memory any longer since this can lead to bugs/performance issues. **Don't forget to clear your records after you're done processing them!**

#### `on_complete`
This method is called after all record processing has completed for all input connections. It is the last method to be called in your class. 

In the case of our `optional` tool, since the input is optional, all the stuff we just talked about in `process_incoming_records` may have never happened, since there may not be an incoming connection! So in this case, we must check if there are any incoming connections, and if there are not, generate some data to push to the output anchor in a very similar way to what we did in `process_incoming_records`. 

We wrap up with a log that we have completed all processing of records.
