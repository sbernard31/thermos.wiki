
This page aims to list Critical (D)TLS features for IoT.

You can discuss about this page using [this issue](https://github.com/sbernard31/thermos/issues/1).

## (D)TLS 1.2

(D)TLS 1.3 is the future of Transport Layer Security but lot of standard still rely on version 1.2.

Here is the list of RFCs / specifications used to identified needs : 

- [RFC7925](https://www.rfc-editor.org/rfc/rfc7925) - TLS / DTLS 1.2 Profiles for the Internet of Things,
- [RFC9257](https://www.rfc-editor.org/rfc/rfc9257.html) - Guidance for External Pre-Shared Key (PSK) Usage in TLS (About TLS 1.3 but probably true for 1.2 too)
- [Lightweight M2M / LWM2M](https://github.com/eclipse-leshan/leshan/wiki/Lightweight-M2M-Specification) from version 1.0.x to 1.2.x,
- [RFC7252 - 9.  Securing CoAP](https://www.rfc-editor.org/rfc/rfc7252#section-9) - The Constrained Application Protocol (CoAP)
- [RFC8323 - 9.1.  TLS Binding for CoAP over TCP](https://www.rfc-editor.org/rfc/rfc8323#section-9.1) - CoAP (Constrained Application Protocol) over TCP, TLS, and WebSockets

<table>
<tr>
 <th scope="col">Features</th>
 <th scope="col">Why?</th>
 <th scope="col">Usages</th>
 <th scope="col">Protocols</th>
</tr>
<tr>
 <td>Pre-Shared Key (PSK)  authentication</td>
 <td>
  <p style="font-style:italic">
Pre-Shared Key for (D)TLS 1.2 :  PSK is one of the most basic techniques for TLS/DTLS since it is both computationally efficient and bandwidth conserving.  
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925#section-4.2">RFC7925 § Section4.2 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
  <p style="font-style:italic">
"The pre-shared key profile offers the most efficient solution for integration of TLS/DTLS into LwM2M since pre-shared ciphersuites recommended in [RFC7925] require a minimum amount of flash space as well as RAM size. Symmetric cryptographic algorithms require only a minimal computational overhead. The size of the exchanged messages is also kept at a minimum. There is, however, a downside as well: symmetric keys need to be pre-configured to both communication endpoints."
  </p>
  <p>
  (source : <a href="https://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#5-2-8-0-528-Credential-Types">LWM2M-v1.1.1@transport§5.2.8. Credential  Types</a>)
  </p>
 </td>
 <td>
<a href="https://www.rfc-editor.org/rfc/rfc9257.html#name-use-cases">RFC 9257-Guidance for External Pre-Shared Key (PSK) Usage in TLS § 5.1. Use Cases</a>.
 </td>
 <td>
  <ul>
    <li>Mandatory for LwM2M v1.0.x</li>
    <li>Recommended for DTLS/TLS Profiles for the IoT</li>
    <li>Used for CoAP</li>
    <li>Used by LwM2M v1.1.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Raw Public Key (RPK) authentication</td>
 <td>
  <p style="font-style:italic">
The use of raw public keys with TLS/DTLS, as defined in [[RFC7250](https://www.rfc-editor.org/rfc/rfc7250)], is the first entry point into public key cryptography without having to  pay the price of certificates and a public key infrastructure (PKI).  
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-4.3">RFC7925 § Section4.3 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
  <p style="font-style:italic">
"The raw public key profile offers features that sit between the pre-shared key and the certificate-based profile and combines the benefits of these two profiles. The use of asymmetric cryptography offers improved security but avoids the overhead associated with certificates and the PKI."
  </p>
  <p>
  (source : <a href="https://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#5-2-8-0-528-Credential-Types">LWM2M-v1.1.1@transport§5.2.8. Credential  Types</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Mandatory for CoAP</li>
  <li>Recommended for DTLS/TLS Profiles for the IoT</li>
  <li>Used by LwM2M v1.0.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Certificate-based (X509) authentication</td>
 <td>
  <p style="font-style:italic">
"The certificate-based profile re-uses widely deployed X.509 certificates. This allows both tools as well as existing infrastructure, such as Certification Authorities (CAs) and the Public Key Infrastructure (PKI), to be re-used. Unlike the typical web browser use of certificates, [RFC7925] specifies the use of certificates for mutual authentication between clients and servers. The use of certificates comes at a price: The use of asymmetric cryptography is more complex to implement, requires more bandwidth for the exchanged messages, is computationally more demanding, and requires a larger code size as well as more RAM. The benefits are, in addition to the re-use of existing technologies, the need to only share the certificates with other communication partners in an authentic fashion and to keep the private key local to each party (at least in the case where EST is used). This property of asymmetric cryptography reduces the risk of exposing private keying material."
  </p>
  <p>
 (source : <a href="https://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#5-2-8-0-528-Credential-Types">LWM2M-v1.1.1@transport§5.2.8. Credential  Types</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Recommended for DTLS/TLS Profiles for the IoT</li>
  <li>Used by CoAP</li>
  <li>Used by LwM2M v1.0.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Connection ID</td>
 <td>
  <p style="font-style:italic">
"In DTLS as specified in RFC 6347, the IP address and port of the peer are used to identify the DTLS association. Unfortunately, in some cases, such as NAT rebinding, these values are insufficient. This is a particular issue in the Internet of Things when devices enter extended sleep periods to increase their battery lifetime. The NAT rebinding leads to connection failure, with the resulting cost of a new handshake."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc9146.html#section-1">RFC9146 § Section 1 - Connection Identifier for DTLS 1.2</a>)
  </p>
  <p>
CID is key feature to limit handshake in dynamic IP environment. (and could also <a href="https://github.com/eclipse-californium/californium/wiki/DTLS-1.2-connection-ID-based-load-balancer">be used for load balancing</a> at server side when cluster is used)
  </p>
 </td>
 <td>
  <a href="https://datatracker.ietf.org/doc/html/rfc8576#section-5.3.2">Mobility and IP Network Dynamics</a>
 </td>
 <td>
  <ul>
  <li>Used by LwM2M v1.1.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>AES_128_CCM_8 Cipher</td>
 <td>
  <p style="font-style:italic">
" AES-CCM provides both authentication and confidentiality and uses as its only primitive the AES encrypt operation (the AES decrypt operation is not needed).  This makes it amenable to compact implementations, which is advantageous inconstrained environments."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc6655#section-1">RFC6655 § Section 1 -  AES-CCM Cipher Suites for Transport Layer Security (TLS)</a>)
  </p>
 </td>
 <td></td>
 <td>
  When PSK is used TLS_PSK_WITH_AES_128_CCM_8 is : 
  <ul>
  <li>Mandatory for CoAP</li>
  <li>Mandatory DTLS/TLS Profiles for the IoT</li>
  <li>Mandatory v1.0.x to v1.2.x</li>
  </ul>
  When RPK or X509 is used TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8 is : 
  <ul>
  <li>Mandatory for CoAP</li>
  <li>Mandatory DTLS/TLS Profiles for the IoT</li>
  <li>Mandatory v1.0.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Session Resumption</td>
 <td>
  <p style="font-style:italic">
"Constrained clients MUST implement session resumption to improve the performance of the handshake.  This will lead to a reduced number of message exchanges, lower computational overhead (since only symmetric cryptography is used during a session resumption exchange), and session resumption requires less bandwidth."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-7">RFC7925 § Section7 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Required for DTLS/TLS Profiles for the IoT</li>
  <li>Recommended by LwM2M v1.0.x to v1.2.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>"cached_info" extension - <a href="https://www.rfc-editor.org/rfc/rfc7924">RFC7924</td>
 <td>
  <p style="font-style:italic">
"Support of the "cached_info" extension is REQUIRED.  Caching   certificate chains allows the client to reduce the communication overhead significantly, otherwise the server would provide the end- entity certificate and the certificate chain with every full DTLS handshake."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-4.4">RFC7925 § Section4.4 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Required when using Certificate for DTLS/TLS Profiles for the IoT</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Disable Renegociation	</td>
 <td>
  <p style="font-style:italic">
"To prevent the renegotiation attack [RFC5746], this specification REQUIRES the TLS renegotiation feature to be disabled. Clients MUST respond to server-initiated renegotiation attempts with an alert message (no_renegotiation), and clients MUST NOT initiate them."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-17">RFC7925 § Section17 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>REQUIRED for DTLS/TLS Profiles for the IoT</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Disable Compression</td>
 <td>
  <p style="font-style:italic">
   "Section 3.3 of [RFC7525] recommends disabling TLS-/DTLS-level  compression due to attacks, such as CRIME [CRIME].  For IoT applications, compression at the TLS/DTLS layer is not needed since application-layer protocols are highly optimized, and the compression algorithms at the DTLS layer increases code size and complexity."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-8">RFC7925 § Section8 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Recommended for DTLS/TLS Profiles for the IoT</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Maximum Fragment Length Negotiation </td>
 <td>
  <p style="font-style:italic">
"This is a very useful extension that allows the client to indicate to the server how much maximum memory buffers it uses for incoming messages.  Ultimately, the main benefit of this extension is to allow client implementations to lower their RAM requirements since the client does not need to accept packets of large size (such as 16K packets as required by plain TLS/DTLS)."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-15">RFC7925 § Section15 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>:warning: It seems <strong>deprecated by </strong> <a href="https://www.rfc-editor.org/rfc/rfc8449">RFC8449 - Record Size Limit Extension for TLS</a></li>
  <li>Mandatory for DTLS/TLS Profiles for the IoT</li>
  </ul>
 </td>
</tr>
<tr>
 <td>Server Name Indication (SNI)	</td>
 <td>
  <p style="font-style:italic">
"The SNI extension [RFC6066] defines a mechanism for a client to tell a TLS/DTLS server the name of the server it wants to contact. This is a useful extension for many hosting environments where multiple virtual servers are run on a single IP address."  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-14">RFC7925 § Section14 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li>Mandatory by LwM2M v1.1.x to v1.2.x</li>
  <li>Required in hosting environment for DTLS/TLS Profiles for the IoT</li>
  <li>Recommended for CoAP</li>
  <li>Used by LwM2M v1.0.x</li>
  </ul>
 </td>

</tr>
<tr>
 <td>Keep-Alive	</td>
 <td>
  <p style="font-style:italic">
"Since messages to the client may get blocked by middleboxes, the initial connection setup is triggered by the client and then kept alive by the server."
  </p>
  <p>
(Source : <a href="https://www.rfc-editor.org/rfc/rfc7925.html#section-10">RFC7925 § Section10 - TLS / DTLS -Profiles for the Internet of Things</a>)
  </p>
 </td>
 <td></td>
 <td>
  <ul>
  <li> For server-initiated messages, the heartbeat extension is
   RECOMMENDED by DTLS/TLS Profiles for the IoT</li>
  </ul>
 </td>
</tr>
<tr>
 <td>Cluster Friendly</td>
 <td>
  <p>
A lot of Java application for IoT are servers deployed in a cluster. For now DTLS implementations are not really cluster friendly. Maybe Connection ID could help a little but a way to create at least a shared Session Store OR better a shared Connection Store (<a href="https://github.com/eclipse-californium/californium/issues/2118">not sure it is technically doable</a>) could help a lot. 
  </p>
 </td>
 <td></td>
 <td>
 </td>
</tr>
<table>



## (D)TLS 1.3

TO BE DONE or maybe should be merge in same table ☝ with 2 columns

The main new references is [draft-ietf-uta-tls13-iot-profile-09](https://www.ietf.org/archive/id/draft-ietf-uta-tls13-iot-profile-09.html) : TLS/DTLS 1.3 Profiles for the Internet of Things.


## Community Most Needed Feature

The idea is to collect Java IoT community needs we start by a most needed feature by project list. (From most needed to least needed) Maybe we can find a better way to collect and present data ?

|                                            | Leshan |
|--------------------------------------------|--------|
| Pre-Shared Key (PSK) authentication        | ➕➕➕    |
| Raw Public Key (RPK) authentication        | ➕➕     |
| Certificate-based (X509) authentication    | ➕➕➕    |
| Connection ID                              | ➕➕     |
| AES_128_CCM_8 Cipher                       | ➕➕     |
| Session Resumption                         | ➕➕     |
| "cached_info" extension - RFC7924          | ❔      |
| Disable Renegotiation (or not implemented) | ➕      |
| Disable Compression (or not implemented)   | ➕      |
| Maximum Fragment Length Negotiation        | ❔      |
| Server Name Indication (SNI)               | ➕      |
| Keep-Alive                                 | ➖      |
| Cluster Friendly                           | ➕➕     |
