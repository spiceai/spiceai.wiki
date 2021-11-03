# Training Process

This page explains all the functions/API used to train a spicepod

## CLI Run

From a folder containing a `spicepods` folder with at least one mainfest (YAML file) we can run `spice run` (additionally with `--context metal`).

This will run call the following:

* **runCmd** : from `pkg/cli/cmd/run.go`
* **Run** : from `pkg/cli/runtime/runtime.go`
* **RunCommand** : from `pkg/util/command.go` with the command generated from `GetRunCmd` (from `pkg/context/context.go` but inherited from either `pkg/context/docker` or `pkg/contect/metal`)

The run command starts `spiced` as a subprocess, relays SIGTERM and SIGINT signals to the subprocess and wait for the end of the process.

## Spiced

[WIP]

The `spiced` process calls `StartServer` (`pkg/aiengine/aiengine.go`) which call the `main.py` command as a subprocess.

## AI Engine Initialization

The entry point of the AI Engine is `main.py`. It first imports tensorflow then start a gRPC server.

### Init

`Init` is the first call from `spiced` with the `InitRequest` (`/proto/aiengine/[...]/aiengine.proto`).

A `ConnectorManager` and a `DataManager` are instantiated and registered in `data_managers` and `connector_managers` (dictionaries with the pod name as key).

A `Connector` is added to the `ConnectorManager` with the previously created `DataManager` (a connector manager can have multiple connectors).

## CLI Train

[WIP]

## AI Engine Train

[WIP]

### AddData

[WIP]

### StartTraining

[WIP]