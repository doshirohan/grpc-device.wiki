# Peer To Peer Streaming Attributes
  - [**NISCOPE\_ATTRIBUTE\_P2P\_ENABLED**](#NISCOPE_ATTRIBUTE_P2P_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_CHANNELS\_TO\_STREAM**](#NISCOPE_ATTRIBUTE_P2P_CHANNELS_TO_STREAM)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_ENDPOINT\_SIZE**](#NISCOPE_ATTRIBUTE_P2P_ENDPOINT_SIZE)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_AVAIL\_IN\_ENDPOINT**](#NISCOPE_ATTRIBUTE_P2P_SAMPLES_AVAIL_IN_ENDPOINT)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_MOST\_SAMPLES\_AVAIL\_IN\_ENDPOINT**](#NISCOPE_ATTRIBUTE_P2P_MOST_SAMPLES_AVAIL_IN_ENDPOINT)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_TRANSFERRED**](#NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_ENDPOINT\_OVERFLOW**](#NISCOPE_ATTRIBUTE_P2P_ENDPOINT_OVERFLOW)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_FIFO\_ENDPOINT\_COUNT**](#NISCOPE_ATTRIBUTE_P2P_FIFO_ENDPOINT_COUNT)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_ONBOARD\_MEMORY\_ENABLED**](#NISCOPE_ATTRIBUTE_P2P_ONBOARD_MEMORY_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_STREAM\_RELATIVE\_TO**](#NISCOPE_ATTRIBUTE_P2P_STREAM_RELATIVE_TO)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_TRANSFERRED\_PER\_RECORD**](#NISCOPE_ATTRIBUTE_P2P_SAMPLES_TRANSFERRED_PER_RECORD)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_MANUAL\_CONFIGURATION\_ENABLED**](#NISCOPE_ATTRIBUTE_P2P_MANUAL_CONFIGURATION_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_DATA\_TRANS\_PERMISSION\_ADDR**](#NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_DATA\_TRANS\_PERMISSION\_ADDR\_TYPE**](#NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_ADDR**](#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_ADDR\_TYPE**](#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_SIZE**](#NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_SIZE)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_PUSH\_MESSAGE\_ON**](#NISCOPE_ATTRIBUTE_P2P_NOTIFY_PUSH_MESSAGE_ON)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_ADDR**](#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_ADDR\_TYPE**](#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_VALUE**](#NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_VALUE)
# **NISCOPE\_ATTRIBUTE\_P2P\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|Boolean|R/W |Endpoint|None|None|
## **Description**
Specifies whether the digitizer writes data to the peer-to-peer endpoint. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
Default Value: FALSE
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_CHANNELS\_TO\_STREAM**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|String |R/W|Endpoint |None|None|
## **Description**
Specifies which channels are written to a peer-to-peer endpoint. If multiple channels are specified, the channels are interleaved by sample. 

|!Note|**Note**  This attribute can only be used with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |


|!Note|**Note**  This attribute must either be unused or set to all enabled channels on NI 5160/5162 digitizers. |
| :- | :- |
Default Value: 0 
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_ENDPOINT\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RO |Endpoint |None|None|
## **Description**
Returns the size in samples of the peer-to-peer endpoint. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_AVAIL\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RO |Endpoint |None|None|
## **Description**
Returns the current number of samples available to stream from a peer-to-peer endpoint. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_MOST\_SAMPLES\_AVAIL\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RO|Endpoint|None|None|
## **Description**
Returns the most number of samples available to stream from a peer-to-peer endpoint since the last time this attribute was read. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_TRANSFERRED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64 |RO|Endpoint|None|None|
## **Description**
Returns the number of samples transferred through the peer-to-peer endpoint since it was last reset. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_ENDPOINT\_OVERFLOW**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|Boolean|RO |Endpoint|None|None|
## **Description**
Returns TRUE if the endpoint FIFO has overflowed. Reset the endpoint to clear the overflow condition. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_FIFO\_ENDPOINT\_COUNT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RO |N/A|None|None|
## **Description**
Returns the number of FIFO-based peer-to-peer endpoints this device supports. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_ONBOARD\_MEMORY\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|Boolean|R/W |N/A|None|None|
## **Description**
Specifies whether the digitizer writes data to onboard memory when a peer-to-peer endpoint is enabled. 

|!Note|**Note**  This attribute can only be used with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |


|!Note|**Note**  This attribute is not supported on NI 5160/5162 digitizers. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_STREAM\_RELATIVE\_TO**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RW |Endpoint |None|None|
## **Description**
Determines which trigger peer-to-peer data is streamed relative to. 

|!Note|**Note**  On the NI 5122/5622, only NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_START\_TRIGGER is valid for this attribute. |
| :- | :- |
Default Value: NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_START\_TRIGGER (0)
### **Defined Values**
NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_START\_TRIGGER (0)

NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_REFERENCE\_TRIGGER (1)

NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_SYNC\_TRIGGER (2)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_SAMPLES\_TRANSFERRED\_PER\_RECORD**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |RO |Endpoint |None|None|
## **Description**
Returns the number of samples transferred per record when you set the NISCOPE_ATTRIBUTE_P2P_STREAM_RELATIVE_TO attribute to **NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_REFERENCE\_TRIGGER** or **NISCOPE\_VAL\_STREAM\_RELATIVE\_TO\_SYNC\_TRIGGER**. 

|!Note|**Note**  This attribute is only supported on NI 5160/5162 digitizers. |
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_MANUAL\_CONFIGURATION\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|Boolean |R/W|Endpoint|None|None|
## **Description**
Enables/disables the advanced attributes for a peer-to-peer endpoint. These attributes cannot be used if an endpoint is being configured by NI-P2P, or a resource reservation error will occur. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_DATA\_TRANS\_PERMISSION\_ADDR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64 |RO |Endpoint|None|None|
## **Description**
Returns the address of a hardware register used to grant permission for the peer-to-peer endpoint to write data to another peer. The type of this address is determined by the NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE attribute. Permission is granted in bytes and the register is additive. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_DATA\_TRANS\_PERMISSION\_ADDR\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |R/W |Endpoint|None|None|
## **Description**
Specifies the type of address returned from the NISCOPE_ATTRIBUTE_P2P_DATA_TRANS_PERMISSION_ADDR attribute. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
Default Value: NISCOPE\_VAL\_ADDR\_VIRTUAL
### **Defined Values**
NISCOPE\_VAL\_ADDR\_PHYSICAL (0)

NISCOPE\_VAL\_ADDR\_VIRTUAL (1)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_ADDR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64 |R/W |Endpoint|None|None|
## **Description**
Specifies the destination for data written by the peer-to-peer endpoint. The type of this address is specified by the NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR_TYPE attribute. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
### **Valid Values**
A valid, non-NULL physical or virtual address.
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_ADDR\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |R/W |Endpoint |None|None|
## **Description**
Specifies the type of the NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR attribute. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
Default Value: NISCOPE\_VAL\_ADDR\_VIRTUAL
### **Defined Values**
NISCOPE\_VAL\_ADDR\_PHYSICAL (0)

NISCOPE\_VAL\_ADDR\_VIRTUAL (1)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_DESTINATION\_WINDOW\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64 |R/W|Endpoint|None|None|
## **Description**
Specifies the size, in bytes, of the destination window determined by the NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR and the NISCOPE_ATTRIBUTE_P2P_DESTINATION_WINDOW_ADDR_TYPE attributes. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
### **Valid Values**
Any non-NULL value.
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_PUSH\_MESSAGE\_ON**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |R/W |Endpoint |None|None|
## **Description**
Specifies the event to push the NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_VALUE attribute to the NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR attribute. Setting this attribute to NISCOPE\_VAL\_NOTIFY\_DONE pushes the message when the acquisition has completed. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
Default Value: NISCOPE\_VAL\_NOTIFY\_NEVER
### **Defined Values**
NISCOPE\_VAL\_NOTIFY\_NEVER (0)

NISCOPE\_VAL\_NOTIFY\_DONE (1)
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_ADDR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64|R/W|Endpoint|None|None|
## **Description**
Specifies the address to Push Message push Value to on the event specified by the NISCOPE_ATTRIBUTE_P2P_NOTIFY_PUSH_MESSAGE_ON attribute.

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_ADDR\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32 |R/W |Endpoint|None|None|
## **Description**
Specifies the type of the NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR attribute. 

|!Note|**Note**  This attribute can be used only with high-speed digitizers that support peer-to-peer streaming. |
| :- | :- |
Default Value: NISCOPE\_VAL\_ADDR\_VIRTUAL
### **Defined Values**
NISCOPE\_VAL\_ADDR\_PHYSICAL (0)

NISCOPE\_VAL\_ADDR\_VIRTUAL (1)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_P2P\_NOTIFY\_MESSAGE\_PUSH\_VALUE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt64 |R/W |Endpoint|None|None|
## **Description**
Specifies the value to be pushed to the NISCOPE_ATTRIBUTE_P2P_NOTIFY_MESSAGE_PUSH_ADDR attribute on the event specified by the NISCOPE_ATTRIBUTE_P2P_NOTIFY_PUSH_MESSAGE_ON attribute. 

|!Note|**Note**  This attribute is only supported by devices that support peer-to-peer streaming. |
| :- | :- |
## **Related topics:**
- Peer-to-Peer Streaming
<br/>
<br/>

