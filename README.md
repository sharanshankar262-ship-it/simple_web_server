# EX01 Developing a Simple Webserver

# Date:8.12.2026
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
from http.server import HTTPServer, SimpleHTTPRequestHandler

server = HTTPServer(("127.0.0.1", 8000), SimpleHTTPRequestHandler)

print("Web Server Started!") print("Open http://127.0.0.1:8000")

server.serve_forever()
<h1>TCP/IP Protocol Suite</h1>

<h3>Name: S. sharan</h3>
<h3>Register Number: 26016882</h3>

<hr>

<h1>TCP/IP Protocol Suite</h1>

<h3>Name: A. Tribhuvan</h3>
<h3>Register Number: 26012417</h3>

<hr>

<h2>Application Layer</h2>
<p>HTTP, HTTPS, FTP, SMTP, DNS, DHCP</p>

<h2>Transport Layer</h2>
<p>TCP, UDP</p>

<h2>Internet Layer</h2>
<p>IP, ICMP, IGMP, ARP</p>

<h2>Network Access Layer</h2>
<p>Ethernet, Wi-Fi, PPP</p>
<p>Ethernet, Wi-Fi, PPP</p>


# OUTPUT:<img width="1097" height="632" alt="image" src="https://github.com/user-attachments/assets/2bb18746-e6ac-4268-a9dd-451ad6635616" />


# RESULT:
The program for implementing simple webserver is executed successfully.
