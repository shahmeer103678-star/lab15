# lab15
Lab 15 Viva: Certificate Ledger CLI with Optional Revocation Reason

Name: Shahmeer Sameer
Semester: 8th
Registration No: 132251130
Course: Introduction to Blockchain
Platform: Kali Linux (VMware)

Summary of the Practical
In this lab I created solution.py in ~/blockchain-labs/lab15 on Kali Linux. The demo command issued DEMO-001 (status ISSUED), revoked it (status REVOKED), then edited the first block and the audit reported (False, 'bad block at index 0'). I then used the command-line interface with class_ledger.json: init created the file, issue DEMO-101 recorded an ISSUE block, verify returned ISSUED, revoke DEMO-101 with --reason "Sample administrative correction" recorded a REVOKE block containing the reason, verify returned REVOKED, and audit reported 'all hashes and links match'. Finally python3 -m json.tool displayed the stored blocks including the reason.

Viva Questions and Answers

Q1. What does this mini-project combine?
Answer: It combines hashing (Lab 3), linked blocks (Lab 2), tamper detection and tests (Lab 8), and certificate issue and revocation (Lab 14) into one command-line ledger saved as a JSON file.

Q2. What commands does the CLI support?
Answer: demo, init, issue, revoke, verify and audit, each with an optional --file and --actor, and --reason for revoke.

Q3. What does each block contain?
Answer: height, previous_hash, event (action and certificate ID, plus reason for revokes) and hash, which is SHA-256 of the other fields in canonical JSON.

Q4. What was the required extension?
Answer: An optional --reason argument for revoke. When given, the reason is stored inside the event, so it is included in the block hash. The old CLI still works without it.

Q5. Why does init refuse an existing file?
Answer: To avoid accidentally overwriting an existing ledger and losing its history.

Q6. How does audit detect tampering?
Answer: For every block it checks that height equals position, previous_hash equals the previous block's hash, and the stored hash equals a fresh SHA-256 of the block body.

Q7. Why did the demo audit report 'bad block at index 0'?
Answer: The demo changed the ID in block 0 without recomputing its hash, so the recomputed hash no longer matched.

Q8. Why is the reason included in the hash?
Answer: So the reason cannot be changed later without breaking the block's hash and the audit.

Q9. Why can only ISSUED certificates be revoked?
Answer: Revoking something not issued, or already revoked, would make no sense and could confuse the history. The CLI rejects such requests.

Q10. Is the --actor label secure authentication?
Answer: No. It is only a string compared with the issuer name. Anyone can type it. Real systems need signatures or authenticated accounts.

Q11. How is this different from a normal database?
Answer: It is append-only and each record is linked by hashes, so edits are detectable. But a single file owner could still rewrite the whole history and recompute every hash, which a distributed blockchain with consensus prevents.

Q12. What is missing for production use?
Answer: Digital signatures, multiple independent nodes, consensus, backups, access control and privacy protection for personal data.

Conclusion
The practical built a working certificate ledger with issue, revoke, verify and audit commands. Hash-linked blocks made tampering detectable and the optional revocation reason was protected by the block hash. It also showed the limits of a single-file ledger compared with a real distributed blockchain.
