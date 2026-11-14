**SSL (Secure Sockets Layer) **
 is deprecated because it has security weaknesses and TLS is safer.
 
Main reasons — easy to remember
1. Weak encryption: Older SSL versions support outdated cryptographic algorithms.
2. Security vulnerabilities: SSL has known flaws that attackers can exploit.
3. Man-in-the-middle attacks: Attackers may exploit weaknesses to interfere with secure communication.

1. TCP Three-Way Handshake
- Client sends SYN.
- Server responds with SYN-ACK.
- Client sends ACK.
- TCP connection is established.
2. Client Hello
- Client sends supported TLS versions.
- Supported cipher suites.
- Random value and other extensions.
3. Server Hello
- Server selects the TLS version and cipher suite.
- Sends its random value and other parameters.
4. SSL/TLS Certificate
- Server sends its digital certificate.
- Certificate contains:
  - Subject (who it was issued to).
  - Issuer (Certificate Authority).
  - Validity period.
  - Public key.
  - Digital signature.
  - Domain information (SAN).
5. Certificate Verification
- Browser verifies the certificate.
- Checks whether it is trusted, valid, and matches the requested domain.
- Verifies the certificate's digital signature and certificate chain.
6. Session Key Establishment
- Client and server establish shared secret key material.
- Modern TLS commonly uses ephemeral Diffie-Hellman (ECDHE) to derive shared session keys.
- The same symmetric keys are used to encrypt and authenticate communication.
7. Secure Communication
- Both sides send Finished messages.
- Once the handshake succeeds, encrypted application data can be exchanged.

  
