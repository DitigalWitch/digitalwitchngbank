# DW-NEG-02: unapproved email domain

Commit Trust v0.2.0 negative test. Author and committer are the emanet1 GitHub noreply address (domain users.noreply.github.com, not in allowed_domains).
Signed with a disposable Ed25519 key temporarily registered on emanet1 (SHA256:mwCI6G+GaH1jhmip55wFENPh+6ADAzq4yUPS173TloA). B-01 is not used.
Expected: SIGNATURE_VERIFIED, IDENTITY_NOT_APPROVED for author/committer/signer, membership passes. Do not merge.
