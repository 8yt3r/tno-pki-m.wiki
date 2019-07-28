A breakdown of the components and steps to create and maintain a PGP key-set from a TNO perspective:
1. Create a system for the creation and maintenance of the PGP master-key and sub-keys which makes it most unlikey that key-material of the masterkey can leak.
2. Create a sign-only PGP master-key.
3. Create a revocation key for the PGP master-key.
4. Backup the PGP masterkey.
5. Backup the revocation key of the PGP master-key.
6. Create a PGP sub-key for signing.
7. Create a PGP sub-key for auhtentication.
8. Create a PGP sub-key for encryption.
9. Store the sub-keys on an protected medium for day to day use (smartcard).
10. Publish the public key(s) on internet.
11. Set a calendar item for renewal of the master-key and sub-keys.
...
