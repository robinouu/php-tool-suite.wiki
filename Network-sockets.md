<h1>Network sockets</h1>inet
and PHP websockets<hr /><h2>inet\_peername</h2>Returns the peer name<p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string the socket peer name (host:port)<br /></p><hr /><h2>inet\_error</h2>Returns the last error occured on the specified socket<p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string The error message.<br /></p><hr /><h2>inet\_socket</h2>Creates a basic TCP socket<p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string The error message.<br /></p><hr /><h2>inet\_client</h2>Creates a TCP client socket and waits for data.
If an error occured, it stops the connection.<p><strong>Parameters :</strong></p><ul><li>array $options The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string The port to use for the connection.</li>
<li>onInit callback A callback when the socket is initialized.</li>
<li>onData callback A callback when data have been received.</li>
<li>bufferLength int The maximum size of the buffer. Take care of that setting in production.</li>
</ul></li></ul><hr /><h2>inet\_write</h2>Writes a string message into the socket.<p><strong>Parameters :</strong></p><ul><li>$socket The socket where to send data</li><li>$msg The message to write</li></ul><p><strong>Returned value : </strong>boolean TRUE if success, FALSE otherwise.<br /></p><hr /><h2>inet\_close</h2>Closes a socket<p><strong>Parameters :</strong></p><ul><li>$socket The socket to close</li></ul><p><strong>Returned value : </strong>boolean TRUE if success, FALSE otherwise.<br /></p>Creates a TCP server socket and waits for connections/socket transmission.<p><strong>Parameters :</strong></p><ul><li>array $options The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string Thet port to use for the connection.</li>
<li>maxClients int The maximum number of connected clients at the same time.</li>
<li>onClientConnected callback A callback called when a client successfully connected to the server.</li>
<li>onClientData callback A callback called when data have been received for a particular client.</li>
<li>onClientDisconnected callback A callback called when a client has disconnected from the server.</li>
</ul></li></ul>