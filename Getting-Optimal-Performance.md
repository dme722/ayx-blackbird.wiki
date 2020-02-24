In this tutorial, we will cover how to dramatically improve the performance of your tools when processing large numbers of records. 

The goal of this tutorial is to start with an `ayx_blackbird` template `Passthrough` tool, and modify it to:
1. Add a new column that has the value of a value in the drop down
2. Improve the performance by ~20x by using more optimal `RecordContainer`s. 

Along this process, we will learn what a record container is, how `ayx-blackbird` uses them, and why they are the key to unlocking to best performance of your tool. 

## Create a new `Passthrough` tool
```
python -m ayx_blackbird create-ayx-plugin --tool_name=MyFastPassthrough
```

## What is a Record Container?
Under the hood of `ayx-blackbird`, a lot of boilerplate functionality is managed automatically.

One thing that is managed by default is the accumulation of records. By default, this package will configure each `ConnectionInterface` object ([source](https://github.com/dme722/ayx-blackbird/blob/master/ayx_blackbird/core/connection_interface.py)) with a `ParsedRecordContainer`. This package contains two types of record containers (both children classes of the [BaseRecordContainer](https://github.com/dme722/ayx-blackbird/blob/master/ayx_blackbird/records/base_record_container.py)
1. [ParsedRecordContainer](https://github.com/dme722/ayx-blackbird/blob/master/ayx_blackbird/records/parsed_record_container.py): A record container that automatically parses the fields given to it.
2. [RawRecordContainer](https://github.com/dme722/ayx-blackbird/blob/master/ayx_blackbird/records/raw_record_container.py): A record container that stores raw records (optionally with a different schema than they were received with).

Why is this important? The parsing/generation of records is a major bottleneck when writing new plugins for Alteryx Designer, so minimizing the amount of processing that you do is the key to making your tool fast.

By default, `ayx-blackbird` uses a `ParsedRecordContainer` that parses all fields that come in. This is the **MOST EXPENSIVE OPERATION THERE IS**. The reason this is the default behavior is that this makes it substantially easier to quickly develop new tools (since you always have all the data that you want!). _But, when preparing a tool for production, this is something that you will most likely need/want to change_.

Likely, the right answer for your specific application is to use both the raw and parsed versions of the record containers, but we will start with an introduction to the raw record container in this tutorial since it the more complicated of the two. 