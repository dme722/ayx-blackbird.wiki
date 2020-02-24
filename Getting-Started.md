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

#### __init__

#### tool_name

#### record_batch_size

#### initialize_plugin

#### initialize_connection

#### process_incoming_records

#### on_complete
