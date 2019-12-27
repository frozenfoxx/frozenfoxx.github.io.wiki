[OpenSSL](https://www.openssl.org/) is a very flexible tool that among other things can handle SSL certificates.

# Generate a key
```
mkdir ~/[domain].ssl/
cd ~/[domain].ssl/
openssl genrsa -out ~/[domain].ssl/[FQDN].key 4096
```

# Generate a Certificate Signing Request (CSR)
```
openssl req -new -sha256 -key ~/[domain].ssl/[FQDN].key -out ~/[domain].ssl/[FQDN].csr
```

# Verify your CSR
```
openssl req -noout -text -in ~/[domain].ssl/[FQDN].csr
```