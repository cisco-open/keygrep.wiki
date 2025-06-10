## Use of ssh-keygen(1)
Keygrep performs several cryptographic operations, such as fingerprint calculation, derivation of public keys from private keys. These are handled via subprocess calls to ssh-keygen(1), which is typically present on the systems where Keygrep is run. However, in addition to performance issues, dependency on an unmanaged external tool is obviously not ideal. I've observed cases in which different versions (specifically a MacOS installation using LibreSSL) failed to detect a particular key.

### Existing libraries
I've investigated both [cryptography](https://pypi.org/project/cryptography/) and [paramiko](https://pypi.org/project/paramiko/) to perform Keygrep's cryptographic functions. Unfortunately, DSA key support [is slated for removal](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/serialization/#cryptography.hazmat.primitives.serialization.load_ssh_private_key) from future versions.

A second problem is that OpenSSH formatted keys may embed comment strings in private key blocks. An update is in progress that will preserve this contextual information in Keygrep's report, and it appears that neither paramiko nor cryptography currently have the ability to extract these comments.

### Next steps
Investigate [openssh-key-parser](https://pypi.org/project/openssh-key-parser/) as an alternative.