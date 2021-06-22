# Key mmanagement configuration
This is a top level configuration element.

```yaml
keyManagementProfile:
  keyRotationProfile:
    type: defaultKeyRotation
    useSigningKeyRotation: true
    signingKeyRotationSeconds: 28800
    cleanupFrequencySeconds: 10000
  jwkStoreProfile:
    type: localRsaJwkStore
    implSpecificSettings:
      exampleParameter: "not used"
  keyGeneratorProfile:
    type: rsaKeyGenerator
    keySize: 4096
    implSpecificSettings:
      exampleParameter: "not used"
```

### keyRotationProfile part

- `type`: Defines the key rotation strategy. Currently supported: 'defaultKeyRotation'.
- `useSigningKeyRotation`: Set to true to automatically generate a new key from time to time (recommended). Set to false to only generate a key at startup.
- `signingKeyRotationSeconds`: Rotate the signing key after that many seconds.
- `cleanupFrequencySeconds`: Run memory clean-up of expired signing keys after that many seconds. (Note that signing keys have a grace period during which they are still served when requested anyway built-in.)

### jwkStoreProfile part

- 'type': Defines what type of keys the signing key store can hold. Currently supported: 'localRsaJwkStore'.
- `implSpecificSettings`: Key/value pairs required by the store implementation selected above. 'localRsaJwkStore' needs none.

### keyGeneratorProfile part
- `type`: The key generator to use. Currently supported: 'rsaKeyGenerator'.
- `keySize`: The number of bits for generated keys.
- `implSpecificSettings`:  key generator impl specific settings. 'rsaKeyGenerator' requires no additional settings.


# Jwt signer
The key signer used for a JWT passed to downstream system is configured in the security profile assigned to a route and only available for 'jwt-mapping'.

'''yaml
userMapping:
      type: "jwt-mapping"
      settings:
        ...
        signatureImplementation: "rsa"
        signatureSettings:
'''

### relevant settings part
- `signatureImplementation`: The signature implementation to use. Currently supported: "rsa", "hmac" (not recommended).
- `signatureSettings`: signature implementation specific settings. 'rsa' requires none.

# Note on configuration
Beware that the jwkStore, the keyGenerator as well as the jwtSigner used depend on each other! So if you use an RSA based JWT signer, you also need an RSA based jwkStore and keyGenerator. The keyRotation implementation is independent and relies on jwkStore and keyGenerator only.

# jwt signers ('signatureImplementation')

