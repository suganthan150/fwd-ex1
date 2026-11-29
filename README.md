# EX01 Developing a Simple Webserver
## Date: 28/11/2026
## Register no: 26012354
## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:

```
from http.server import HTTPServer, BaseHTTPRequestHandler content = """

<title>Networking Devices</title>

<h1>Networking Devices in Computer Networks</h1>

<h2>1. Modem</h2>
<p>A modem converts digital signals into analog signals and vice versa. 
It connects a computer network to the Internet.</p>

<h2>2. Hub</h2>
<p>A hub connects multiple computers in a network. 
It sends data to all connected devices.</p>

<h2>3. Switch</h2>
<p>A switch connects devices within a LAN. 
It forwards data only to the intended destination device.</p>

<h2>4. Router</h2>
<p>A router connects different networks and forwards data packets 
using IP addresses.</p>

<h2>5. Repeater</h2>
<p>A repeater regenerates weak signals to extend the communication 
distance in a network.</p>

<h2>6. Bridge</h2>
<p>A bridge connects two LAN segments and filters data based on 
MAC addresses.</p>

<h2>7. Gateway</h2>
<p>A gateway connects networks that use different protocols 
and allows communication between them.</p>

<h2>8. Network Interface Card (NIC)</h2>
<p>A NIC allows a computer to connect to a network through 
wired or wireless communication.</p>

<h2>Differences Between Networking Devices</h2>

<table border="1">
    <tr>
        <th>Device</th>
        <th>Function</th>
        <th>OSI Layer</th>
    </tr>
    <tr>
        <td>Hub</td>
        <td>Sends data to all devices</td>
        <td>Physical</td>
    </tr>
    <tr>
        <td>Switch</td>
        <td>Forwards data using MAC address</td>
        <td>Data Link</td>
    </tr>
    <tr>
        <td>Router</td>
        <td>Connects different networks using IP address</td>
        <td>Network</td>
    </tr>
    <tr>
        <td>Repeater</td>
        <td>Regenerates signals</td>
        <td>Physical</td>
    </tr>
    <tr>
        <td>Bridge</td>
        <td>Connects LAN segments</td>
        <td>Data Link</td>
    </tr>
    <tr>
        <td>Gateway</td>
        <td>Connects different network systems</td>
        <td>Multiple Layers</td>
    </tr>
    <tr>
        <td>Modem</td>
        <td>Converts signals</td>
        <td>Physical / Data Link</td>
    </tr>
    <tr>
        <td>NIC</td>
        <td>Connects a computer to a network</td>
        <td>Physical / Data Link</td>
    </tr>
</table>

<h2>Contribution to Efficient Data Communication</h2>

<ul>
    <li>Connects multiple computers and devices.</li>
    <li>Improves data transmission speed and efficiency.</li>
    <li>Reduces unnecessary network traffic.</li>
    <li>Extends network coverage and communication distance.</li>
    <li>Enables communication between different networks.</li>
    <li>Provides reliable data transmission.</li>
</ul>

<h2>Conclusion</h2>
<p>Networking devices play an important role in computer networks.
Each device performs a specific function to ensure reliable,
efficient and smooth data communication.</p>

""" class myhandler(BaseHTTPRequestHandler): def do_GET(self): print("request received") self.send_response(200) self.send_header('content-type', 'text/html; charset=utf-8') self.end_headers() self.wfile.write(content.encode()) server_address = ('',880) httpd = HTTPServer(server_address,myhandler) print("my webserver is running...") httpd.serve_forever()
```
## OUTPUT:

<img width="1037" height="496" alt="Screenshot 2026-11-29 152928" src="https://github.com/user-attachments/assets/e25b2fe9-3441-4371-aded-1c8b86fee462" />
<img width="1035" height="492" alt="Screenshot 2026-11-29 152942" src="https://github.com/user-attachments/assets/e2c6dcd3-4bcb-468a-bd84-7bf98d4a7ea0" />
<img width="1030" height="508" alt="Screenshot 2026-11-29 153006" src="https://github.com/user-attachments/assets/361ee70e-a68d-4907-8ec4-6f577e3d34c5" />

## RESULT:
The program for implementing simple webserver is executed successfully.

