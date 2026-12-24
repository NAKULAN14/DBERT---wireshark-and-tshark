# Activity-Based Assignment: Network Traffic Analysis Using Wireshark and TShark

**Module:** DBERT -- Network Traffic Analysis\
**Focus:** Packet capture, protocol identification, display filtering,
and application-layer traffic inspection

## 1. Introduction

Network traffic analysis helps identify the protocols, endpoints, and
communication patterns present on a network. Wireshark provides a
graphical interface for inspecting packet captures, while TShark offers
command-line packet analysis and filtering.

This report documents a practical workflow for capturing and examining
network traffic, focusing on DNS, HTTP, TCP, ARP, and HTTPS.

## 2. Tools and Requirements

-   **Wireshark:** Graphical packet analyser.
-   **TShark:** Command-line version of Wireshark.
-   **Test environment:** A system with an active network interface (for
    example, `eth0`).
-   **Browser-generated traffic:** Used to produce ordinary DNS, HTTP,
    and HTTPS requests during analysis.

Only capture traffic on networks and systems for which you have
permission.

## 3. Implementation and Analysis

### 3.1 Capture network traffic

Open Wireshark and select the active network interface. Start a capture,
then generate ordinary browser traffic by visiting permitted test
websites.

Stop the capture after sufficient packets have been collected.

**Screenshot 1:** Wireshark interface with the active network capture.

### 3.2 Identify common protocols

Use Wireshark's display filter bar to isolate protocols:

``` text
dns
```

This displays DNS packets and helps identify name-resolution activity.

``` text
http
```

This displays HTTP packets that Wireshark can dissect as HTTP.

Other useful display filters include:

``` text
tcp
arp
tls
```

These filters help narrow the packet list to TCP, ARP, and TLS traffic
respectively.

**Screenshot 2:** DNS packets filtered in Wireshark.\
**Screenshot 3:** HTTP packets filtered in Wireshark.

### 3.3 Inspect HTTP requests and payload-bearing traffic

For a more focused inspection of HTTP POST requests that contain payload
data and strings associated with form fields, use this TShark
display/read filter:

``` bash
tshark -r capture.pcapng -Y 'http.request.method == "POST" && tcp.len > 0 && (tcp contains "password" || tcp contains "username")'
```

Here:

-   `-r capture.pcapng` reads an existing capture file.
-   `-Y` applies a Wireshark display filter to the captured packets.
-   `http.request.method == "POST"` selects HTTP POST requests.
-   `tcp.len > 0` excludes TCP packets with no TCP payload, such as
    ACK-only packets.
-   The `tcp contains` conditions look for the specified byte strings in
    the packet payload.

The filter is intended for inspection of authorised test traffic. A
matching string is an indicator for further analysis, not proof that an
application is vulnerable.

### 3.4 Inspect Telnet login traffic

Telnet does not provide transport encryption. In an authorised lab
capture, a focused filter for TCP payload packets containing common
login-field strings can be used:

``` bash
tshark -r capture.pcapng -Y 'tcp.port == 23 && tcp.len > 0 && (tcp contains "login" || tcp contains "password" || tcp contains "username")'
```

This narrows the results to payload-bearing Telnet traffic that contains
one of the specified strings. It excludes packets without TCP payload,
reducing ACK-only noise.

**Screenshot 4:** Filtered application-layer packets in TShark or
Wireshark.

### 3.5 Understand the HTTPS visibility limitation

The `http` display filter is useful for unencrypted HTTP traffic. With
HTTPS, HTTP application data is protected by TLS encryption. Without
decryption, Wireshark can show information such as endpoints and parts
of the TLS handshake, but it cannot directly inspect encrypted HTTP
headers, URLs, or request bodies.

Two common approaches can restore visibility in an authorised test
environment:

1.  **TLS session secrets using `SSLKEYLOGFILE`:** Configure a supported
    browser to write TLS session secrets to a key-log file, then
    configure Wireshark to use that file in its TLS protocol
    preferences. Wireshark can decrypt captured sessions when the
    required secrets are available and the capture contains the relevant
    handshake traffic.
2.  **Proxy-based interception:** Route the test browser through an
    interception proxy such as Burp Suite or mitmproxy and install the
    proxy's CA certificate in the test environment. The proxy terminates
    and re-establishes TLS, allowing inspection of HTTP requests and
    responses.

**Screenshot 5:** TLS traffic in Wireshark.\
**Screenshot 6:** TLS decryption settings or an authorised proxy
inspection view, if performed.

## 4. Key Findings

-   DNS traffic reveals domain-name resolution activity.
-   HTTP traffic can be inspected at the application layer when it is
    unencrypted.
-   TCP and ARP filters help isolate transport-layer and local-network
    activity.
-   Telnet transmits application data without TLS protection, so
    sensitive login information may be exposed in a packet capture.
-   HTTPS protects HTTP application data with TLS. The `http` display
    filter alone cannot reveal encrypted request contents.
-   TShark's `-Y` option applies a display/read filter to packets in an
    existing capture. It is different from `-f`, which applies a capture
    filter while capturing traffic.

## 5. Conclusion

This exercise demonstrates how Wireshark and TShark can be used to
inspect network traffic, identify protocols, and narrow packet captures
to relevant application-layer activity. It also highlights an important
limitation of encrypted protocols: HTTPS traffic cannot be analysed as
plaintext HTTP unless the captured TLS session is legitimately decrypted
or inspected through an authorised interception proxy.

Understanding both the capabilities and limitations of packet-analysis
filters is essential for effective network troubleshooting and security
analysis.

## 6. References

-   Wireshark User's Guide:
    https://www.wireshark.org/docs/wsug_html_chunked/
-   Wireshark Display Filter Reference:
    https://www.wireshark.org/docs/dfref/
-   TShark Manual: https://www.wireshark.org/docs/man-pages/tshark.html
