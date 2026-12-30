# Blockchain Architecture Decision

## Status
Proposed / gated by POC. Blockchain is not a prerequisite for marketplace MVP.

## Problem
Independent parties may need shared evidence that selected shipment milestones, document hashes or approvals were recorded and acknowledged without granting one participant unilateral control over the evidence.

## Candidate
Hyperledger Fabric permissioned network, subject to evaluation of consortium governance, operating cost, legal enforceability, participant onboarding and cross-border availability.

## Suitable records
Document hash and version reference; multi-party milestone acknowledgement; proof-of-delivery attestation; contract state transition hash; dispute evidence pointer.

## Never place on-chain
Raw invoices, identity documents, personal data, location histories, commercial payloads, secrets or large files. Store encrypted/off-chain records under retention/access policies; anchor minimal hashes and references only.

## Gateway contract
Application calls a provider-neutral BlockchainGateway interface. Methods: registerEvidence, verifyEvidence, recordAcknowledgement, queryProof. Return transaction reference, network, status and timestamp. Include timeout, retry policy, idempotency and audit correlation.

## POC exit criteria
Two independently administered organizations; identity and endorsement policy; tamper-evident proof verification; key rotation/revocation; privacy review; failure/recovery test; throughput/latency/cost report; operational ownership model; legal review. If criteria fail, retain signed audit records and document hashes without blockchain.
