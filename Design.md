# Summary

`TorchBoard` is a python application that provides an interface to log different training metrics and the possibility to track these using a local server that gets exposed with `ngrok`.

# Writer

The `Writer` class can be instantiated and used to log different metrics.

These metrics will be logged into a `tinydb`, created in a user specified path or using the folder `tb_logs` by default.

The user should be able to select between two options:

- automatically launch the server when the writer gets instantiated

- the writer doesn't get auto initialised and the user will need to launch the server manually (via command line)


## Log ideas

1. Be able to log an image and plot bboxes automatically.
2. Be able to log a batch of predictions (images or text).

# Server

The `Server` will run a `FastAPI` that reads from a `tindb` and exposes the logged metrics.

The `Server` class needs to take as parameter the `tinydb` path.

The user will have the following options:

- Connect the API via Ngrok
- Connect the API via a custom Ngrok
- Don't use Ngrok at all 

## Server ideas

1. Automatically select log file
2. Provide possibility to use custom ngrok or non grok at all

# Front-End

The logged metrics need to be drawn using some kind of front-end with other chart libraries. Maybe React?