```mermaid
flowchart TD
    A[Start] --> B[keygen.py]
    B --> C[Generate RSA 2048-bit Keys]
    C --> D[private.pem]
    C --> E[public.pem]

    D --> F[signer.py]
    F --> G[Read private.pem]
    G --> H[Message]
    H --> I[Create Signature<br/>RSA-PSS + SHA256]
    I --> J[Signature Base64]

    J --> K[verifier.py]
    E --> K
    K --> L[Read public.pem]
    L --> M[Verify Signature]
    M -->|Valid| N[✔️ Signature Correct]
    M -->|Invalid| O[❌ Signature Incorrect]
```
