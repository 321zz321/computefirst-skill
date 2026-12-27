# Test vectors: Avro schema fingerprints, HMAC, CRC

Plain JSON files to test your own implementation. They need nothing from ComputeFirst: no account, no call, no library.

| File | What is in it | Where the values come from |
| --- | --- | --- |
| [avro-schema-fingerprint.json](avro-schema-fingerprint.json) | 34 Avro schemas with their parsing canonical form, CRC-64-AVRO fingerprint (hex and signed decimal), single-object header, MD5 and SHA-256 | Schemas, canonical forms and 26 of the fingerprints: [Apache Avro's test file](https://github.com/apache/avro/blob/main/share/test/data/schema-tests.txt). The rest is computed by us from the canonical form |
| [hmac.json](hmac.json) | 58 HMAC results for MD5, SHA-1, SHA-2 and SHA-3 | [RFC 2202](https://www.rfc-editor.org/rfc/rfc2202), [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) and the [NIST HMAC-SHA3 examples](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines/example-values) |
| [crc.json](crc.json) | Names, parameters and check values of 70 CRCs (8, 16, 32 and 64 bit), and results for seven messages with 16 of them | Names, parameters and check values: [CRC RevEng catalogue](https://reveng.sourceforge.io/crc-catalogue/all.htm). The results for the seven messages are computed by us |

Keys, messages and results are bytes written as hex. `truncated_to_bytes` marks an HMAC that the source cuts short.

Every value was computed again with separate code and compared with the source.

## If your result is different

These pages list what common mistakes return, for example a line feed at the end of the message, the wrong start value or bytes in the opposite order:

- [Avro schema fingerprint](https://computefirst.net/check/avro-schema-fingerprint)
- [HMAC](https://computefirst.net/check/hmac)
- [CRC](https://computefirst.net/check/crc)

## Licence

The Avro schemas and canonical forms are Copyright The Apache Software Foundation, licensed under the [Apache License 2.0](LICENSE-APACHE-2.0.txt); we converted them from the Avro test file to JSON and added the other fields. Our own additions are under this repository's [MIT license](../LICENSE). ComputeFirst is not affiliated with Apache, the IETF, NIST or CRC RevEng.
