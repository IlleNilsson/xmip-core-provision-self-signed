# xmip-core-provision-self-signed

A self-signed certificate for a lone offline node: no authority, no network,
the certificate its own anchor (ADR-0034, the offline row). A technology of
[xmip-core-provision](https://github.com/IlleNilsson/xmip-core-provision).

A peer trusts it by holding the certificate itself as an anchor, which suits
one node and the tools that know it. A cluster uses its own authority
(`internal-ca`), so a new node is trusted without every other being told.

`SelfSigned` is the `provision::Source`; `SETTINGS` its declaration: `names`
and `lifetime`, both required. It is made again at two thirds of its life.

## Verification

Tested: the declaration refuses a missing lifetime, and a node certificate
made here is presented and verified on mutual TLS with itself as the anchor.
The workflow is manual-only and calls the versioned shared workflow at
`IlleNilsson/.github@v1`.
