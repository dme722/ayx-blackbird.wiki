Once you become familiar with the example tools and start writing your own, the thought may cross your mind: "What order to my functions run in when used in Alteryx Designer?"

The short answer: _it's complicated_

The longer answer:

This first question that needs to be answered is: "What are the scenarios in which my code runs at all?"
1. When you click the `Run` button in Alteryx Designer.
2. When `Update Only Mode` runs in Alteryx Designer. This mode runs when you make any changes to the configuration of the workflow (e.g. through new UI selections, new tools on the canvas, etc.).

So what's the execution order of plugin code?
1. Your plugin is built through it's constructor (`__init__`)
2. Your plugin is initialized (`initialize_plugin`)
3. This is where it gets complicated: 
    - If your tool has incoming connections:
        * `initialize_connection` is called for the first one. What's the first one? It depends on what order they were connected by the Alteryx Designer user.
        * If it's not update only mode (i.e. the user hit `Run`), records are streamed to that connection. 
        * When enough records are buffered, `on_incomming_records` gets called with the connection of interest as the parameter.
        * The next connection is initialized, and then its records are streamed (if not update only mode). So on and so forth
    - `on_complete` is then called (regardless of whether you have connections or not).
