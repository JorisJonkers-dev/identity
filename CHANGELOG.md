# Changelog

## [0.4.4](https://github.com/JorisJonkers-dev/identity/compare/v0.4.3...v0.4.4) (2026-12-31)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#195](https://github.com/JorisJonkers-dev/identity/issues/195)) ([6056e1e](https://github.com/JorisJonkers-dev/identity/commit/6056e1ee815fb5d5b7773cb581682b386e9147e7))
* **deps:** update minor and patch dependencies ([#194](https://github.com/JorisJonkers-dev/identity/issues/194)) ([14b6e13](https://github.com/JorisJonkers-dev/identity/commit/14b6e13a5b1b682bfc70ced87d2d917dc17ca940))
* **deps:** update minor and patch dependencies ([#219](https://github.com/JorisJonkers-dev/identity/issues/219)) ([a5e1ea4](https://github.com/JorisJonkers-dev/identity/commit/a5e1ea4ed8f8f181ad683fb07d0a725ff6c41b87))
* **deps:** update minor and patch dependencies ([#221](https://github.com/JorisJonkers-dev/identity/issues/221)) ([d82b464](https://github.com/JorisJonkers-dev/identity/commit/d82b4641feca78453b8114a50585f021b7eedf9b))
* **deps:** update module golang.org/x/crypto to v0.59.0 [security] ([#214](https://github.com/JorisJonkers-dev/identity/issues/214)) ([9c6d6ae](https://github.com/JorisJonkers-dev/identity/commit/9c6d6ae0d588c917527135de78ee6c812dbf68fa))

## [0.4.3](https://github.com/JorisJonkers-dev/identity/compare/v0.4.2...v0.4.3) (2026-11-12)


### Bug Fixes

* **ci:** cover the report job's install with the packages proxy ([#189](https://github.com/JorisJonkers-dev/identity/issues/189)) ([2786d0d](https://github.com/JorisJonkers-dev/identity/commit/2786d0d5853ec2d21b2a00fece5951c6dcb16e3b))
* **hygiene:** never cancel a run of the required hygiene checks ([#193](https://github.com/JorisJonkers-dev/identity/issues/193)) ([0043fe4](https://github.com/JorisJonkers-dev/identity/commit/0043fe485c60ba950cdb8ca23de7947ed5c2060d))

## [0.4.2](https://github.com/JorisJonkers-dev/identity/compare/v0.4.1...v0.4.2) (2026-11-11)


### Bug Fixes

* **deps:** update minor and patch dependencies ([#161](https://github.com/JorisJonkers-dev/identity/issues/161)) ([53dbb3c](https://github.com/JorisJonkers-dev/identity/commit/53dbb3c8a141ef01757d59357fe9704b1fb606cd))

## [0.4.1](https://github.com/JorisJonkers-dev/identity/compare/v0.4.0...v0.4.1) (2026-10-21)


### Bug Fixes

* **deps:** update minor and patch dependencies ([#136](https://github.com/JorisJonkers-dev/identity/issues/136)) ([52dec69](https://github.com/JorisJonkers-dev/identity/commit/52dec6998d01df05ac7fafd156437842e4add337))

## [0.4.0](https://github.com/JorisJonkers-dev/identity/compare/v0.3.1...v0.4.0) (2026-10-21)


### Features

* a native app asks for a fresh two-factor proof with acr_values=mfa and max_age ([#143](https://github.com/JorisJonkers-dev/identity/issues/143)) ([d89d2c5](https://github.com/JorisJonkers-dev/identity/commit/d89d2c5488206e411f371eb19e2e608073648fd9)), closes [#142](https://github.com/JorisJonkers-dev/identity/issues/142)
* a role taken away signs the User out of that Client by back-channel logout ([#141](https://github.com/JorisJonkers-dev/identity/issues/141)) ([ec19a6c](https://github.com/JorisJonkers-dev/identity/commit/ec19a6c882759e62064e2cc5a55675e17692f5b6)), closes [#138](https://github.com/JorisJonkers-dev/identity/issues/138)
* the flow-conformance suite native sign-in kits are held to ([#145](https://github.com/JorisJonkers-dev/identity/issues/145)) ([42668eb](https://github.com/JorisJonkers-dev/identity/commit/42668eb083dc5f1c560beae395742616a219d8ae))


### Bug Fixes

* identity's in-memory limiter forgets keys whose hits all expired, and holds at most 50 000 ([#137](https://github.com/JorisJonkers-dev/identity/issues/137)) ([201f839](https://github.com/JorisJonkers-dev/identity/commit/201f83968d945d8ffc406a306b0c930d74809ccb)), closes [#117](https://github.com/JorisJonkers-dev/identity/issues/117)

## [0.3.1](https://github.com/JorisJonkers-dev/identity/compare/v0.3.0...v0.3.1) (2026-10-21)


### Bug Fixes

* one release pull request per component, so each title carries its version ([#139](https://github.com/JorisJonkers-dev/identity/issues/139)) ([1e07833](https://github.com/JorisJonkers-dev/identity/commit/1e078330f40fa503e6ef16ecbcec947e661f2f02))

## [0.3.0](https://github.com/JorisJonkers-dev/identity/compare/v0.2.0...v0.3.0) (2026-10-20)


### Features

* access tokens and introspection carry the Principal claims ([#129](https://github.com/JorisJonkers-dev/identity/issues/129)) ([37506c6](https://github.com/JorisJonkers-dev/identity/commit/37506c6fa81bcb62a4c4a5035bc06bf1228caa9a))

## [0.2.0](https://github.com/JorisJonkers-dev/identity/compare/v0.1.0...v0.2.0) (2026-10-20)


### Features

* a gated app sends a person to step-up and gets them back with a fresh proof ([#126](https://github.com/JorisJonkers-dev/identity/issues/126)) ([425a4cc](https://github.com/JorisJonkers-dev/identity/commit/425a4ccb1e8215ef862be6189c798439d48ad950)), closes [#124](https://github.com/JorisJonkers-dev/identity/issues/124)
* identity publishes Principal contract v1, and the Gate sends it signed ([#123](https://github.com/JorisJonkers-dev/identity/issues/123)) ([f53d748](https://github.com/JorisJonkers-dev/identity/commit/f53d748b6fd09a171bac31248f2350faebd8249f)), closes [#107](https://github.com/JorisJonkers-dev/identity/issues/107)


### Bug Fixes

* CI installs vacuum as a release binary, not a build from source ([#128](https://github.com/JorisJonkers-dev/identity/issues/128)) ([22c08f6](https://github.com/JorisJonkers-dev/identity/commit/22c08f6f5612d1e965c10f297ea102a32dee77a4))
* **deps:** pin dependencies ([#71](https://github.com/JorisJonkers-dev/identity/issues/71)) ([d4bb3d4](https://github.com/JorisJonkers-dev/identity/commit/d4bb3d4ed1731444a6723bc294a5d7baf0f84a85))

## 0.1.0 (2026-10-20)


### Features

* a forgotten password is reset through a mailed link ([#95](https://github.com/JorisJonkers-dev/identity/issues/95)) ([7090346](https://github.com/JorisJonkers-dev/identity/commit/709034638a6778df0109a3f7062c954b1181ddb6))
* a Tokens page, as the design canvas drew it, with the Launcher's warning ([#64](https://github.com/JorisJonkers-dev/identity/issues/64)) ([3aa172f](https://github.com/JorisJonkers-dev/identity/commit/3aa172f326a928612dee00f69ef9b40923770376))
* a User changes their email through a link mailed to the new address ([#93](https://github.com/JorisJonkers-dev/identity/issues/93)) ([7323e75](https://github.com/JorisJonkers-dev/identity/commit/7323e75312950babe494a2d198a32db7b5a183ff))
* a User deletes their account ([#94](https://github.com/JorisJonkers-dev/identity/issues/94)) ([f5a693f](https://github.com/JorisJonkers-dev/identity/commit/f5a693f6856e35775a645da386429d5e179e4185))
* Admins assign Groups to App Roles, and tokens carry only that Client's roles ([#35](https://github.com/JorisJonkers-dev/identity/issues/35)) ([6fbe553](https://github.com/JorisJonkers-dev/identity/commit/6fbe5534d3d0b174941a8193539731272f5f0716))
* an admin dashboard and Audit page, as the design canvas drew them ([#61](https://github.com/JorisJonkers-dev/identity/issues/61)) ([bf7deae](https://github.com/JorisJonkers-dev/identity/commit/bf7deaece3d348b01ef56b09c699c633c49ae1d8))
* an Admin gives a person a role directly, on the person page ([#90](https://github.com/JorisJonkers-dev/identity/issues/90)) ([6c608fa](https://github.com/JorisJonkers-dev/identity/commit/6c608fa6681d1a22e5f63d0c8408610cafd82213))
* Devices, where a User is signed in, each signed out on its own ([#92](https://github.com/JorisJonkers-dev/identity/issues/92)) ([bb11762](https://github.com/JorisJonkers-dev/identity/commit/bb11762a463a36469b2fcd02e7f20a320609711c))
* import Legacy Auth's people once ([#99](https://github.com/JorisJonkers-dev/identity/issues/99)) ([9b07a6c](https://github.com/JorisJonkers-dev/identity/commit/9b07a6caff9d2c92c70fb6eae00a6f2935e516e4))
* Machine Identities sign in by token exchange or client credentials ([#100](https://github.com/JorisJonkers-dev/identity/issues/100)) ([adecad6](https://github.com/JorisJonkers-dev/identity/commit/adecad6e3ff7ef783275af397c69e0af44984128))
* make the first Admin, list who waits for a Group, and alert on them ([#40](https://github.com/JorisJonkers-dev/identity/issues/40)) ([43705f3](https://github.com/JorisJonkers-dev/identity/commit/43705f3e58c04446c0215266ec854c4ad42bd61e))
* MCP clients connect as Connected Apps, with consent, rotating tokens and the Gate ([#101](https://github.com/JorisJonkers-dev/identity/issues/101)) ([909bc6f](https://github.com/JorisJonkers-dev/identity/commit/909bc6fe832efa27ddacfea92bffd66186e34f13))
* Personal Tokens, minted per Client and checked by introspection ([#62](https://github.com/JorisJonkers-dev/identity/issues/62)) ([e8360f9](https://github.com/JorisJonkers-dev/identity/commit/e8360f98c2ad6d7d2953380b1144fb7814ba8008))
* read Clients from the cluster's Client objects ([#33](https://github.com/JorisJonkers-dev/identity/issues/33)) ([fd7ff62](https://github.com/JorisJonkers-dev/identity/commit/fd7ff622594af68c546206578d53e0cfcbf28628))
* record Audit Events for sign-ins and changes to Users, Groups and Assignments ([#60](https://github.com/JorisJonkers-dev/identity/issues/60)) ([8a3cac7](https://github.com/JorisJonkers-dev/identity/commit/8a3cac7c8b40b2df7b41d3b52e73d74b7e917dcc))
* Secret Clients get their secret from identity in Vault KV, and Admins rotate it ([#66](https://github.com/JorisJonkers-dev/identity/issues/66)) ([0c230a2](https://github.com/JorisJonkers-dev/identity/commit/0c230a2ce8f271ffb245820f31a9db6e7650feb3))
* sign a User in to a Client over OIDC ([#31](https://github.com/JorisJonkers-dev/identity/issues/31)) ([72deeb8](https://github.com/JorisJonkers-dev/identity/commit/72deeb873f04fb9dfb1e181558b6495f2a791dbe))
* sign in with a passkey as the Second Factor ([#42](https://github.com/JorisJonkers-dev/identity/issues/42)) ([dcec1a1](https://github.com/JorisJonkers-dev/identity/commit/dcec1a1a0728897849556489d4f678ef1f25c017)), closes [#16](https://github.com/JorisJonkers-dev/identity/issues/16)
* sign in with an authenticator app, which Admins must use ([#41](https://github.com/JorisJonkers-dev/identity/issues/41)) ([bb078ea](https://github.com/JorisJonkers-dev/identity/commit/bb078eaebee86c09c4748d8e1a308d85e260105a))
* sign out everywhere, with back-channel logout and an Admin's force sign-out ([#44](https://github.com/JorisJonkers-dev/identity/issues/44)) ([b79b83c](https://github.com/JorisJonkers-dev/identity/commit/b79b83c5cbaad302436b671dbdee0891ccdbdb2b))
* sign up, confirm by mail, sign in and edit the Profile ([#28](https://github.com/JorisJonkers-dev/identity/issues/28)) ([6488870](https://github.com/JorisJonkers-dev/identity/commit/64888709a3bbdbab5ec46e28ed50821103f0a9e0))
* sign Users in to gated apps through the Gate, one host at a time ([#43](https://github.com/JorisJonkers-dev/identity/issues/43)) ([b37ab8a](https://github.com/JorisJonkers-dev/identity/commit/b37ab8a6f8bb0c707756c9c3c6521ee5bca297da))
* signing keys survive restarts, sealed by Vault transit, and rotate every 90 days ([#65](https://github.com/JorisJonkers-dev/identity/issues/65)) ([1ab786c](https://github.com/JorisJonkers-dev/identity/commit/1ab786c2481469a6e0f949c65a2f977a3cce1089))
* step-up, an Admin's per-app window for a fresh two-factor proof ([#91](https://github.com/JorisJonkers-dev/identity/issues/91)) ([e77f82c](https://github.com/JorisJonkers-dev/identity/commit/e77f82cd694ecc35747634ee7097d7a12f005b2a))
* task dev runs a seeded identity, with a dev-only code 000000 ([#73](https://github.com/JorisJonkers-dev/identity/issues/73)) ([b5943fc](https://github.com/JorisJonkers-dev/identity/commit/b5943fc061d7a00b852b81fb0854fc6a7500b178))
* the Gate takes Personal Tokens on gated and token hosts ([#63](https://github.com/JorisJonkers-dev/identity/issues/63)) ([2088553](https://github.com/JorisJonkers-dev/identity/commit/2088553956aeaf0e6465c030eb7cec1b43d3f9d5))
* the Launcher shows a User's apps, with icons served from identity ([#46](https://github.com/JorisJonkers-dev/identity/issues/46)) ([4bb9bad](https://github.com/JorisJonkers-dev/identity/commit/4bb9bad3bb61cf06e3eca71dfb5d3b6f6554da8e))
* the redesigned UI, on the G2 design system ([#74](https://github.com/JorisJonkers-dev/identity/issues/74)) ([55cfc19](https://github.com/JorisJonkers-dev/identity/commit/55cfc19e53ec49c4b02e4382beec202d2083ef0d))
* tools revoke their own tokens, and Connected Apps settle the review's open items ([#103](https://github.com/JorisJonkers-dev/identity/issues/103)) ([0731be0](https://github.com/JorisJonkers-dev/identity/commit/0731be081ca4b3f17bdb8b2e14a2222c2ed546ea))
* Two-factor Groups, step-up without tokens or on the Gate, and Admin person edits ([#96](https://github.com/JorisJonkers-dev/identity/issues/96)) ([b4b2a0a](https://github.com/JorisJonkers-dev/identity/commit/b4b2a0ac32e6256dfd164821b0d7d5d8d2ae6916))


### Bug Fixes

* a tool revoking its token always revokes the token it sent ([#121](https://github.com/JorisJonkers-dev/identity/issues/121)) ([2126888](https://github.com/JorisJonkers-dev/identity/commit/2126888198985c5b139f71f9fef803c9e54d2fd2)), closes [#120](https://github.com/JorisJonkers-dev/identity/issues/120)
* import no role for a retired KNOWLEDGE_API grant ([#122](https://github.com/JorisJonkers-dev/identity/issues/122)) ([67af5e9](https://github.com/JorisJonkers-dev/identity/commit/67af5e9cd8a58ebcf5f830191ca1d76a2b17e3d9))
* publish the local stack's ports below the ephemeral range ([#47](https://github.com/JorisJonkers-dev/identity/issues/47)) ([4e909b8](https://github.com/JorisJonkers-dev/identity/commit/4e909b8e4a45ee0b160ead81fbe1f31f72c7cc11))
* review findings on Connected Apps, refresh tokens and imported passwords ([#102](https://github.com/JorisJonkers-dev/identity/issues/102)) ([8aadcca](https://github.com/JorisJonkers-dev/identity/commit/8aadcca6abe92cda50c3cc5d3e8dc3faedc969e5))
* say plainly what happened and what to do next ([#39](https://github.com/JorisJonkers-dev/identity/issues/39)) ([1ae4b24](https://github.com/JorisJonkers-dev/identity/commit/1ae4b245930911064a1c0226acdec0de081fd7e0))
