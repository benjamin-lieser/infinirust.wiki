Client and Server communicate over TCP.
All numbers are encoded in little endian.

Each package starts with a u16 containing the type of the package. Client packages and Server package have different namespaces.

## Packages

### Server Packages (from server to client)
* 

### Client Packages (from client to server)
* Login (0x0001) Contains the length in bytes of the username u16 and then the username utf-8. At the moment only alphanumerical chars are allowed.
