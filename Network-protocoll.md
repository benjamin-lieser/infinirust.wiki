Client and Server communicate over TCP.

Each package starts with a u16 containing the type of the package. Client packages and Server package have different namespaces.

The server can be in different states, which influences which package are accepted and how there are answered.

The server starts in state `start`.

# Types
* The Rust primitive types: u8,u16,u32,u64,u128,i8,i16,i32,i64,i128,f32,f64 encoded in little endian
* bool: a u8 with 0 = false and all other values true
* Compound Rust types: array [T;N] and tuples (X,Y, ...)
* String: length in bytes as u16 then utf-8 encodes bytes
* Vec<T>: length in bytes as u32 then the bytes

# Packages

## Server Packages (from server to client)
### Login Failed (0x0001)
|Field|Description|
|-|-|
|String|Reason to display to the user|
### Login Success (0x0002)
|Field|Description|
|-|-|
|u64|uid of the player|
### Player Login (0x0003)
Send when a player logs in
|Field|Description|
|-|-|
|String|Player Name|
|u64|uid of the player|
### Player Logout (0x0004)
Send when a player logs out (Or disconnects)
|Field|Description|
|-|-|
|u64|uid of the player|
### Chunk Data (0x000A)
|Field|Description|
|-|-|
|[i32;3]|position of chunk|
|[u8;4096]| blocks in the chunk with strides x:1, y:16, z:256|
### Block Update (0x000B)
|Field|Description|
|-|-|
|[i32;3]|position of block|
|u8| type of the new block at current positon, 0 means the block was detroyed|
|[u8;3]| reserved|
### Player Position Update (0x000C)
|Field|Description|
|-|-|
|u64|player uid|
|[f64;3]|position of the player|
|f32|pitch|
|f32|yaw|

## Client Packages (from client to server)
### Login (0x0001)
|Field|Description|
|-|-|
|String|The username, can only contain alphanumeric char|

### Request Chunk Data (0x000A)
|Field|Description|
|-|-|
|[i32;3]|position of the requested chunkdata|

### Block Update (0x000B)
|Field|Description|
|-|-|
|[i32;3]|position of block|
|u8| type of the new block at current positon, 0 means the block was detroyed|
|[u8;3]| reserved|

### Player Position Update (0x000C)
|Field|Description|
|-|-|
|[f64;3]|position of the player|
|f32|pitch|
|f32|yaw|
