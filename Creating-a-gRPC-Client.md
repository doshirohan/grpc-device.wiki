**In work**

NI provides a `.proto` file for each supported driver in a folder containing the driver name ([see niscope example](https://github.com/ni/grpc-device/tree/main/generated/niscope)) within the [`generated` folder](https://github.com/ni/grpc-device/tree/main/generated) that describes the API that client machines can use in order to interact with the instrumentation connected to the `ni_grpc_device_server`. There is an additional `.proto` file that describes the session management API in `source/protobuf`[https://github.com/ni/grpc-device/tree/main/source/protobuf] directory. 

The information provided below will apply to creating a gRPC client in Python but gRPC supports writing clients in multiple languages. For information on the process of creating a client in languages other than Python refer to [this section](https://developers.google.com/protocol-buffers/docs/proto3#generating) of the Protocol Buffers documentation.  See the [gRPC documentation](https://grpc.io/docs/languages/) for a full list of supported languages and navigate to the client section of the relevant Basics Tutorial [see C++ example](https://grpc.io/docs/languages/cpp/basics/#client) for more details on writing client code in a given language.

The first step to writing a gRPC Python client for use with the APIs in this repository is to install the `grpcio-tools` using your preferred Python package manage:

**PIP**
```
pip install grpcio-tools
```

**Anaconda**
```
conda install grpcio-tools
```