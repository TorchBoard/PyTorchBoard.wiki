# Summary

`TorchBoard` is a python application that provides an interface to log different training metrics and the possibility to track these using a local server that gets exposed with `ngrok`.

# Python API

The python API is a module that exposes a class `TorchBoard` that can be instantiated and used to log different metrics.

We still need to define where would these metrics be logged and the file format/name/location.

## Log ideas

1. Able to log an image and plot bboxes automatically.
2. Able to log a batch of predictions (images or text).

# Server

The user should be able to run a command to run a server for a given log file that will be exposed over ngrok and can be used to retrieve the raw data.

## Server ideas

1. Automatically select log file 
2. Provide possibility to use custom ngrok or non grok at all
3. Use fastAPI or Flask

# Front-End

The logged metrics need to be drawn using some kind of front-end with other chart libraries. Maybe React?