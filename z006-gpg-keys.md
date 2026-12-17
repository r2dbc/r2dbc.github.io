---
layout: page
title: GPG Keys
permalink: /gpg-keys/
nav: false
---

**Before** a release, you need to publish Your Public GPG Keys in several place used by different tools for verifying release signatures.

All Your historical Public Keys should be available for verifying historical releases, so please **don't remove** any key used sometime.

All new RSA keys generated should be at least **4096** bits. Do not generate new DSA keys.

## R2DBC Project Keys

Public Keys used for signing R2DBC releases are available for users at:
[https://raw.githubusercontent.com/r2dbc/r2dbc.github.io/main/KEYS](https://raw.githubusercontent.com/r2dbc/r2dbc.github.io/main/KEYS)

As a future release manager, you need add your key: edit `KEYS` file and follow provided instructions in that file.

## Distributing Your Public Keys

Your Public Keys **MUST** be available at public key server, you can use one or even all of currently common used key server:

* [keys.openpgp.org](https://keys.openpgp.org/)
* [keyserver.ubuntu.com](https://keyserver.ubuntu.com/)
* [pgp.mit.edu](https://pgp.mit.edu/)

## Generate a new key

* [Generate a new key](https://infra.apache.org/openpgp.html#generate-a-new-key)
* [How to generate a strong key](https://infra.apache.org/openpgp.html#how-to-generate-a-strong-key)
