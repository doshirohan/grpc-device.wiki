# Introduction

Each supported driver API has a corresponding `.proto` file in a sub-folder containing the driver name. All driver sub-folders are located under the `generated` folder [here](https://github.com/ni/grpc-device/tree/main/generated).  The `.proto` file describes the API used by clients to interact with the `ni_grpc_device_server` and the NI device(s) connected to the server. See the NI-SCOPE example ([here](https://github.com/ni/grpc-device/tree/main/generated/niscope)). There is an additional `.proto` file that describes the Session Management API in the `source/protobuf`directory [here](https://github.com/ni/grpc-device/tree/main/source/protobuf). 

The information in the remainder of this document below applies to creating a gRPC client in Python but gRPC also supports writing clients in additional languages. In order to create a client in languages other than Python:

1. See the [gRPC documentation](https://grpc.io/docs/languages/) for a full list of supported languages.
2. Refer to [this section](https://developers.google.com/protocol-buffers/docs/proto3#generating) of the Protocol Buffers documentation to learn how to generate the code needed to work with the desired API's messages as defined in each `proto` file.  
3. Navigate to the client section of the relevant Basics Tutorial for more details on writing client code in a given language. An example in C++ can be found [here](https://grpc.io/docs/languages/cpp/basics/#client)

# Creating a Python gRPC Client

1. Install the `grpcio-tools` using your preferred Python package manager. Two options are outlined below:

   **PIP**
   ```
   > pip install grpcio-tools
   ```

   **Anaconda**
   ```
   > conda install grpcio-tools
   ```

