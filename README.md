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
from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TCP/IP Protocol Suite</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f6f9;
            margin: 0;
            padding: 20px;
            color: #333;
        }
        .container {
            max-width: 850px;
            margin: 20px auto;
            background: #ffffff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }
        h1 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 5px;
        }
        .student-info {
            text-align: center;
            background-color: #eef2f7;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 25px;
            font-size: 16px;
            color: #1a252f;
            border-left: 5px solid #3498db;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        th, td {
            border: 1px solid #dcdde1;
            padding: 14px;
            text-align: left;
        }
        th {
            background-color: #2c3e50;
            color: #ffffff;
            font-size: 16px;
        }
        tr:nth-child(even) {
            background-color: #f9fbfd;
        }
        tr:hover {
            background-color: #f1f5f9;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>TCP/IP Protocol Suite</h1>
        
        <div class="student-info">
            <strong>Name:</strong> [YOUR NAME] &nbsp;|&nbsp; 
            <strong>Register Number:</strong> [YOUR REGISTER NUMBER]
        </div>

        <table>
            <thead>
                <tr>
                    <th>Layer No.</th>
                    <th>TCP/IP Layer</th>
                    <th>Protocols</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>4</td>
                    <td><strong>Application Layer</strong></td>
                    <td>HTTP, HTTPS, FTP, TFTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP</td>
                </tr>
                <tr>
                    <td>3</td>
                    <td><strong>Transport Layer</strong></td>
                    <td>TCP (Transmission Control Protocol), UDP (User Datagram Protocol), SCTP</td>
                </tr>
                <tr>
                    <td>2</td>
                    <td><strong>Internet Layer</strong></td>
                    <td>IP (IPv4, IPv6), ICMP, IGMP, ARP, RARP, IPsec</td>
                </tr>
                <tr>
                    <td>1</td>
                    <td><strong>Network Access (Link) Layer</strong></td>
                    <td>Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), PPP, Token Ring, Frame Relay, ATM</td>
                </tr>
            </tbody>
        </table>
    </div>
</body>
</html>
"""

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Request received from client...")
        self.send_response(200)
        self.send_header('Content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('127.0.0.1', 8000)
httpd = HTTPServer(server_address, MyHandler)
print("My webserver is running on http://127.0.0.1:8000 ...")
httpd.serve_forever()

# OUTPUT:
<img width="1917" height="1077" alt="Screenshot 2026-12-13 180656" src="https://github.com/user-attachments/assets/aab56f71-6fd7-4650-a33c-29ebd1fa4027" />



# RESULT:
The program for implementing simple webserver is executed successfully.
