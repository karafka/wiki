!!! tip "Recommendation: Related Regulatory Documentation"

    If you are working in healthcare or handling sensitive personal information, we recommend also reviewing our [HIPAA, PHI, PII Support](Pro-HIPAA-PHI-PII-Support) documentation. Many organizations need to comply with both FIPS and HIPAA requirements, and the referenced document provides complementary guidance on securing protected health information and personally identifiable information within Karafka deployments.

    For information about compliance certifications (SOC 2, ISO 27001) and why they do not apply to self-hosted software like Karafka, see our [Compliance Certifications documentation](Pro-Compliance-Certifications).

Karafka aligns with FIPS 140-2 cryptographic module expectations to ensure secure operations in environments that require adherence to Federal Information Processing Standards. This documentation outlines how Karafka supports FIPS requirements.

!!! info "No Warranty"

    While Karafka strives to maintain compatibility with FIPS 140-2 requirements, this compatibility is not warranted or guaranteed. We do our best to ensure compliance with FIPS regulations but recommend thorough testing in your specific environment. If you encounter any issues or find areas where FIPS support could be improved, contact us so we can enhance the codebase accordingly.

!!! warning "OSS Version Limitations"

    The open-source (OSS) version of Karafka lacks several advanced security features. It is **not** recommended for environments requiring FIPS compatibility. Karafka Pro or Enterprise editions should be used for regulatory needs.

## What is FIPS 140-2?

Federal Information Processing Standard Publication 140-2 (FIPS 140-2) is a U.S. government standard that defines security requirements for cryptographic modules. Developed by the National Institute of Standards and Technology (NIST), it is mandatory for federal agencies and contractors working with sensitive but unclassified (SBU) information.

FIPS 140-2 specifies four security levels:

- **Level 1**: Basic security requirements for a cryptographic module
- **Level 2**: Adds requirements for physical tamper-evidence and role-based authentication
- **Level 3**: Adds requirements for physical tamper-resistance and identity-based authentication
- **Level 4**: Adds stringent physical security and environmental protection

Karafka's cryptographic operations and identity-based authentication (through certificates via librdkafka, and through Karafka Web UI's customizable authentication) can support Level 1 and Level 2 requirements. Level 3's physical tamper-resistance requirement is outside Karafka's scope: it applies to the cryptographic module's hardware, not to application-level message integrity checks such as Karafka's fingerprinting, and is instead the responsibility of your Kafka infrastructure and its host environment.

## Karafka's FIPS Implementation

Karafka achieves FIPS compatibility through:

- Use of FIPS-validated cryptographic modules: Karafka uses librdkafka, which can be configured to use OpenSSL in FIPS mode for all - cryptographic operations
- Secure communications: All network traffic can be encrypted using TLS/SSL with FIPS-approved algorithms
- In-flight encryption: Data transmitted between Karafka clients and Kafka brokers uses FIPS-compatible encryption algorithms
- At-rest encryption: Data stored by Karafka can be encrypted using FIPS-approved algorithms (SHA-256 for hashing; RSA by default, or AES-256-GCM via the opt-in envelope mode)
- Identity-based authentication: Through certificate-based authentication and Karafka Web UI's customizable authentication systems
- Integrity verification: Provides tamper resistance by validating message integrity through fingerprinting

## Cryptographic Standards Used

Karafka exclusively employs FIPS-approved cryptographic algorithms:

- Hash Functions: SHA-256 is the FIPS-approved choice for fingerprinting. Karafka's own code does not use MD5 anywhere, so disabling MD5 at the OpenSSL/FIPS level does not affect Karafka's functionality; MD5 is simply not FIPS-approved, so use SHA-256 in FIPS-compliant deployments.
- Symmetric Encryption: AES-256-GCM, available through the opt-in envelope encryption mode (`config.encryption.mode = :envelope`, requires the openssl gem `>= 3.0`). The default `:direct` mode does not use symmetric encryption at all; it RSA-encrypts the payload directly. The OpenSSL library of JRuby does not provide `OpenSSL::PKey::RSA#encrypt` and `#decrypt`, so envelope mode works only on MRI, for both producing and consuming. The `:direct` mode works on JRuby (see [Messages At Rest Encryption](Pro-Messages-At-Rest-Encryption#envelope-encryption-mode)).
- Asymmetric Encryption: RSA (the default `:direct` mode, and used to wrap the one-time AES key in `:envelope` mode). Karafka does not enforce a minimum RSA key size - it is your responsibility to generate and configure a key that meets your FIPS compliance requirements (typically ≥ 2048 bits).
- Random Number Generation: Uses Ruby's OpenSSL FIPS-compatible random number generators when Ruby is running in FIPS mode

These algorithms are implemented through FIPS-validated cryptographic modules, ensuring all cryptographic operations meet federal standards.

## Messages At Rest Encryption

Karafka Pro provides transparent encryption of message payloads, ensuring sensitive data at rest in Kafka cannot be accessed by unauthorized parties. This is crucial for meeting FIPS requirements. You can read more about the at-rest encryption [here](Pro-Messages-At-Rest-Encryption).

### Custom Headers Deserializer and Encryption

When using Karafka's encryption features, be aware that encryption may not work as expected if you use a custom headers deserializer. Custom deserialization of headers can alter how encryption headers are processed, potentially leading to issues in correctly encrypting or decrypting messages. In cases where custom headers deserialization is necessary, it is recommended to consult with Karafka Pro support for guidance.

## Message Fingerprinting for Integrity

Karafka includes a fingerprinting feature that provides tamper resistance for messages to prevent the processing of incorrectly decrypted messages.

!!! tip "Use SHA-256 for Fingerprinting"
    For FIPS compatibility, use SHA-256 as your fingerprinter algorithm instead of MD5, which is not FIPS-approved.

## Supply Chain Security

All dependencies have been reviewed for FIPS compatibility regarding cryptographic hashing algorithms to ensure they do not use non-approved methods like MD5. For a complete listing of all dependencies and their security status, refer to our [Software Bill of Materials (SBOM) document](Development-SBOM).

For more information about Karafka's security posture, including our approach to dependency management, vulnerability handling, and secure coding practices, consult our [Security Guidelines documentation](Pro-Security).

## librdkafka FIPS Support

Karafka relies on librdkafka for Kafka communication. For FIPS compatibility, librdkafka must be compiled with the following considerations:

- Uses OpenSSL with FIPS mode enabled
- No MD5 hash functions in the build process
- Proper verification of FIPS-compatible algorithms during runtime

## Limitations and Unsupported Features

These limitations come from the underlying OpenSSL FIPS module that librdkafka links against, not from restrictions in Karafka's own code:

- Legacy Authentication Methods: When linked against a FIPS-mode OpenSSL build, only SASL mechanisms backed by FIPS-approved cryptography are available. Karafka itself does not restrict which SASL mechanism you configure.
- Custom Compression Codecs: Some compression algorithms may not be validated for FIPS-mode deployments, depending on your OpenSSL build.
- Third-party Extensions: Plugins not specifically designed for FIPS environments may not function correctly.
- Custom Headers Deserializer: When using encryption features, custom headers deserializers may interfere with proper encryption/decryption (see [Custom Headers Deserializer and Encryption](#custom-headers-deserializer-and-encryption) above).

## Example Use Cases

- **Government Agencies**: Agencies handling sensitive but unclassified information need to ensure all data processing systems meet FIPS requirements.
- **Healthcare Systems**: Medical institutions processing patient data that must adhere to both HIPAA and FIPS (for government contracts) can use Karafka to ensure data security.
- **Financial Services**: Banks and financial institutions working with government entities need FIPS-compatible processing for financial transactions.
- **Defense Contractors**: Companies working with the Department of Defense can use Karafka's FIPS capabilities to process sensitive information securely.
- **Critical Infrastructure**: Systems supporting utilities and critical infrastructure that need to meet federal security standards.

## Summary

Karafka Pro and Enterprise editions provide comprehensive support for FIPS 140-2 requirements through their implementation of validated cryptographic modules, secure communication channels, and at-rest encryption.

While we strive to maintain FIPS compatibility, we encourage users to contact us with any issues or suggestions for improvement to help us continue enhancing Karafka's security features.

## See Also

- [Security](Pro-Security) - For comprehensive security guidelines and best practices
- [Compliance Certifications](Pro-Compliance-Certifications) - For understanding compliance in self-hosted software
- [Messages At-Rest Encryption](Pro-Messages-At-Rest-Encryption) - For encryption implementation details
