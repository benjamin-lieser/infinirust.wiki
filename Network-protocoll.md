Client and Server communicate over TCP.
All numbers are encoded in little endian.

Each package starts with a u16 containing the type of the package. Client packages and Server package have different namespaces.

## Packages

### Server Packages (from server to client)
* 

### Client Packages (from client to server)
* Login (0x0001) Contains the length in bytes of the username u16 and then the username utf-8. At the moment only alphanumerical chars are allowed.
* Request Chunk Data (0x000A) Contains the position of the chunk requested as [i32;3]
* Block Update (0x000B) Contains the position of the block as [i32;3], if the block was placed: true or destroyed: false, the new block as u8 (if detroyed 0x00)