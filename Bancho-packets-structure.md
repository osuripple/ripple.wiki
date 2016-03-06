## Bancho packets structure:

### Receive message packet (public messages and PMs)  
**Type:** Client -> Server   
<table>
<thead>
<th>Chunk name</th>
<th>Type</th>
</thead>
<tbody>
<tr><td>Packet code</td><td>\x07\x00\x00, 3 byte int</td></tr>
<tr><td>Packet Length</td><td>message length+sender username length+receiver username length+4+6, 4 byte int</td></tr>
<tr><td>Sender username</td><td>binary string</td></tr>
<tr><td>Message</td><td>binary string</td></tr>
<tr><td>Receiver username</td><td>binary string</td></tr>
<tr><td>Sender user id</td><td>4 byte int</td></tr>
</tbody>
</table>

-----

### Channel packet  
**Type:** Server -> Client   
<table>
<thead>
<th>Chunk name</th>
<th>Type</th>
</thead>
<tbody>
<tr><td>Packet code</td><td>\x41\x00\x00, 3 byte int</td></tr>
<tr><td>Packet Length</td><td>channel name length+channel description length+2+4, 4 byte int</td></tr>
<tr><td>Channel name</td><td>binary string</td></tr>
<tr><td>Channel description</td><td>binary string</td></tr>
<tr><td>Connected users</td><td>unsigned short</td></tr>
</tbody>
</table>

-----

### Channel joined packet  
**Type:** Server -> Client   
<table>
<thead>
<th>Chunk name</th>
<th>Type</th>
</thead>
<tbody>
<tr><td>Packet code</td><td>\x40\x00\x00, 3 byte int</td></tr>
<tr><td>Packet Length</td><td>channel name length+2, 4 byte int</td></tr>
<tr><td>Channel name</td><td>binary string</td></tr>
</tbody>
</table>

-----

### Notification packet  
**Type:** Server -> Client   
<table>
<thead>
<th>Chunk name</th>
<th>Type</th>
</thead>
<tbody>
<tr><td>Packet code</td><td>\x18\x00\x00, 3 byte int</td></tr>
<tr><td>Packet Length</td><td>message length+2, 4 byte int</td></tr>
<tr><td>Message</td><td>binary string</td></tr>
</tbody>
</table>

-----