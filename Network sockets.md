<h2>inet.inc.php</h2><p>inet<br />
and PHP websockets</p><hr /><h3>inet_peername</h3><p><i>Returns the peer name</i></p><p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string the socket peer name (host:port)<br /></p><hr /><h3>inet_error</h3><p><i>Returns the last error occured on the specified socket</i></p><p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string The error message.<br /></p><hr /><h3>inet_socket</h3><p><i>Creates a basic TCP socket</i></p><p><strong>Parameters :</strong></p><ul><li>$socket The socket to search for</li></ul><p><strong>Returned value : </strong>string The error message.<br /></p><hr /><h3>inet_client</h3><p><i>Creates a TCP client socket and waits for data.<br />
If an error occured, it stops the connection.</i></p><p><strong>Parameters :</strong></p><ul><li>array $options The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string The port to use for the connection.</li>
<li>onInit callback A callback when the socket is initialized.</li>
<li>onData callback A callback when data have been received.</li>
<li>bufferLength int The maximum size of the buffer. Take care of that setting in production.</li>
</ul></li></ul><hr /><h3>inet_write</h3><p><i>Writes a string message into the socket.</i></p><p><strong>Parameters :</strong></p><ul><li>$socket The socket where to send data</li><li>$msg The message to write</li></ul><p><strong>Returned value : </strong>boolean TRUE if success, FALSE otherwise.<br /></p><hr /><h3>inet_close</h3><p><i>Closes a socket</i></p><p><strong>Parameters :</strong></p><ul><li>$socket The socket to close</li></ul><p><strong>Returned value : </strong>boolean TRUE if success, FALSE otherwise.<br /></p><hr /><h3>inet_server</h3><p><i>Creates a TCP server socket and waits for connections/socket transmission.</i></p><p><strong>Parameters :</strong></p><ul><li>array $options The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>port string Thet port to use for the connection.</li>
<li>maxClients int The maximum number of connected clients at the same time.</li>
<li>onClientConnected callback A callback called when a client successfully connected to the server.</li>
<li>onClientData callback A callback called when data have been received for a particular client.</li>
<li>onClientDisconnected callback A callback called when a client has disconnected from the server.</li>
</ul></li></ul>