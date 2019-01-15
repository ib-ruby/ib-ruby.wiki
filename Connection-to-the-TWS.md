In the WAN-World many things can go terribly wrong. 
The __`IB-Ruby`__Suite 

### IB::Connection
The connection to the TWS is performed in `connection.connect`, simply opening a port
```
self.socket = IBSocket.open(@host, @port)  
```
The `IBSocket` is in fact a specialized `TCPSocket`. It inherits  its complete error-handling repertoire.

If the connection cannot be established, a `Errno::ECONNREFUSED` Error is fired. Its up to the user of the `IB::Connection` to handle this error.

### IB::Gateway

__`IB::Gateway#Connect`__  handles ` Errno::ECONNREFUSED`, `Errno::EHOSTUNREACH` and  the unspecified `SocketError`. It's designed to handle uncertain and often interrupted connections via DSL or even GSM. 
If the Host is not reached, it tries to reconnect for at least one hour.

### check connection
> `check_connection:` method to ensure a valid connection to the IB-servers.

If a Connection has been established, one cannot be sure, that its not interrupted by IB. 
Then an error-message is transmitted:
```
05:37:29 TWS System 1102: Connectivity between IB and Trader Workstation has been restored - data maintained.
```
The standard answer of the `IB::Gateway` is defined in the `Alert`-class
``` ruby
		def IB::Alert.alert_2102
			sleep 0.1  #  no need to wait too long.
			if IB::Gateway.current.check_connection
				IB::Gateway.logger.debug { "Alert 2102: Connection stable" }
			else
				IB::Gateway.current.reconnect
			end
		end
```
Simple and efficient.

`Gateway#CheckConnection` requests the current time. If this simple message is not answered properly, we disconnect the client and start from the beginning. 

Its safe to call `Gateway#CheckConnection` prior to every critical message, as order-placement or contract-verification. It delays the process by approx. 15 ms. 

