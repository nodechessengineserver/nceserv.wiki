# ESCP - Engine Server Communication Protocol

Communication between the client and the server shold take place in the form of stringified JSON messages sent over the browser's built in websocket connection ( WebSocket ).

Every message should contain an "action" field which describes the operation that should be carried out and possibly further arguments depending on the type of the action.

Chess engines should be registered under a unique name, chosen by the user. The client then should reference an engine by this unique name. Every engine should have a path and a config parameter stored. The same physical engine ( under the same path ) can have several unique names, which allows to have different configurations of the same engine ( for example a multi variant engine can have multiple unique names for each variant, eg. Stockfish, Stockfish_Atomic etc. each with different config parameter ).

<table>
<tr><td>Action : string</td><td>Direction</td><td>Arguments</td><td>Description</td></tr>
<tr><td><b>sendavailable</b></td><td>client -> server</td><td>none</td><td>Requests the list of available engine names.</td></tr>
<tr><td><b>available</b></td><td>server -> client</td><td>available : string[]</td><td>Sends the unique names of available engines in the form of a string array.</td></tr>
<tr><td><b>start</b></td><td>client -> server</td><td>name : string</td><td>Starts the engine under the given unique name.
 Any previously started engine process will be terminated. At any given moment at most one engine can run.</td></tr>
<tr><td><b>issue</b></td><td>client -> server</td><td>command : string</td><td>Issues a command to the engine by wriring it to its standard input. A new line character will be appended to the command.</td></tr>
<tr><td><b>thinkingoutput</b></td><td>server -> client</td><td>buffer : string</td><td>A chunk of thinking output read from the standard output of the engine.</td></tr>
</table>