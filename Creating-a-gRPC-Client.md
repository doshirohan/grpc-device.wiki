**In work**

A `.proto` file for each supported driver API is in a folder containing the driver name. All generated driver `.proto` files are within subfolders under the `generated` [folder](https://github.com/ni/grpc-device/tree/main/generated).  The file describes the API used by clients to interact with the `ni_grpc_device_server` and the NI device(s) connected to the server. See the NI-SCOPE example ([here](https://github.com/ni/grpc-device/tree/main/generated/niscope)). There is an additional `.proto` file that describes the session management API in the `source/protobuf`directory [here](https://github.com/ni/grpc-device/tree/main/source/protobuf). 

The information provided below applies to creating a gRPC client in Python but gRPC also supports writing clients in additional languages. For information on the process of creating a client in languages other than Python refer to [this section](https://developers.google.com/protocol-buffers/docs/proto3#generating) of the Protocol Buffers documentation.  See the [gRPC documentation](https://grpc.io/docs/languages/) for a full list of supported languages and navigate to the client section of the relevant Basics Tutorial [see C++ example](https://grpc.io/docs/languages/cpp/basics/#client) for more details on writing client code in a given language.

1. Install the `grpcio-tools` using your preferred Python package manager. Two options are outlined below:

**PIP**
```
pip install grpcio-tools
```

**Anaconda**
```
conda install grpcio-tools
```

