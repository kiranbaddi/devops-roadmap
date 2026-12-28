---
level: intermediate
---

# Network Utilities

## ping

**Use Case**:
Use this command to check if a endpoint/URL is reachable and find the IP address as well.

**Syntax**

```bash
ping
```

The above command runs continuously till the time user interrupts the command by pressing `Ctrl+c`. If you want to run the ping only for 5 times, use the option -c<no.of.times> as below.

```bash
ping google.com -c5
```

**Expected Output**:

```bash
PING google.com (2a00:1450:4001:c13::64) 56 data bytes
64 bytes from wt-in-f100.1e100.net (2a00:1450:4001:c13::64): icmp_seq=1 ttl=109 time=45.3 ms
64 bytes from wt-in-f100.1e100.net (2a00:1450:4001:c13::64): icmp_seq=2 ttl=109 time=208 ms
64 bytes from wt-in-f100.1e100.net (2a00:1450:4001:c13::64): icmp_seq=3 ttl=109 time=131 ms
64 bytes from wt-in-f100.1e100.net (2a00:1450:4001:c13::64): icmp_seq=4 ttl=109 time=131 ms
64 bytes from wt-in-f100.1e100.net (2a00:1450:4001:c13::64): icmp_seq=5 ttl=109 time=177 ms

--- google.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4006ms
rtt min/avg/max/mdev = 45.262/138.450/207.786/55.007 ms
```

In the above example google.com wsa succesfully resolved and connected without any loss of packets. That means the connection is reliable and you can see the response time for each request as well.

> ping is also available on Windows and all Unix OSes including macos.

If a domain name is unresolvable you would see the below output

```> ping glloog.coml
ping: glloog.coml: Name or service not known
```
When you see some packet drops and packet loss %, that indicates that the endpoint is reachable but the connection is not reliable. Users may expect intermittent issues. 



## telnet

**Use Case:**

 Check if a certain port number on a target machine is open from your machine. particularly useful when you have to check if a certain port is open from your machine to another machine. Let's say if you want to check if port 8080 is open an webserver with the IP address 10.11.202.20 you run the following command:

 ```bash
 telnet 10.11.202.20 8000
```

**Syntax:**

```
telnet <endpoint> <port>
```

- nslookup- Check the DNS resolution of a certain doman
- dig - Same as nslookup but better
- cURL- Command line URL to download files or content from the web. Also used to test API endpoints.  
- wget - Same as cURL but cURL is better for testing http endpoints and for scripting.
