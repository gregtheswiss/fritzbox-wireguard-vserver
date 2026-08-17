# Repository layout

```text
.
├── README.md
├── .gitignore
└── examples
    ├── fritzbox.conf.example
    └── wg0.conf.example
```

## Before publishing

Search the repository for accidental secrets:

```bash
grep -RniE 'PrivateKey|PresharedKey|BEGIN OPENSSH PRIVATE KEY|BEGIN RSA PRIVATE KEY' .
```

Expected matches should only be placeholders in the example files and documentation.
