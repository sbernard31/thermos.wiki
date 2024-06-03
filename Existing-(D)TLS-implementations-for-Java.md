This page aims to list available solution for (D)TLS in Java and how much they match IoT use case.

You can discuss about this page using [this issue](https://github.com/sbernard31/thermos/issues/2).

## List of candidates : 

 - [JSSE and SunJSSE Provider](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html#GUID-F069F4ED-DF2C-4B3B-90FB-F89E700CF21A) from OpenJDK
 - [Bouncy Castle for Java](https://www.bouncycastle.org/download/bouncy-castle-java/)
 - [Scandium](https://github.com/eclipse-californium/californium/tree/main/scandium-core) from Eclipse [Californium]() project
 - [Concrypt](https://github.com/google/conscrypt)
 - [MbedTLS](https://www.trustedfirmware.org/projects/mbed-tls/) with a [non official java binding](https://github.com/open-coap/kotlin-mbedtls)


## Does it supports Critical Iot Features.

List of features came from this [wiki page](https://github.com/sbernard31/thermos/wiki/Critical-(D)TLS-features-for-IoT).

| Features for DTLS 1.2                      | SunJSSE Provider            | Bouncy Castle                                     | Scandium                                  | Concrypt        | MbedTLS (binding) |
|--------------------------------------------|-----------------------------|---------------------------------------------------|-------------------------------------------|-----------------|-------------------|
| Pre-Shared Key (PSK) authentication        | :x:                         | :heavy_check_mark: (but not through JSSEProvider) | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| Raw Public Key (RPK) authentication        | :x:                         | :heavy_check_mark: (not sure)                     | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| Certificate-based (X509) authentication    | :heavy_check_mark:          | :heavy_check_mark:                                | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| Connection ID                              | :x:                         | :x:                                               | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| AES_128_CCM_8 Cipher                       | :x:                         | :heavy_check_mark: (not sure)                     | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| Session Resumption                         | :grey_question:             | :grey_question:                                   | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| "cached_info" extension - RFC7924          | :question:                  | :grey_question:                                   | :grey_question:                           | :grey_question: | :grey_question:   |
| Disable Renegotiation (or not implemented) | :warning: only at JVM level | :grey_question:                                   | :heavy_check_mark: (not implemented)      | :grey_question: | :grey_question:   |
| Disable Compression (or not implemented)   | :grey_question:             | :grey_question:                                   | :heavy_check_mark: (not implemented)      | :grey_question: | :grey_question:   |
| Maximum Fragment Length Negotiation        | :grey_question:             | :grey_question:                                   | :grey_question:                           | :grey_question: | :grey_question:   |
| Server Name Indication (SNI)               | :grey_question:             | :grey_question:                                   | :heavy_check_mark:                        | :grey_question: | :grey_question:   |
| Keep-Alive                                 | :grey_question:             | :grey_question:                                   | :grey_question:                           | :grey_question: | :grey_question:   |
| Cluster Friendly                           | :grey_question:             | :grey_question:                                   | :heavy_minus_sign: (shared session store) | :grey_question: | :grey_question:   |



| Features for TLS 1.2                       | SunJSSE Provider            | Bouncy Castle                                     | Scandium | Concrypt        | MbedTLS  (binding) |
|--------------------------------------------|-----------------------------|---------------------------------------------------|----------|-----------------|--------------------|
| Pre-Shared Key (PSK) authentication        | :x:                         | :heavy_check_mark: (but not through JSSEProvider) | :x:      | :grey_question: | :grey_question:    |
| Raw Public Key (RPK) authentication        | :x:                         | :heavy_check_mark: (not sure)                     | :x:      | :grey_question: | :grey_question:    |
| Certificate-based (X509) authentication    | :heavy_check_mark:          | :heavy_check_mark:                                | :x:      | :grey_question: | :grey_question:    |
| Connection ID                              | :x:                         | :x:                                               | :x:      | :grey_question: | :grey_question:    |
| AES_128_CCM_8 Cipher                       | :x:                         | :heavy_check_mark: (not sure)                     | :x:      | :grey_question: | :grey_question:    |
| Session Resumption                         | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| "cached_info" extension - RFC7924          | :question:                  | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Disable Renegotiation (or not implemented) | :warning: only at JVM level | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Disable Compression (or not implemented)   | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Maximum Fragment Length Negotiation        | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Server Name Indication (SNI)               | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Keep-Alive                                 | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |
| Cluster Friendly                           | :grey_question:             | :grey_question:                                   | :x:      | :grey_question: | :grey_question:    |



## Pro/Con

<table>
    <tr>
        <th>Library</th>
        <th>Pro</th>
        <th>Con</th>
    </tr>
    <tr>
        <td>SunJSSE Provider</td>
        <td>
        <ul>
          <li> Supported by Oracle </li>
          <li> Well-maintained </li>
          <li> Future-proof </li>
          <li> Probably lot of libraries are based on JSSE API (e.g. netty) </li>
        </ul>
        </td>
        <td>
        <ul>
          <li> very few critical feature for Iot are supported </li>
          <li> very difficult to push new feature (which is normal for a project like this) </li>
        </ul>
        </td>
    </tr>
    <tr>
        <td>Bouncy Castle</td>
        <td>
        <ul>
          <li> Well-maintained by security for long time with decades of provenance and a solid history of managing CVEs</li>
          <li> Future-proof </li>
          <li> Pure Java </li>
          <li> a subset is FIPS-certified  </li>
          <li> Provide a JSSE provider (but not for all features)  </li>
        </ul>
        </td>
        <td>
        <ul>
          <li> Difficult to get answer from github repository </li>
          <li> Missing critical feature for IoT
        </ul>
        </td>
    </tr>
    <tr>
        <td>Scandium</td>
        <td>
        <ul>
          <li> IoT Oriented with lot of critical feature for IoT available </li>
          <li> Pure Java </li>
          <li> Hosted by Eclipse foundation </li>
        </ul>
        </td>
        <td>
        <ul>
          <li> DTLS 1.2 only </li>
          <li> No plan for new big feature (e.g. support of TLS or  DTLS 1.3) </li>
          <li> Not so future proof (maintain by only 1 maintainer on its free time)</li>
          <li> No JSSE provider  </li>
        </ul>
        </td>
    </tr>
    <tr>
        <td>Concrypt</td>
        <td>
        <ul>
          <li> Supported by Google </li>
          <li> Based on JSSE API </li>
          <li> Provide a JSSE provider </li>
        </ul>
        </td>
        <td>
        <ul>
          <li> Native binding of borring SSL (not pure java) </li>
          <li> Not sure it support DTLS </li>
          <li> Hard to get answer to question on github repository </li>
          <li> Not sure it is really active </li>
        </ul>
        </td>
    </tr>
    <tr>
        <td>MbedTLS (Binding Java)</td>
        <td>
        <ul>
          <li> Hosted by Trusted Firmware project an open governance community project hosted by Linaro. (with Google and ARM as member) </li>
          <li> future-proof (for MbedTLS)</li>
          <li> IoT Oriented  (but maybe not for server ?) </li>
        </ul>
        </td>
        <td>
        <ul>
          <li> Native binding (not pure java) </li>
          <li> No official Java Binding (the current one is maintained by small team which maintains java-coap) </li>
          <li> All supported feature of MbedTls are not available in Java Binding </li>
          <li> Not really future-proof (for the java Binding) </li>
          <li> No JSSE provider </li>
        </ul>
        </td>
    </tr>
</table>