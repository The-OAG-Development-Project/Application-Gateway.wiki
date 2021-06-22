# Overview
To provide a new JWT signer, you will have to create the following components:
- A custom JwtSignerFactory
- A custom JwtSigner
If you want to profit from automatic key rotation and your signing key being published/avvailable in the JWKS endpoint you need also to implement:
- A custom JwkStore
- A custom KeyGenerator

Note: As of now OAG only supports one JWT signer for an asymmetric signature and one for a symmetric algorithm at the same time with automatic key rotation.

# JwtSignerFactory
When you want to use automatic key rotation, take a look at the RSAJwtSignerFactory. When using a keystore or another configuration option to pass in the key, you may want to look at the HmacJwtSignerFactory.
Your component needs to be named as follows: <uniqueName>-jwt-signer-factory
````java
@Component("signerAlgoName" + JWT_SIGNER_FACTORY_BEAN_POSTFIX)
public class MyJwtSignerFactory implements JwtSignerFactory {

    @Autowired
    CurrentSigningKeyHolder keyHolder;

    public JwtSigner create(String hostUri, Map<String, Object> settings) {

       ...

        return new MyJwtSigner(...);
    }
````
Note: In general, make sure you return a unique instance of MyJwtSigner, else key rotation may not work.
You can now configure the 'signerAlgoName' as `signatureImplementation` in section `userMapping`.

# JwtSigner
When you want to use asymmetric signatures, take a look at the RSAJwtSigner. When creating a symmetric signer, you may want to look at the HmacJwtSigner.
Your component needs to be named as follows: <uniqueName>-jwt-signer-factory
````java
public class MyJwtSigner extends JwtSigner {
 
    public RsaJwtSigner(PrivateKey signingKey, String kid, ....) {
       ...
    }

    @Override
    public boolean supportsJku() {
        return true; // only when using asymmetric
    }

    @Override
    public URI getJku() {
        return jku;
    }

    @Override
    protected String getKeyId() {
        return kid;
    }

    @Override
    protected JWSAlgorithm getSigningAlgorithm() {
        return signingAlgo;
    }

    @Override
    protected JWSSigner getJwtSigner() {
        return signer;
    }
}
```

