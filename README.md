# Residual Language receipt checkpoints

This repository is the public mirror of the published checkpoints of the Residual Language receipt tree.

Every time the Residual Language service at qotp.co answers a request, it can issue a signed receipt for that answer. The receipts form an append only tree. From time to time the service signs a checkpoint, which is a short note that states the size of the tree and the hash of its root at that moment. A checkpoint lets anyone check later that a receipt they hold really stands in the tree, and that the tree they are shown is the tree the checkpoint describes.

The checkpoints are mirrored here, in a public place the service operator does not quietly control, so the record cannot be quietly rewritten. If a checkpoint note on the live service ever differed from the copy held here, that difference would be visible to anyone who compared them.

## What stands here

* `keyset.json` holds the keyset document exactly as the attestation endpoint at `https://qotp-co.pages.dev/api/aci/attestation` serves it. It carries the public key that verifies receipt signatures and the public key that verifies checkpoint signatures. It carries public keys only. No private key stands here or anywhere public.
* `checkpoints/` holds one file per published checkpoint. Each file is named by the tree size the checkpoint states, and each file contains the checkpoint note text exactly as the service serves it at `https://qotp-co.pages.dev/api/aci/checkpoint`.

## How to verify

1. Take a receipt from the service, together with its inclusion proof and the checkpoint that covers it.
2. Take the keyset from this mirror or from the live attestation endpoint, and confirm both copies agree.
3. Run the standalone verifier that stands in the Residual Language backend, `tools/verify-receipt.mjs`, with the receipt, the keyset, and the checkpoint as its inputs. It recomputes the keyset digest, verifies the receipt signature under the published receipt key, verifies the checkpoint signature under the published checkpoint key, and verifies that the receipt leaf stands in the checkpoint tree. It prints one line per check and a final verdict.

The first checkpoint mirrored here states tree size 1. It was cut by the first production receipt, for the utterance "integrate x squared from 0 to 1", ticket `tkt_fc637e6a5d11d1280c2f6df53bde266f844393fb2d8f33b589b7407bf8a6b052`, after deployment `bd894e85-ef87-4ec7-bc4d-96fac32beb2c` on 2026-12-02.

## Note on the keyset document, 2026-12-02

The keyset document was stabilised on 2026-12-02. It is now built once, stored by the service, and served from that stored copy, so every reader receives the same document with the same digest. Before the stabilisation, each server process built its own copy with its own expiry time, so copies differed in expiry and digest while carrying the same public keys. The first receipt mirrored here, ticket `tkt_fc637e6a5d11d1280c2f6df53bde266f844393fb2d8f33b589b7407bf8a6b052`, predates the stabilisation and names an earlier per process digest of the same keys. Its signatures and hashes still verify under the keys in this keyset. The copy of `keyset.json` that stood here before this note was one of those per process copies, and it has been replaced with the stabilised document.
