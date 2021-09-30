# Secure File Storage

### Using OpenSSL to encrypt a directory of files as a tarball

Assuming the directory of files to be secured is named `files-to-be-secured`, this one liner will create an AES 256 encrypted tarball that may be safely stored.

```bash
tar -czf - files-to-be-secured | openssl aes-256-cbc -out secure-files.tar.gz
```

### Using OpenSSL to decrypt an encrypted tarball

Assuming the AES 256 encrypted tarball is named `secure-files.tar.gz`, this one liner will decrypt and extract the files into the `extracted` directory.

```bash
mkdir -p extracted && openssl aes-256-cbc -d -in secure-files.tar.gz | tar xz -C extracted
```

