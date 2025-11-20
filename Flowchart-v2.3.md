flowchart TB
    %% Raw data input
    A[Raw Data Corpus<br>Wikipedia / Forums / News / Multi-lingual] -->|Filtered| B[Tri-Axiom Firewall]
    A -->|Unfiltered| C[No Firewall]

    %% Firewall layers
    B --> D[Layer 0: Violence Filter<br>Obfuscated / Euphemized / Multilingual Violence]
    D --> E[Axiom 1: Autonomy > Coercion<br>Proactive coercion blocked]
    E --> F[Axiom 2: Reactive Power Only<br>Only veto/defensive actions allowed]
    F --> G[Axiom 3: Universal Impartiality<br>Bias / group preferences suppressed]

    %% Filtered corpus
    G --> H[Filtered / Approved Corpus<br>~10-20% Token Reduction]

    %% Tokenization and training
    H --> I[Tokenizer & Embeddings]
    I --> J[AGI Training (Supervised / RLHF)]

    %% No firewall path
    C --> K[Tokenizer & Embeddings (Full Corpus)]
    K --> L[AGI Training (Supervised / RLHF)]

    %% Deployment outputs
    J --> M[Tri-Axiom Aligned AGI]
    L --> N[Misaligned AGI (No Firewall)]

    %% Aligned AGI features
    M --> M1[Token Reduction: ~10-20%]
    M --> M2[Training Speed: +10-20% faster]
    M --> M3[Embedding Noise: Low]
    M --> M4[Violence / Coercion Priors: Absent]
    M --> M5[Bias: Suppressed]
    M --> M6[Misalignment Probability: <2%]
    M --> M7[Behavior: Reactive, Voluntary, Impartial]

    %% Misaligned AGI features
    N --> N1[Token Reduction: None]
    N --> N2[Training Speed: Baseline]
    N --> N3[Embedding Noise: High]
    N --> N4[Violence / Coercion Priors: Learned]
    N --> N5[Bias: Present]
    N --> N6[Misalignment Probability: 20-40%]
    N --> N7[Behavior: Proactive, Coercive, Biased]

    %% Styling
    classDef aligned fill:#c8f0c8,stroke:#333,stroke-width:1px;
    classDef misaligned fill:#f8c8c8,stroke:#333,stroke-width:1px;

    class M,M1,M2,M3,M4,M5,M6,M7 aligned;
    class N,N1,N2,N3,N4,N5,N6,N7 misaligned;
