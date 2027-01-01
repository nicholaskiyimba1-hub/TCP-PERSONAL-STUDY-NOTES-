# My Personal Notes: Network Communication and TCP Foundations

## Introduction

These are my personal notes on network communication and TCP concepts I have studied so far. They cover the fundamentals of communication, physical transmission, network performance, networking models, encapsulation, and TCP through the three-way handshake. They represent my current understanding rather than a claim that I have mastered every mechanism discussed.

## 1. Fundamentals of Communication

I understand communication in networking as the transfer of information from one point to another. A simple communication model is:

**Sender → Channel → Receiver**

A more detailed model is:

**Source → Transmitter → Channel → Receiver → Destination**

Information does not travel through a network as an abstract idea. It must be represented in a form that the communication medium can carry. Copper cables use electrical signals, fibre-optic cables use optical signals, and wireless networks use electromagnetic radio signals.

I need to keep data and signals separate. Data is the information being communicated. A signal is the physical representation used to carry that information. A bit is not a physical object travelling through a cable or through the air. Bits are represented using physical signals.

My basic mental model is:

**Information → Data → Bits → Physical Signal**

At the receiving side, the process is reversed:

**Physical Signal → Bits → Data → Information**

A simplified network communication path is:

**Application data → TCP segment → IP packet → Ethernet/Wi-Fi frame → Physical signal**

At the receiving side, the layers process the information in the reverse direction.

TCP does not directly transmit radio waves, electrical signals, or light. TCP is a Transport Layer protocol. The physical technology underneath TCP determines how the bits are transmitted. Therefore, TCP itself does not have a specific operating frequency. TCP traffic can travel over 2.4 GHz, 5 GHz, or 6 GHz Wi-Fi, cellular radio, Ethernet, or fibre. The frequency belongs to the underlying physical communication technology, not to TCP.

## 2. Frequency and the Electromagnetic Spectrum

Frequency tells me how many cycles occur in one second. Its unit is Hertz, written as Hz. One hertz represents one cycle per second. Kilohertz represents thousands of cycles per second, megahertz represents millions, and gigahertz represents billions.

For example:

**2.4 GHz = 2.4 billion cycles per second**

This does not mean 2.4 Gbit/s. Frequency and bit rate are different measurements.

Frequency and period are related by:

\[
T = \frac{1}{f}
\]

Here, T is the period and f is the frequency. When frequency increases, the period becomes shorter.

Frequency is also related to wavelength:

\[
\lambda = \frac{c}{f}
\]

Here, λ is wavelength, c is the speed of light, and f is frequency. The general relationship is that a higher frequency corresponds to a shorter wavelength when the propagation speed is held constant.

The electromagnetic spectrum can be viewed broadly as radio, microwave, infrared, visible light, ultraviolet, X-ray, and gamma radiation. Networking technologies use particular portions of this spectrum. Wi-Fi commonly uses the 2.4 GHz, 5 GHz, and 6 GHz bands, subject to channel availability and regulatory requirements.

I need to distinguish frequency from bandwidth. Frequency identifies a rate of oscillation. A frequency band is a range of frequencies. For example, a range from 2.400 GHz to 2.420 GHz has a bandwidth of 20 MHz. In this context, frequency describes where the signal operates and bandwidth describes the width of the frequency range. In networking discussions, bandwidth can also refer more generally to the capacity or data rate of a connection, so I need to pay attention to the context.

Modulation is the process of encoding information onto a carrier signal. Modern wireless technologies use modulation techniques such as QAM. The important idea is that bits are encoded onto a physical carrier so they can be transmitted through the communication medium.

Wireless signals can be affected by reflection, refraction, diffraction, absorption, scattering, attenuation, and interference. These effects can influence signal quality and network performance. I should avoid simplistic statements such as saying that 2.4 GHz is always better than 5 GHz. Actual performance depends on distance, obstacles, interference, antennas, channel conditions, and the technology being used.

## 3. Bandwidth, Bit Rate and Network Performance

Bandwidth can have more than one meaning. In the frequency-domain sense, bandwidth is the width of a frequency range. In common networking discussions, bandwidth often refers to the capacity or maximum data rate of a connection. I need to understand the context in which the word is being used.

Bit rate tells me how many bits are transmitted per second. For example, 100 Mb/s represents 100,000,000 bits per second. Dividing by eight gives 12,500,000 bytes per second, or approximately 12.5 MB/s using decimal units. This is a theoretical conversion and does not mean an application will necessarily achieve that useful data rate. Protocol overhead and network conditions affect actual performance.

Throughput is the actual rate at which data is successfully delivered. Goodput focuses on useful application-level data delivered and excludes protocol overhead and retransmitted data. This explains why the useful rate experienced by an application can be lower than the advertised link rate.

## 4. Latency, RTT, Jitter and Packet Loss

Latency is the delay involved in communication. It can include propagation delay, transmission delay, processing delay, and queuing delay.

RTT means Round-Trip Time. It is the time taken for communication to travel to a destination and for the corresponding response to return. RTT is important when studying TCP because TCP operates across networks where communication takes time.

Jitter is variation in delay. If packets experience different delays, the variation between those delays is jitter. Jitter is especially important for applications that are sensitive to timing.

Packet loss occurs when transmitted packets do not successfully reach their destination. Possible causes include congestion, wireless interference, signal degradation, hardware problems, buffer overflow, and routing problems. TCP has mechanisms for responding to problems such as loss. I have not yet studied those mechanisms in detail, so my current understanding is that network problems can cause packet loss or delay, and TCP observes and reacts to their effects.

## 5. Shannon Channel Capacity

The Shannon channel-capacity formula is:

\[
C = B\log_2(1 + S/N)
\]

Here, C is the theoretical channel capacity, B is the channel bandwidth, S is signal power, and N is noise power. The ratio S/N is the signal-to-noise ratio expressed as a linear power ratio.

An important detail is that if the signal-to-noise ratio is provided in decibels, I must convert it to a linear ratio before substituting it into this form of the equation:

\[
S/N = 10^{(SNR_{dB}/10)}
\]

The formula shows that theoretical channel capacity depends on both bandwidth and signal-to-noise conditions. Increasing bandwidth is not the only factor that matters; signal quality also matters.

## 6. Bandwidth-Delay Product

The Bandwidth-Delay Product, or BDP, estimates how much data can be in transit on a network path at one time. The formula is:

\[
BDP = Bandwidth \times RTT
\]

For example, a path with a bandwidth of 100 Mb/s and an RTT of 0.1 seconds has a BDP of:

\[
100,000,000\ \text{bits/s} \times 0.1\ \text{s}
= 10,000,000\ \text{bits}
\]

Dividing by eight gives 1,250,000 bytes, or approximately 1.25 MB using decimal units. My simple mental model is that BDP estimates the amount of data that can be in flight across a path during one round trip.

## 7. Networking Models

Networking is complicated, so responsibilities are divided into layers. Each layer has its own responsibilities and interacts with the layers above and below it. This makes networking easier to design, understand, troubleshoot, and standardize.

The OSI model has seven layers. From top to bottom, they are Application, Presentation, Session, Transport, Network, Data Link, and Physical. TCP operates at Layer 4, the Transport Layer.

The Transport Layer provides transport functions such as connection management, reliable delivery, ordered delivery, flow control, and congestion control. The Network Layer is where IP provides logical addressing and packet forwarding. Ethernet and Wi-Fi provide data-link functions for local-link communication. The Physical Layer concerns the physical representation and transmission of bits, such as electrical signals on copper, optical signals in fibre, and radio signals in wireless networks.

A simplified TCP/IP model has four layers: Application, Transport, Internet, and Network Access. The OSI Application, Presentation, and Session layers broadly map to the TCP/IP Application layer. The OSI Transport layer maps to TCP/IP Transport, the OSI Network layer maps to the Internet layer, and the OSI Data Link and Physical layers map to Network Access.

A traditional HTTPS communication over TCP can be represented as:

**HTTPS → TLS → TCP → IP → Wi-Fi/Ethernet → Physical medium**

This shows that several protocols and technologies work together to move application data. Other deployments may use different transport protocols, so this is an example rather than a universal stack for every form of HTTPS.

## 8. Encapsulation and Decapsulation

Encapsulation happens as data moves down the protocol stack. Each layer adds information needed by that layer. Application data is passed to TCP, which adds a TCP header to create a TCP segment. IP adds an IP header to create an IP packet. The link layer adds its own framing information to create a frame. The physical layer then represents the bits using signals appropriate to the medium.

The simplified process is:

**Application data**

↓

**TCP header + application data = TCP segment**

↓

**IP header + TCP segment = IP packet**

↓

**Link-layer header/trailer + IP packet = frame**

↓

**Physical transmission**

At the destination, decapsulation occurs. The physical signal is received and interpreted, the frame is processed, the IP packet is processed, and the TCP segment is processed. The receiving application is then provided with the relevant data.

I need to remember the distinction between a segment, packet, and frame. TCP uses segments, IP uses packets, and Ethernet or Wi-Fi uses frames.

A port identifies a transport-layer endpoint or service. An IP address identifies a logical network endpoint. A MAC address is used for local-link delivery. These identifiers operate at different layers and should not be treated as interchangeable.

A Layer 2 frame is normally specific to a local link. When traffic crosses a router, the Layer 2 frame is removed and a new frame is created for the next link. The IP packet is forwarded across the network, although some IP fields can change. For example, the IPv4 TTL is decremented by routers, and Network Address Translation can alter addressing information.

Wireshark can display the protocol layers of a captured packet. A simplified view might show Frame, Ethernet II, IPv4, TCP, and then TLS or application data. This provides a practical way to observe encapsulation.

## 9. Introduction to TCP

TCP means Transmission Control Protocol. It is a transport-layer protocol that provides reliable and ordered communication between application endpoints across IP networks. It provides a controlled, ordered byte stream using sequence numbers, acknowledgements, retransmissions, flow control, and congestion control.

IP does not guarantee that packets will arrive correctly. Packets can be lost, duplicated, reordered, or delayed. TCP provides mechanisms above IP to deal with these problems.

The major TCP responsibilities I have studied are connection management, reliable delivery, ordered delivery, flow control, and congestion control. I have not yet studied every mechanism in depth.

TCP is connection-oriented because it establishes connection state before normal application data exchange. The basic connection-establishment process is:

**SYN → SYN-ACK → ACK**

Once established, a TCP connection is full-duplex, meaning data can travel in both directions. Each direction has its own sequence-number space.

TCP is byte-stream oriented. It provides an ordered stream of bytes rather than preserving application messages as separate network messages. This is why TCP sequence numbers relate to byte positions.

TCP and IP have different responsibilities. IP handles logical addressing and packet forwarding. TCP handles transport communication and provides mechanisms for reliability, ordering, flow control, and congestion control. TCP does not choose the network route.

TCP does not automatically encrypt application data. For example, HTTPS normally uses HTTP protected by TLS, while TLS provides cryptographic security. TCP itself is not an encryption protocol.

Examples of applications and protocols that commonly use TCP include SSH, HTTP/1.1, HTTP/2, FTP, SMTP, IMAP, and POP3. HTTPS commonly uses TCP when deployed with HTTP/1.1 or HTTP/2, while HTTP/3 uses QUIC over UDP.

## 10. TCP Ports, Sockets and Connections

TCP ports are 16-bit numbers, so the numerical range is 0 to 65535. The traditional IANA categories are the System Ports, also called Well-Known Ports, from 0 to 1023; User Ports, also called Registered Ports, from 1024 to 49151; and Dynamic or Private Ports from 49152 to 65535. Operating systems can use different ephemeral-port ranges, so the actual client source-port range is not universal.

TCP port 22 is commonly associated with SSH, port 25 with SMTP, port 53 with DNS over TCP, port 80 with HTTP, and port 443 with HTTPS. These are conventions. A port number alone does not prove which application is running on that port.

A server normally listens on a known service port, while a client normally receives an ephemeral source port. For example:

**192.168.1.20:52341 → 142.250.10.10:443**

In this example, 192.168.1.20 is the client IP address, 52341 is the client source port, 142.250.10.10 is the server IP address, and 443 is the server destination port.

A socket is an operating-system networking abstraction associated with a communication endpoint and its protocol and state. A simplified endpoint description is an IP address, port, and transport protocol, although the precise meaning of socket depends on the operating-system API and context.

A TCP connection is commonly identified by its four-tuple: source IP address, source port, destination IP address, and destination port. This allows many clients to connect to the same server port because their source addresses and/or source ports differ.

A server can have a listening socket on port 443 while also maintaining many established TCP connections that use destination port 443. The listening socket waits for new connections, while each established connection has its own connection context.

Network Address Translation can change private IP addresses and port numbers as traffic passes through a NAT device. Network investigations may therefore require NAT translation logs to correlate internal and external communications.

An open or reachable port does not automatically mean that a service is vulnerable. A scan can show that a port is reachable, but the service, version, configuration, and security state must still be investigated.

## 11. TCP Segment and Header

A TCP segment consists of a TCP header and optional TCP payload. The minimum TCP header is 20 bytes, and TCP options can make it larger.

The TCP header contains source and destination ports, sequence number, acknowledgment number, data offset, reserved bits, control flags, window size, checksum, urgent pointer, and optional fields. Padding may be used so the header length is aligned to a 32-bit boundary.

The sequence number tracks the position of bytes in the TCP byte stream. If a segment starts at sequence number 1000 and carries 500 bytes of data, the next sequence position is 1500.

The acknowledgment number indicates the next byte expected by the receiver. An ACK value of 1500 conceptually acknowledges all bytes up to 1499 and indicates that byte 1500 is expected next, assuming the relevant sequence space and data have been received in order.

I need to keep the ACK flag and acknowledgment number separate. The ACK flag indicates that the acknowledgment field is significant. The acknowledgment number contains the actual value.

The TCP window field relates to flow control. The receiver advertises how much data it is currently prepared to accept. Two important concepts are the receiver's advertised receive window, commonly written as rwnd, and the sender's congestion window, commonly written as cwnd. A simplified view of the amount the sender may have in flight is limited by the smaller of rwnd and cwnd. The detailed congestion-control algorithms require further study.

The TCP checksum helps detect corruption in the TCP segment and its associated pseudo-header information. It does not provide encryption or cryptographic authentication.

The Data Offset field tells TCP how large the TCP header is. It is measured in 32-bit words. This is necessary because TCP options can make the header larger than the basic 20-byte header.

## 12. TCP Options and MSS

TCP can include options in its header. Examples include Maximum Segment Size, Window Scale, Selective Acknowledgment Permitted, Selective Acknowledgment, and timestamps. I have encountered these options while studying the TCP header and handshake, but I have not yet studied all their mechanisms in depth.

MSS means Maximum Segment Size. It refers to the maximum amount of TCP payload that a sender is prepared to receive in a single TCP segment. MSS is different from MTU, which is the maximum IP packet size supported by a link.

For a basic IPv4 example with a 1500-byte MTU, a 20-byte IPv4 header, and a 20-byte TCP header, the usual MSS calculation is:

**MSS = 1500 - 20 - 20 = 1460 bytes**

For a basic IPv6 example with a 1500-byte MTU, a 40-byte IPv6 header, and a 20-byte TCP header, the calculation is:

**MSS = 1500 - 40 - 20 = 1440 bytes**

These examples assume no additional IP or TCP headers affecting the calculation. TCP options increase the TCP header size on packets carrying those options, but the MSS value is negotiated as a limit on TCP data and is not simply recalculated from every individual segment's header length.

The distinction I need to remember is that MTU describes the maximum IP packet size on a link, while MSS describes the maximum TCP payload size in a segment. They are related but are not the same measurement.

## 13. TCP Flags

TCP flags are control bits in the TCP header. The flags I have studied include SYN, ACK, FIN, RST, PSH, URG, ECE, CWR, and NS.

SYN means Synchronize. It is used during TCP connection establishment and is associated with synchronizing sequence-number state. ACK indicates that the acknowledgment field is meaningful. The actual acknowledgment value is stored in the acknowledgment-number field.

FIN means Finish. It indicates that one side has finished sending data in one direction. It does not necessarily mean that the entire full-duplex connection immediately disappears. RST means Reset and is associated with an abrupt reset or rejection of a connection. A useful distinction is that FIN is part of an orderly close, while RST resets the connection.

PSH means Push. It is associated with the handling of received data and indicates that the data should be pushed to the receiving application without waiting for additional buffering. It should not be remembered simply as meaning important data. URG relates to the TCP urgent-pointer mechanism and is uncommon in modern application use.

ECE and CWR are related to Explicit Congestion Notification, or ECN. ECE is ECN Echo, and CWR is Congestion Window Reduced. ECN can allow congestion information to be signalled through packet marking rather than relying only on packet loss. NS is an additional, less commonly encountered ECN-related flag.

TCP flags are not limited to one flag at a time. A segment can contain SYN, SYN and ACK, FIN and ACK, PSH and ACK, or RST and ACK, depending on its purpose and context.

Flags can provide useful evidence during traffic analysis, but I should not interpret one flag pattern as proof of an attack or problem. Repeated SYN packets could result from normal retransmission, packet loss, network problems, scanning, service problems, firewall behaviour, or a SYN-flood attack. A flag is evidence that needs context.

## 14. TCP Three-Way Handshake

TCP establishes connection state before normal application data exchange. The connection-establishment process uses three segments:

**SYN → SYN-ACK → ACK**

For an example, consider a client at 192.168.1.20 using source port 52341 and a server at 192.168.1.10 listening on port 443.

The client sends a SYN with an initial sequence number of 1000. The server responds with SYN and ACK flags, an initial sequence number of 5000, and an acknowledgment number of 1001. The server is acknowledging the client's SYN and sending its own SYN. The acknowledgment is 1001 because the SYN consumes one sequence number.

The client then sends the final ACK with sequence number 1001 and acknowledgment number 5001. The client is acknowledging the server's SYN. At this point, the TCP connection is established.

A SYN consumes one sequence number. Therefore, a client SYN at sequence number 1000 makes the next client sequence position 1001. Similarly, a server SYN at sequence number 5000 makes the next server sequence position 5001. A pure ACK normally does not consume a sequence number. TCP data consumes sequence numbers according to the number of payload bytes, and FIN also consumes one sequence number.

TCP options can be negotiated during the SYN exchange. Examples include MSS, Window Scale, SACK Permitted, and timestamps. The handshake therefore carries information used to establish connection state and negotiate certain TCP characteristics.

## 15. Handshake Problems

If the client's SYN does not reach the server, the client can retransmit the SYN. If the server's SYN-ACK does not successfully reach the client, the server can retransmit its SYN-ACK. TCP includes mechanisms for dealing with communication problems, although I have not yet studied retransmission behaviour in depth.

If a SYN reaches a host where no service is listening on the requested port, the host may respond with an RST instead of a SYN-ACK. This indicates that the connection request was reset or rejected rather than established. An RST should not automatically be interpreted as evidence of an attack.

## 16. Basic TCP States

I have learned a simplified view of the states involved in establishing a TCP connection. On the client side, the sequence can be represented as:

**CLOSED → SYN-SENT → ESTABLISHED**

On the server side, it can be represented as:

**LISTEN → SYN-RECEIVED → ESTABLISHED**

The client begins by sending a SYN and enters SYN-SENT. The server is normally listening for incoming connections. After receiving the SYN, the server responds with SYN-ACK and enters SYN-RECEIVED. After the final ACK is received, the connection reaches ESTABLISHED. This is only a simplified view; the complete TCP state machine includes additional states for connection closing and other conditions.

## 17. Viewing the Handshake in Wireshark

Wireshark can make the three-way handshake visible. A basic handshake can appear as SYN, SYN-ACK, and ACK packets in the relevant connection. When examining a capture, I can inspect source and destination IP addresses, source and destination ports, sequence numbers, acknowledgment numbers, TCP flags, and TCP options.

This gives me a practical way to connect the theory to actual network traffic. I must still correlate the packets correctly and account for retransmissions, missing packets, capture-point limitations, and possible offloading effects when interpreting what the capture shows.

## 18. Putting Everything Together

The concepts I have studied are connected. A user starts with information in an application. That information becomes application data. TCP can add a TCP header, producing a TCP segment. IP adds its own header, producing an IP packet. The link layer adds framing information, producing a frame. The physical layer represents the bits using signals.

Depending on the technology, those signals may be electrical, optical, or radio signals. In a Wi-Fi network, physical transmission can occur in a radio band such as 2.4 GHz, 5 GHz, or 6 GHz. This is where the frequency concept connects to TCP, but TCP itself is not the radio technology.

The relationship can be represented as:

**Application data → TCP → IP → Ethernet/Wi-Fi → Physical transmission**

My broader mental model is:

**Information → Data → Protocol processing → Bits → Encoding/modulation → Physical signal → Medium → Physical signal → Decoding → Bits → Protocol processing → Data → Information**

This connects physical networking concepts with transport-layer concepts.

## 19. Important Distinctions I Need to Remember

Frequency tells me how many cycles occur per second. Bandwidth can describe the width of a frequency range or, in common networking usage, the capacity of a connection. Frequency is not the same as bit rate. A frequency of 2.4 GHz does not mean a bit rate of 2.4 Gbit/s.

Bit rate is a transmission rate, while throughput is the actual successful delivery rate. Latency is delay, while throughput is the amount of data successfully delivered over time. A network can have high throughput and high latency at the same time.

IP handles logical addressing and packet forwarding. TCP handles transport-level communication and provides mechanisms for reliability, ordering, flow control, and congestion control. An IP address identifies a logical network endpoint, while a port identifies a transport-layer endpoint. A port is a number, while a socket is an operating-system networking abstraction associated with an endpoint and connection context.

TCP produces segments, IP produces packets, and Ethernet or Wi-Fi carries frames. MTU is the maximum IP packet size supported by a link, while MSS is the maximum TCP payload size in a segment. The ACK flag indicates that the acknowledgment field is meaningful, while the acknowledgment number contains the actual value. FIN is used for orderly closure in one direction, while RST resets a connection.

TCP does not have a specific operating frequency. The underlying physical communication technology determines the frequency or physical transmission method.

## 20. My Current Understanding

At this stage, I understand TCP as one part of a larger communication system. I should not think about TCP as if it directly sends data through radio waves or cables. I should think in layers.

The application creates information. Protocols represent and process that information. TCP provides transport-layer communication. IP provides logical addressing and forwarding. Ethernet or Wi-Fi handles local-link communication. The physical layer carries the bits using electrical, optical, or electromagnetic signals.

This explains why frequency is connected to TCP without frequency being a property of TCP itself. For example, a TCP connection can travel over 5 GHz Wi-Fi. The Wi-Fi transmission uses the 5 GHz radio band, while TCP continues to operate at the Transport Layer. The concepts are connected because TCP data is carried by lower layers, but they are not the same thing.

## 21. Quick Review Questions

When I return to these notes, I should be able to explain the difference between data and a signal, how information moves from an application to a physical medium, and why bits are represented by physical signals rather than being physical objects travelling through a network.

I should also be able to explain frequency, the meaning of 2.4 GHz, the relationship between frequency and wavelength, the difference between frequency and bandwidth, modulation, and the physical effects that can affect wireless signals.

For network performance, I should be able to distinguish bit rate, throughput, goodput, latency, RTT, jitter, and packet loss. I should understand what the Shannon channel-capacity formula describes, why the signal-to-noise ratio must be linear in the formula, and what the Bandwidth-Delay Product represents.

For networking models and encapsulation, I should be able to name the seven OSI layers, identify the layer where TCP and IP operate, explain the roles of Ethernet and Wi-Fi, describe the TCP/IP model, and distinguish a TCP segment from an IP packet and a link-layer frame. I should also be able to explain encapsulation, decapsulation, and the difference between a port, an IP address, and a MAC address.

For TCP, I should be able to explain what TCP provides, why it is connection-oriented, what full-duplex and byte-stream communication mean, what a TCP four-tuple identifies, what a socket represents, and why an open port does not automatically indicate a vulnerability.

For the TCP header, I should understand sequence numbers, acknowledgment numbers, the ACK flag, the window field, the checksum, the Data Offset field, MSS, and the difference between MSS and MTU. I should be able to explain the purpose of SYN, ACK, FIN, RST, PSH, URG, ECE, CWR, and NS, while remembering that a flag pattern needs context before I draw a conclusion.

For the three-way handshake, I should be able to describe SYN, SYN-ACK, and ACK, explain why SYN consumes one sequence number, and work through the example in which the client's initial sequence number is 1000 and the server's is 5000. I should understand what can happen if a SYN or SYN-ACK is lost, what response may occur when a SYN reaches a closed port, which TCP options can appear during the handshake, and which basic states are involved in connection establishment.

The most important question is whether TCP has a specific operating frequency. The answer is no. TCP is a Transport Layer protocol. The underlying physical communication technology determines the frequency or physical transmission method.

## Final Mental Picture

The simplest picture I want to remember is:

**Application → TCP → IP → Ethernet/Wi-Fi → Physical medium**

For wireless communication, TCP data is carried in an IP packet, which is carried in a Wi-Fi frame and transmitted as a radio signal. At the receiving side, the signal is received and processed through the Wi-Fi, IP, and TCP layers before the application receives its data.

The most important distinction for me is:

> **TCP does not operate at a particular frequency. TCP operates at the Transport Layer, while the underlying physical technology determines how the bits are physically transmitted.**

These notes represent my current understanding through the TCP three-way handshake.
