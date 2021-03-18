The purpose of this page is to document the API functions defined for the `SessionUtilities` service via [the `session.proto` file](https://github.com/ni/grpc-device/blob/main/source/protobuf/session.proto). The functions defined by the `SessionUtilities` service allow a client to manage reservations, reset the server state and enumerate devices. For Python examples demonstrating the use of this API click [here](https://github.com/ni/grpc-device/tree/main/examples/session).

- [EnumerateDevices(EnumerateDevicesRequest)](#EnumerateDevicesEnumerateDevicesRequest)
- [IsReservedByClient(IsReservedByClientRequest)](#IsReservedByClientIsReservedByClientRequest)
- [Reserve(ReserveRequest)](#ReserveReserveRequest)
- [ResetServer(ResetServerRequest)](#ResetServerResetServerRequest)
- [Unreserve(UnreserveRequest)](#UnreserveUnreserveRequest)

***

## EnumerateDevices(EnumerateDevicesRequest)

   _Provides a list of devices or chassis connected locally to the server. The [NI System Configuration API](https://www.ni.com/en-in/support/downloads/drivers/download.system-configuration.html) must be installed on the server machine to use this function. _

   * **EnumerateDevicesRequest** : _An empty request message._

   * **EnumerateDevicesResponse** : _A response message containing the list of devices._ 

      * **DeviceProperties**: _Properties that describe the enumerated device._
         * **name**: _The device name._
         * **model**: _The device model._
         * **vendor**: _The device vendor._
         * **serial_number**: _The device serial number._

   * **Status** : 
      * **NOT_FOUND** : The System Configuration library was not found.
      * **INTERNAL** : A System Configuration API operation failed.
      * **OK** : No errors occurred.

***

## IsReservedByClient(IsReservedByClientRequest)

   _Determines if a set of client-defined resources is currently reserved by a specific client._

   * **IsReservedByClientRequest** : _The request message to check whether a set of client-defined resources is currently reserved by a specific client._

      * **reservation_id**: _A client-defined string representing a set of reservable resources._
      * **client_id**: _A client-defined identifier for a specific client._

   * **IsReservedByClientResponse** : _A response message containing a boolean indicating whether the set of client-defined resources is reserved by the specified client._ 

      * **is_reserved** : _`true` if the set of client-defined resources is reserved by the specified client and `false` otherwise._
   
   * **Status** : 
      * **CANCELLED** : The client requested cancellation.
      * **OK** : No errors occurred.

***

## Reserve(ReserveRequest)

   _Reserves a set of client-defined resources for exclusive use. If the requested reservation is held by a different client then this call will block until the reservation is released._

   * **ReserveRequest** : _The request message to reserve a set of client-defined resources._

      * **reservation_id**: _A client-defined string representing a set of reservable resources._
      * **client_id**: _A client-defined identifier for a specific client._

   * **ReserveResponse** : _A response message containing a boolean indicating whether the reservation request succeeded._ 

      * **is_reserved** : _`true` if the set of client-defined resources was reserved and `false` otherwise._
   
   * **Status** : 
      * **INVALID_ARGUMENT** : The `reservation_id` or `client_id` is empty.
      * **ABORTED** : Another server operation call like `ResetServer` changed the server state while waiting to acquire the reservation.
      * **CANCELLED** : The client requested cancellation.
      * **FAILED_PRECONDITION** : The provided `client_id` already holds the reservation.
      * **OK** : No errors occurred.

***

## ResetServer(ResetServerRequest)

   _Resets the server to a default state with no reservations and no open sessions. Any clients waiting for a reservation will return with the reservation request aborted._

   * **ResetServerRequest** : _An empty request message._

   * **ResetServerResponse** : _A response message containing a boolean indicating whether the all of the server's reservations were released and all of the server's sessions were closed._ 

      * **is_server_reset** : _`true` all of the server's reservations were released and all of the server's sessions were closed. Otherwise,`false`._

   * **Status** : 
      * **CANCELLED** : The client requested cancellation.
      * **OK** : No errors occurred.

***

## Unreserve(UnreserveRequest)

   _Unreserves a previously reserved set of client-defined resources._

   * **UnreserveRequest** : _The request message to unreserve a set of client-defined resources._

      * **reservation_id**: _A client-defined string representing a set of reservable resources._
      * **client_id**: _A client-defined identifier for a specific client._

   * **UnreserveResponse** : _A response message containing a boolean indicating whether the set of client-defined resources was released._ 

      * **is_unreserved** : _`true` if the set of client-defined resources were released and `false` otherwise._

   * **Status** : 
      * **CANCELLED** : The client requested cancellation.
      * **OK** : No errors occurred.