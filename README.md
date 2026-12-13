# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
from http.server import HTTPServer,BaseHTTPRequestHandler

content='''
<html>
<head>
<title> My web server</title>
</head>
<body><center>
    <h1>TCP/IP Protocol Suite</h1>
    <table border="5" cell panding="1" align="center">
        <tr>
            <th>TCP/IP Layer</th>
            <th>Key Protocols</th>
       </tr>
       <tr>
            <td>Application Layer</td>
            <td>HTTP, FTP, SMTP, DNS,</td>
       </tr>
       <tr>
            <td>Transport Layer</td>
            <td>TCP, UDP</td>
       </tr>
       <tr>
            <td>Internet Layer</td>
            <td>IP (IPv4, IPv6), ICMP, ARP</td>
       </tr>
       <tr>
            <td>Network Access Layer</td>
            <td>Ethernet, Wi-Fi (IEEE 802.11), PPP</td>
       </tr>
    </table>
</center>
</body>
</html>
'''

class MyServer(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Get request received...")
        self.send_response(200) 
        self.send_header("content-type", "text/html")       
        self.end_headers()
        self.wfile.write(content.encode())

print("This is my webserver") 
server_address =('',8000)
httpd = HTTPServer(server_address,MyServer)
httpd.serve_forever()

# OUTPUT:
<img width="1917" height="1070" alt="Screenshot 2026-12-13 172007" src="https://github.com/user-attachments/assets/0355939f-f4ed-4bf1-b335-7cc1628995f9" />


# RESULT:
The program for implementing simple webserver is executed successfully.
