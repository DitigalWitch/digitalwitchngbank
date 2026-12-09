# DW-NEG-03: unregistered signing key

Commit Trust v0.2.0 negative test. Signed with a disposable Ed25519 key that is not registered on any GitHub account
(SHA256:FKxfUH0H4gPGxumxtxdlFiS6W4wGga/7PsMai0GRW4I). Committer: contact@posture.technology.
Expected: signature.verified fails with UNKNOWN_SIGNING_KEY. Do not merge.
