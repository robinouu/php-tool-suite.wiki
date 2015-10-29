<h3>inet_peername()</h3><p>Returns the peer name
</p><p>Returns </p>string the socket peer name (host:port)<h3>inet_error()</h3><p>Returns the last error occured on the specified socket
</p><p>Returns </p>string The error message.<h3>inet_socket()</h3><p>Creates a basic TCP socket
</p><p>Returns </p>string The error message.<h3>inet_client($options)</h3><p>Creates a TCP client socket and waits for data.
If an error occured, it stops the connection.
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string The port to use for the connection.</li>
<li>onInit callback A callback when the socket is initialized.</li>
<li>onData callback A callback when data have been received.</li>
<li>bufferLength int The maximum size of the buffer. Take care of that setting in production.</li>
</ul></li></ul><h3>inet_write()</h3><p>Writes a string message into the socket.
</p><p>Returns </p>boolean TRUE if success, FALSE otherwise.<h3>inet_close()</h3><p>Closes a socket
</p><p>Returns </p>boolean TRUE if success, FALSE otherwise.<h3>inet_server($options)</h3><p>Creates a TCP server socket and waits for connections/socket transmission.
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string Thet port to use for the connection.</li>
<li>maxClients int The maximum number of connected clients at the same time.</li>
<li>onClientConnected callback A callback called when a client successfully connected to the server.</li>
<li>onClientData callback A callback called when data have been received for a particular client.</li>
<li>onClientDisconnected callback A callback called when a client has disconnected from the server.</li>
</ul></li></ul>