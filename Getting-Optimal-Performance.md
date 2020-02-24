In this tutorial, we will cover how to dramatically improve the performance of your tools when processing large numbers of records. 

The goal of this tutorial is to start with an `ayx_blackbird` template `Passthrough` tool, and modify it to:
1. Add a new column that has the value of a value in the drop down
2. Improve the performance by ~20x by using more optimal `RecordContainer`s. 

Along this process, we will learn what a record container is, how `ayx-blackbird` uses them, and why they are the key to unlocking to best performance of your tool. 

## Create a new `Passthrough` tool
```
python -m ayx_blackbird create-ayx-plugin --tool_name=MyFastPassthrough
```

