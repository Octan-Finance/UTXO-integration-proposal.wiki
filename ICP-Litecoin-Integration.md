Welcome to the UTXO-integration-proposal wiki!  
**We will start the integration with Litecoin first as it's the most similar Blockchain as Bitcoin.**  
We have a brief review as followed.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9167f866-7fff-5421-d134-25fe87764d79"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Blockchain systems and digital signature algorithms&nbsp;</span></h1><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ECDSA, short for elliptic curve digital signature algorithm, is a form of </span><a href="https://www.zotero.org/google-docs/?2D5PhL" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[1]</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, which ultilizes elliptic curve cryptography. It has been adopted by many popular blockchain systems, which are Bitcoin, Ethereum, etc</span><a href="https://www.zotero.org/google-docs/?yauUZO" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[2]</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. Depends on the original design the parameter for the elliptic curve will change, to be suitable for each system.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Cryptography used by the popular blockchains:</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Symbol | Building blocks | Signing Algorithm | Curve Parameter
-- | -- | -- | -- | --
Bitcoin | BTC | Elliptic curve | ECDSA | secp256k1
Ethereum | ETH | Elliptic curve | ECDSA | secp256k1
Tether | USDT |   | Ethereum ERC20 token
Polkadot | DOT | Elliptic curveSchnorr GroupEdwards curve | ECDSA, Schnorr, EdDSA | curve25519, ristretto25519, secp256k1
XRP | XRP | Elliptic curveSchnorr GroupEdwards curve | ECDSA, EdDSA | curve25519, secp256k1*
Cardano | ADA | Edwards curve | EdDSA | curve25519
Litecoin | LTC | Elliptic curve | ECDSA | secp256k1
Bitcoin Cash | BCH | Elliptic curve | ECDSA | secp256k1
Chainlink | LINK |   | Ethereum ERC20 token
Stellar | XLM | Edwards curve | EdDSA | curve25519
Binance Coin | BNB | Elliptic curve | ECDSA | secp256k1





Threshold ED25519 feature
Simple explain + demo: https://asecuritysite.com/signatures/ted25519
Library:
https://gitlab.com/unit410/threshold-ed25519
https://gitlab.com/unit410/tendermint-validator
https://github.com/taurusgroup/frost-ed25519
