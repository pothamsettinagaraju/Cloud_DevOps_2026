1. What is Networking?
Networking is the communication between two or more devices.
Example:
	• Your laptop accesses Google
	• Your application connects to a database
2. What is an IP Address?
Provides a unique ip address for ur device which is connected to network
Example:
192.168.1.10
Think of it as a house address.
Just like a courier needs your home address, data packets need an IP address.
To generate unique ip for each device we follow ipv4 standards
Commands to check ip address of laptop:ipconfig
Types of ip address
Public IP
Accessible from internet.
Example:
8.8.8.8
(Google DNS)
Private IP
Used inside organization/home networks.
Ranges:
10.0.0.0 – 10.255.255.255
172.16.0.0 – 172.31.255.255
192.168.0.0 – 192.168.255.255
Example:
192.168.1.20
6. What is Subnet?
Large networks are divided into smaller networks.
Example:
Network:
192.168.1.0/24
Contains:
192.168.1.1
192.168.1.2
...
192.168.1.254
Subnetting helps:
	• Security
	• Management
	• Resource separation
Here we have 2 types of subnet 
1.public subnet:access to internet
2.private subnet:no access to internet
7. CIDR Notation
Cidr(classless inter-domain routing) is a method to divide IP networks without using class A,B,C.It uses prefix length like /8 ,/24 etc
Example:
10.0.0.0/24
/24 means 24 bits are networking bits, remaining bits are host bits
Total bits in ipv4=32 bits
Network bits =24
Host bits=32-24=8
24 ones +8 zeros
Binary :11111111.11111111.1111111.00000000
Convert:255.255.255.0
Common CIDRs:
CIDR	IP Count	Class
/32	1	D
/24	256	C
/16	65,536	B
/8	16 million	A
3. What is a Port?
A port identifies a service running on a server.
Example:
Your EC2 server has IP:
10.0.1.10
Multiple applications can run on same server.so we use server ip address with unique port to access the particular application
Ports differentiate them.
Service	Port
SSH	22
HTTP	80
HTTPS	443
FTP	21
MySQL	3306
PostgreSQL	5432
Jenkins	8080
Kubernetes API	6443
Example:
http://10.0.1.10:8080
Connects to Jenkins running on port 8080.
4. What is DNS?
Dns stands for Domain Name System.It converts domain names to ip address.without dns we need to remember ip address instead of names.
In AWS, Route 53 is commonly used to manage DNS records.It works over UDP port 53
Common dns records
Record Type	Purpose	Example
A	Maps domain to IPv4 address	myapp.com → 192.168.1.10
AAAA	Maps domain to IPv6 address	myapp.com → IPv6 address
CNAME	Creates an alias	www.myapp.com → myapp.com
MX	Mail server record	Gmail routing
TXT	Verification/Security	SPF, DKIM records
NS	Name server information	Route 53 Name Servers
HTTP vs HTTPS
HTTP is a protocol used to transfer data between a client and a server, while HTTPS is the secure version of HTTP that uses SSL/TLS encryption. HTTP uses port 80, whereas HTTPS uses port 443. HTTPS protects sensitive information such as passwords, credit card details, and API data from interception and is the standard for production applications.
Feature	HTTP	HTTPS
Full Form	HyperText Transfer Protocol	HyperText Transfer Protocol Secure
Security	Not encrypted	Encrypted using SSL/TLS
Port	80	443
Data Protection	Data can be intercepted	Data is encrypted and secure
URL	http://example.com	https://example.com
Browser Indicator	"Not Secure"	🔒 Lock icon

• HTTP = Open Letter ✉️ (anyone can read).User ----> Website
• HTTPS = Sealed Envelope 🔒 (only sender and receiver can read).User ---- SSL/TLS Encryption ----> Website
What is a Reverse Proxy?
A Reverse Proxy is a server that sits between clients (users) and your backend servers.
Instead of users directly accessing your application server, they send requests to the reverse proxy, which forwards the requests to the appropriate backend server.
Reverse proxies are used for load balancing, SSL termination, security, caching, and high availability. Common reverse proxy solutions include Nginx, HAProxy, Traefik, and AWS Application Load Balancer.
What is a Load Balancer?
A Load Balancer is a device or service that distributes incoming traffic across multiple servers so that no single server gets overloaded.
A Load Balancer distributes incoming user requests across multiple backend servers to improve performance, scalability, and availability. It performs health checks and automatically routes traffic to healthy servers. In AWS, services like Application Load Balancer (ALB) and Network Load Balancer (NLB) are commonly used to distribute traffic across EC2 instances.
Reverse Proxy	Load Balancer
Hides backend servers	Distributes traffic
Can work with one server	Usually works with multiple servers
Provides SSL termination, caching	Provides traffic distribution
Example: Nginx	ALB, NLB, HAProxy, Nginx
Note: Nginx can act as both a reverse proxy and a load balancer.

Difference between ALB and NLB?
ALB  is for websites and apps (HTTP/HTTPS)
Oparats at layer 7 
Dynamic ip address(change via DNS)
, while a NLB is for high-speed raw network traffic(TCP/UDP)
Opartes at layes 4
Static ip address per AZ


