The purpose of this page is to document the API functions defined for the `SessionUtilities` service via the `session.proto` file. The functions defined by the `SessionUtilities` service allow a client to manage reservations, reset the server state and enumerate devices. [See the `examples` folder]() for a Python examples using this API.

***

## EnumerateDevices(EnumerateDevicesRequest)

   _Provides a list of devices or chassis connected locally to the server._

   * **EnumerateDevicesRequest** : _An empty request message_

   * **EnumerateDevicesResponse** : _A response message containing the list of devices_ 

      * **DeviceProperties**: _Properties that describe the enumerated device_
         * **name**: _The device name._
         * **model**: _The device model._
         * **vendor**: _The device vendor._
         * **serial_number**: _The device serial number._


***

## EnumerateDevices(EnumerateDevicesRequest)

   _Provides a list of devices or chassis connected locally to the server._

   * **EnumerateDevicesRequest** : _An empty request message_

   * **EnumerateDevicesResponse** : _A response message containing the list of devices_ 

      * **DeviceProperties**: _Properties that describe the enumerated device_
         * **name**: _The device name._
         * **model**: _The device model._
         * **vendor**: _The device vendor._
         * **serial_number**: _The device serial number._

