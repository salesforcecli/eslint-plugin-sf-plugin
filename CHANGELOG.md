## [3.0.10](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.9...3.0.10) (2026-12-21)


### Bug Fixes

* **deps:** bump flatted from 3.2.9 to 3.6.1 ([2995822](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/29958226303d2f30ccd0e921f6ad9bcb0585e1e0))



## [3.0.9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.8...3.0.9) (2026-12-21)


### Bug Fixes

* **deps:** bump brace-expansion from 1.1.11 to 1.1.22 ([45f2def](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/45f2def2d28ee4b34d9fe9edd52c504f3f5f09b4))



## [3.0.8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.7...3.0.8) (2026-12-21)


### Bug Fixes

* **deps:** bump semver from 6.3.1 to 6.3.2 ([344dd3e](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/344dd3e1476472af93a6c1561eb4825dfb8be2f6))



## [3.0.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.6...3.0.7) (2026-12-21)


### Bug Fixes

* **deps:** bump js-yaml from 3.14.1 to 3.15.3 ([41554a0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/41554a09375178f757955772816342c754a0d86d))



## [3.0.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.5...3.0.6) (2026-12-20)


### Bug Fixes

* **deps:** bump ajv from 6.12.6 to 6.15.0 ([5097080](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/50970802ba96f838852880b9b2092b28fb117dd7))



## [3.0.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.4...3.0.5) (2026-12-20)


### Bug Fixes

* **deps:** bump jws from 3.2.2 to 3.2.3 ([a527bec](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a527bec715b3ea271e20352dfbda763713e2756a))



## [3.0.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.3...3.0.4) (2026-10-23)


### Bug Fixes

* **deps:** bump fast-uri from 3.0.1 to 3.1.8 ([9ce442a](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/9ce442aa42cf856d576699af16ca72a28b4907b2))



## [3.0.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.2...3.0.3) (2026-10-23)


### Bug Fixes

* **deps:** bump fast-copy from 3.0.2 to 3.1.0 ([ffc719c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ffc719ccd4740389382399196fa6aeccc4aa81d2))



## [3.0.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.1...3.0.2) (2026-10-22)


### Bug Fixes

* **deps:** bump handlebars from 4.7.9 to 4.7.10 ([c6aac41](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c6aac41d49d3f86c86c5647d66240124f1ab4270))



## [3.0.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/3.0.0...3.0.1) (2026-09-30)


### Bug Fixes

* **deps:** bump @babel/core from 7.23.5 to 7.29.7 ([667b342](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/667b342c9bb272cf3f17df8618f74c1139f62a05))



# [3.0.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.33...3.0.0) (2026-08-19)


* feat!: ESLint 9 flat config compatibility ([3fcaab8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3fcaab8e356d3217c5f037e118d0da9cf243ae31))


### BREAKING CHANGES

* Requires ESLint >= 9 and @typescript-eslint/utils >= 8.

- Rewrite plugin exports to ESLint flat config format (plugin object with
  meta, rules, and configs as flat config arrays)
- Migrate all deprecated ESLint/typescript-eslint APIs:
  - context.getAncestors() -> context.sourceCode.getAncestors(node)
  - context.getPhysicalFilename() -> context.filename
  - TSTypeReference.typeParameters -> typeArguments
  - ClassDeclaration.superTypeParameters -> superTypeArguments
- Remove 'recommended' from rule meta.docs (removed in utils v8)
- Update @typescript-eslint/utils to ^8.33.1
- Add eslint >= 9 as peerDependency
- Bump version to 2.0.0

Usage with flat config:
  import sfPlugin from 'eslint-plugin-sf-plugin';
  export default [...sfPlugin.configs.recommended, ...otherConfigs];



## [1.20.33](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.32...1.20.33) (2025-10-04)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.23.0 to 8.23.1 ([19f8d26](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/19f8d26f8a1335d9354b9f496161cde62b02efec))



## [1.20.32](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.31...1.20.32) (2025-09-06)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.19.1 to 8.23.0 ([5b46904](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5b46904ef0bcfb551072efe6d4c8d5a201469553))



## [1.20.31](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.30...1.20.31) (2025-08-17)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.18.5 to 8.19.1 ([983f0a8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/983f0a8140dbdb9ab47be954baf88ad1d717a2f4))



## [1.20.30](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.29...1.20.30) (2025-07-26)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.18.1 to 8.18.5 ([a854936](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a85493675e87e225058f30c64b2998150e8e176a))



## [1.20.29](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.28...1.20.29) (2025-07-22)


### Bug Fixes

* **deps:** bump form-data from 4.0.0 to 4.0.4 ([31c0d24](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/31c0d244c5b98fea37eb87da66480e393ad67449))



## [1.20.28](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.27...1.20.28) (2025-07-19)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.17.0 to 8.18.1 ([589988b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/589988b7bb4e16cfb044542a4240606111d74c46))



## [1.20.27](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.26...1.20.27) (2025-07-05)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.14.0 to 8.17.0 ([4d67618](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4d67618ea3afdafebeeb8d8f18c41617e7d156f6))



## [1.20.26](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.25...1.20.26) (2025-06-21)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.12.0 to 8.14.0 ([4628d50](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4628d505b9d29aea8be66421af2edbb74837dc7b))



## [1.20.25](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.24...1.20.25) (2025-06-07)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.11.1 to 8.12.0 ([6039bea](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6039bea075af9902552d8a681b80b2f19333b2f8))



## [1.20.24](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.23...1.20.24) (2025-05-24)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.10.3 to 8.11.1 ([5fb419f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5fb419fc810b9eb648f68c7e20fb3522694b925e))



## [1.20.23](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.22...1.20.23) (2025-05-11)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.10.1 to 8.10.3 ([d32335d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d32335d41c256fba748b8568ebcd0cd2ca63cfe5))



## [1.20.22](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.21...1.20.22) (2025-05-03)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.10.0 to 8.10.1 ([7a08153](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/7a08153627ea7a460170fb79fc40e579de6551b2))



## [1.20.21](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.20...1.20.21) (2025-04-26)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.9.1 to 8.10.0 ([f0fc2b5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/f0fc2b53eeb21f846661d24ca6d6487fb19ca7d9))



## [1.20.20](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.19...1.20.20) (2025-04-19)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.9.0 to 8.9.1 ([5f53d9b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5f53d9bc04e63b03b7c35a39cf80b11d9326d1c0))



## [1.20.19](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.18...1.20.19) (2025-04-12)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.7 to 8.9.0 ([11af429](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/11af429ffcf1c3d1443d17dd3b7f38f41de4850b))



## [1.20.18](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.17...1.20.18) (2025-03-29)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.6 to 8.8.7 ([329aab4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/329aab4d89bb7e8673fca58ebd7a3d06fda600a8))



## [1.20.17](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.16...1.20.17) (2025-03-23)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.5 to 8.8.6 ([9aa3ad3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/9aa3ad3ec85467288b9a4a2c76cd9baaf858c6e4))



## [1.20.16](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.15...1.20.16) (2025-03-08)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.3 to 8.8.5 ([ea86f0c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ea86f0c7f0c2358826e7769bbfc67ccad098cde1))



## [1.20.15](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.14...1.20.15) (2025-02-22)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.2 to 8.8.3 ([0cbd391](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0cbd3914230c31927ba2bc2e6f65986c49c2d90d))



## [1.20.14](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.13...1.20.14) (2025-01-18)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.8.0 to 8.8.2 ([231fe1d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/231fe1da871cbeb6b207dd8e9180dcd8643e283e))



## [1.20.13](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.12...1.20.13) (2024-11-17)


### Bug Fixes

* **deps:** bump cross-spawn from 7.0.3 to 7.0.5 ([09a2820](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/09a28202b1302eab2beb7242b44fce8ab9183c45))



## [1.20.12](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.11...1.20.12) (2024-11-16)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.6.4 to 8.8.0 ([853298c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/853298c873f1a52b0147ae943c33a4392cda7567))



## [1.20.11](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.10...1.20.11) (2024-11-02)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.6.3 to 8.6.4 ([4f113eb](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4f113ebf9aece473cd0e0f1321e646d3dd8cfc49))



## [1.20.10](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.9...1.20.10) (2024-10-27)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.6.2 to 8.6.3 ([2371af4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2371af459934c07629d37fbdbab466bd344972e8))



## [1.20.9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.8...1.20.9) (2024-10-13)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.6.1 to 8.6.2 ([9662686](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/966268674e17b00330f34bd257b674d67f01d8f5))



## [1.20.8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.7...1.20.8) (2024-09-28)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.5.4 to 8.6.1 ([55cc4da](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/55cc4da347d79b71364b5687278dbab5112fe25e))



## [1.20.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.6...1.20.7) (2024-09-08)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.5.1 to 8.5.4 ([7cbcd3b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/7cbcd3b08fd2e7e3ea06f0c14b4bda53bf8cd4c1))



## [1.20.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.5...1.20.6) (2024-09-01)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.4.0 to 8.5.1 ([74c369f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/74c369fdd2b53c76929f951a52708813d4db704f))



## [1.20.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.4...1.20.5) (2024-08-17)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.3.0 to 8.4.0 ([4ef7881](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4ef78818c1459a797d951e68ebca1c8718ec6ee6))



## [1.20.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.3...1.20.4) (2024-08-10)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.2.8 to 8.3.0 ([2aef063](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2aef063f0865518c2b8153d448ee7ed2f6d530ce))



## [1.20.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.2...1.20.3) (2024-08-04)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 7.17.0 to 7.18.0 ([32329c1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/32329c114d8803ef43296709a7ae0d7953e3236b))



## [1.20.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.1...1.20.2) (2024-08-04)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.2.3 to 8.2.8 ([90ae59c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/90ae59ccb7e42f677145a8cb648137ece6d57097))



## [1.20.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.20.0...1.20.1) (2024-07-28)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.2.1 to 8.2.3 ([7c524c7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/7c524c789730693c94fe3fd0532f526de740695d))



# [1.20.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.19.1...1.20.0) (2024-07-26)


### Features

* `no-depends-on-boolean-flag` rule ([#447](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/447)) ([bb0f816](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/bb0f8162f105a38a1faf26b5f4da6fad5bd1bac5)), closes [#448](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/448)



## [1.19.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.19.0...1.19.1) (2024-07-23)


### Bug Fixes

* handle import aliases ([17e392b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/17e392bb15a3ef1d1b8695feec738f13a53e01a3))



# [1.19.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.12...1.19.0) (2024-07-22)


### Features

* add `spread-flags`/`only-extend-SfCommand`/`no-default-and-depends-on-flags` rules ([#440](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/440)) ([d4e7391](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d4e739131dfcef876068415629abd01157dc4202)), closes [#441](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/441)



## [1.18.12](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.11...1.18.12) (2024-07-20)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.1.1 to 8.2.1 ([cad6d9b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/cad6d9bc72637631fd9e8cf57f70cb58bee796b9))



## [1.18.11](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.10...1.18.11) (2024-07-06)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.1.0 to 8.1.1 ([37c218d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/37c218ddc99229f1f36fdf11b32be806fd220220))



## [1.18.10](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.9...1.18.10) (2024-06-30)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.0.3 to 8.1.0 ([2595a7b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2595a7b4594678273ea82e1bfbe6a1322bd2c885))



## [1.18.9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.8...1.18.9) (2024-06-22)


### Bug Fixes

* **deps:** bump @salesforce/core from 8.0.1 to 8.0.3 ([fb306c3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fb306c339b5944c1293f2c8d1047bc4c21b7d58b))



## [1.18.8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.7...1.18.8) (2024-06-19)


### Bug Fixes

* **deps:** core8 ([5a1bc59](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5a1bc5916c99eef5d027350277f795ef1de2de98))



## [1.18.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.6...1.18.7) (2024-06-15)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.3.9 to 7.4.1 ([a23d2ba](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a23d2babbc82a722b21903d17230524b2600a237))



## [1.18.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.5...1.18.6) (2024-06-13)


### Bug Fixes

* **deps:** bump braces from 3.0.2 to 3.0.3 ([e1ffaac](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e1ffaac30613608d77b57594f2d7628fc85e5d19))



## [1.18.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.4...1.18.5) (2024-05-26)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.3.8 to 7.3.9 ([263d383](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/263d3839ff0075dd1ffb38bee00df0a0b5d3d454))



## [1.18.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.3...1.18.4) (2024-05-18)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.3.1 to 7.3.8 ([aedb2dd](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/aedb2ddef7488f52a906b11b1b212c8f3e71720c))



## [1.18.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.2...1.18.3) (2024-04-28)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.3.0 to 7.3.1 ([34ecd3d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/34ecd3d7491cb2e0710190b8f80bdc42468bdade))



## [1.18.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.1...1.18.2) (2024-04-21)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.2.0 to 7.3.0 ([c61a24e](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c61a24ecbe837d7cf587a3e4d00a6400cce46739))



## [1.18.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.18.0...1.18.1) (2024-04-14)


### Bug Fixes

* **deps:** bump @salesforce/core from 7.0.0 to 7.2.0 ([6f299db](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6f299dbb57caa6c461bc0f26668a5393030d18d6))



# [1.18.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.5...1.18.0) (2024-04-10)


### Features

* sfdx-core 7 ([4dd5f65](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4dd5f65a5d59619a3d6d91530208598c657d5d69))



## [1.17.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.4...1.17.5) (2024-03-29)


### Bug Fixes

* **deps:** bump @salesforce/core from 6.7.0 to 6.7.3 ([d136933](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d1369330f9c5722926d02bf117fe20c0390a1898))



## [1.17.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.3...1.17.4) (2024-03-02)


### Bug Fixes

* **deps:** bump @salesforce/core from 6.5.1 to 6.7.0 ([e1a8b58](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e1a8b5808d0ea4739e31998bdb371d0bae2a5b72))



## [1.17.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.2...1.17.3) (2024-02-03)


### Bug Fixes

* **deps:** bump @salesforce/core from 6.4.7 to 6.5.1 ([3ec1636](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3ec163628ea58da6e3fb54d4305a84ba8df29801))



## [1.17.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.1...1.17.2) (2024-01-14)


### Bug Fixes

* **deps:** bump @salesforce/core from 6.4.4 to 6.4.7 ([64891b8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/64891b8eaff0ae436d9068c1e6fa50d0d7317091))



## [1.17.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.17.0...1.17.1) (2024-01-06)


### Bug Fixes

* **deps:** bump @salesforce/core from 6.4.0 to 6.4.4 ([95a711b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/95a711b3bcccc0c3c66bbbfdce338f08a961308a))



# [1.17.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.16-qa.0...1.17.0) (2023-12-14)



## [1.16.16-qa.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.15...1.16.16-qa.0) (2023-12-14)


### Features

* simplify ESM message imports ([e749190](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e749190cca7927dc8c2554b3b576dd86128ca665))



## [1.16.15](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.14...1.16.15) (2023-11-12)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.17 to 5.3.20 ([726c9d1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/726c9d1866c111176862ecd627518cddef295f4c))



## [1.16.14](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.13...1.16.14) (2023-11-05)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.14 to 5.3.17 ([c2e144d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c2e144df028e90248bd078788ce5ad2373e4ef2c))



## [1.16.13](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.12...1.16.13) (2023-10-29)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.10 to 5.3.14 ([d7564b6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d7564b6354f4bfcdaf6dc7cc709fe61ade6397f3))



## [1.16.12](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.11...1.16.12) (2023-10-22)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.9 to 5.3.10 ([c2eb63a](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c2eb63a44a7e64b510df22e8176a4130369ce3d9))



## [1.16.11](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.10...1.16.11) (2023-10-18)


### Bug Fixes

* **deps:** bump @babel/traverse from 7.18.2 to 7.23.2 ([3e8abe6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3e8abe604bbee7871818c78e92b551457f843c96))



## [1.16.10](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.9...1.16.10) (2023-10-15)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.5 to 5.3.9 ([bd437d3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/bd437d353e636022ab536448c9448fb7ce7d10b8))



## [1.16.9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.8...1.16.9) (2023-10-07)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.3.1 to 5.3.5 ([8ca05f0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/8ca05f08e95128d362e8cad0c85d737653a6a529))



## [1.16.8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.7...1.16.8) (2023-10-01)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.10 to 5.3.1 ([257724e](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/257724e24216ba707bee708cb5c55a140c9bf326))



## [1.16.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.6...1.16.7) (2023-09-24)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.9 to 5.2.10 ([c3191db](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c3191db5ab7aef5e9b7a1305ae732fc75c89bc0f))



## [1.16.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.5...1.16.6) (2023-09-23)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.7 to 5.2.9 ([711e300](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/711e300bf42a2765130064f38b3c2c6f276c6774))



## [1.16.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.4...1.16.5) (2023-09-09)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.5 to 5.2.7 ([fb99c01](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fb99c0184b28686294b07fd3f1a04b3dfaadf151))



## [1.16.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.3...1.16.4) (2023-09-03)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.1 to 5.2.5 ([6103e18](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6103e18e027053ba3d8b049929f1d63cd68a1075))



## [1.16.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.2...1.16.3) (2023-08-20)


### Bug Fixes

* **deps:** bump @salesforce/core from 5.2.0 to 5.2.1 ([04a3aba](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/04a3abaa3ef8096d13fd4f3e375b5f7f664dd4f3))



## [1.16.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.1...1.16.2) (2023-08-07)


### Bug Fixes

* **deps:** bump core for v5 ([279d342](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/279d3424a353fb980e9c140c5e76cda48ae5376b))



## [1.16.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.16.0...1.16.1) (2023-07-30)


### Bug Fixes

* **deps:** bump @salesforce/core from 4.3.7 to 4.3.11 ([1bf7d2f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/1bf7d2f84b3a78462c9f38ad5877d79c622b7429))



# [1.16.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.13...1.16.0) (2023-07-26)


### Bug Fixes

* handle flag that are 'literals' (surrounded by single quotes) instead of a basic identifier ([ab5689b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ab5689be2532ab9dd7699dad79528504246ec8c9))


### Features

* enforce message naming for flags ([8056be8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/8056be803f80907dfdc96c716b188834d5b33d9a))



## [1.15.13](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.12...1.15.13) (2023-07-12)


### Bug Fixes

* **deps:** bump semver from 6.3.0 to 6.3.1 ([6f6089f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6f6089f27f7f13b6b1ed90a3bdb8988861f0af7c))



## [1.15.12](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.11...1.15.12) (2023-07-09)


### Bug Fixes

* **deps:** bump @salesforce/core from 4.3.5 to 4.3.7 ([e7fa6aa](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e7fa6aafb3b800aadd05d84ea3981c9f9c1ea136))



## [1.15.11](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.10...1.15.11) (2023-07-09)


### Bug Fixes

* **deps:** bump tough-cookie from 4.1.2 to 4.1.3 ([a3dc424](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a3dc424819b732cf79f7b78a8fdc388f24e7e247))



## [1.15.10](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.9...1.15.10) (2023-07-02)


### Bug Fixes

* **deps:** bump @salesforce/core from 4.1.0 to 4.3.5 ([fee3882](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fee38829faf3e75db720d488bf0bf07cec6b1798))



## [1.15.9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.8...1.15.9) (2023-06-17)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.59.9 to 5.59.11 ([301f4bd](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/301f4bdb62f080508d1557cc02fee3ea1c5f9816))



## [1.15.8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.7...1.15.8) (2023-06-04)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.59.7 to 5.59.8 ([63442f2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/63442f26a71e0398b7257575aded3576345d2edb))



## [1.15.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.6...1.15.7) (2023-06-04)


### Bug Fixes

* **deps:** bump @salesforce/core from 4.0.1 to 4.1.0 ([6cbf394](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6cbf39429f090472a6267f7b26a9fea924996cdd))



## [1.15.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.5...1.15.6) (2023-05-31)


### Bug Fixes

* **deps:** core4, other deps ([91703df](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/91703df65ae01c791a5a1f3c9a2eeba2bea4a5a2))



## [1.15.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.4...1.15.5) (2023-05-28)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.36.1 to 3.36.2 ([75f4bb6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/75f4bb63edb57d3b0e2445e8a612a082641aeb1b))



## [1.15.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.3...1.15.4) (2023-05-28)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.59.6 to 5.59.7 ([eef599b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/eef599bd5fdcea9f95cb62880835863ad3edaab4))



## [1.15.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.2...1.15.3) (2023-05-14)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.36.0 to 3.36.1 ([52f5f2b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/52f5f2bd5058c089d4b16ed1c82e939828653bf2))



## [1.15.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.1...1.15.2) (2023-05-06)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.34.6 to 3.36.0 ([c84fdc4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c84fdc4e5eb56efd64688ad1471b2bdab8748c7e))



## [1.15.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.15.0...1.15.1) (2023-04-12)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.57.1 to 5.58.0 ([eabd452](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/eabd45251f453c6573d85823d198a8ca6a03f796))



# [1.15.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.14.1...1.15.0) (2023-04-12)


### Features

* add aliases to readonly props ([3fd5eaf](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3fd5eafaca8c70471faac8da35003fcf1c955b29))



## [1.14.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.14.0...1.14.1) (2023-04-12)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.33.6 to 3.34.6 ([cf91ef0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/cf91ef07e8922d0218613962b170094f93c252d6))



# [1.14.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.13.0...1.14.0) (2023-03-16)


### Features

* disable nut double-quote rule ([0dea4d3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0dea4d3a72416b5cee0ae1c4b011418d951c7a8f))



# [1.13.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.12.0...1.13.0) (2023-03-13)


### Bug Fixes

* only remove username properties after flags and imports are created ([d0f65db](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d0f65db0c8c436d0c72a0888f1efbf0ef6fd2dbc))
* recognize protected flag prop ([a8bf8ba](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a8bf8ba02b2b234e9c90bad9766b6ba63de16b03))


### Features

* convert protected props to public ([4c3ba46](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4c3ba46d7fae070f64f3e054c505e66e2cc48dc7))



# [1.12.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.11.1...1.12.0) (2023-03-13)


### Features

* autofix Messages.load ([#193](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/193)) ([633654c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/633654c803b0872f10f7415614ea651b65a1aa4e))



## [1.11.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.11.0...1.11.1) (2023-03-11)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.54.0 to 5.54.1 ([0729333](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0729333ed9e352bd31df6203488e4d4169811fa0))



# [1.11.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.10.0...1.11.0) (2023-03-09)


### Bug Fixes

* handle noSymbol scenario ([13cc585](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/13cc58575256e39e8276a883bcdf11db246ee96f))


### Features

* no classes in return type ([0227af2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0227af2e4fc050af84209b82f7b3f81dbf8f0729))



# [1.10.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.9.3...1.10.0) (2023-03-09)


### Features

* no-execCmd-double-quotes ([336c773](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/336c773322fe938e8decc1b931e1bffde0a47a6f))



## [1.9.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.9.2...1.9.3) (2023-03-05)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.33.4 to 3.33.6 ([16ad8f0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/16ad8f020ed84a265674a53960051a329ad1a971))



## [1.9.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.9.1...1.9.2) (2023-02-26)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.52.0 to 5.53.0 ([427dc76](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/427dc76e4b26adec16dd880be6ce794bc6be4889))



## [1.9.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.9.0...1.9.1) (2023-02-25)


### Bug Fixes

* **deps:** bump @salesforce/core from 3.33.1 to 3.33.4 ([15d0628](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/15d0628335e47947b863dc3b26a6e9dae515935e))



# [1.9.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.8.1...1.9.0) (2023-02-23)


### Features

* prevent hyphens in aliases ([b8d3fe4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/b8d3fe4f545c8f426b7b3e29d5f2d35067afdc9a))



## [1.8.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.8.0...1.8.1) (2023-02-05)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.49.0 to 5.50.0 ([dee5173](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/dee517345e4210333139baa9d400086f6c5336f6))



# [1.8.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.7.0...1.8.0) (2023-01-30)


### Bug Fixes

* hande potential undefined (abstract class stuff) ([94147bb](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/94147bb172ae0c6dcf797bf1f810bfa6567da1da))
* handle non-literal tokens ([0d3cdac](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0d3cdac32fb9c93e0896a21f76405ad147b05e24))
* make core a normal dep ([d075e95](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d075e95cc89eabda430663e8908c1c96d958cc28))
* underlying could be an abstract method ([0d136e1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0d136e11bae7d30e89d2349758a3a00165ab397c))


### Features

* check Messages ([e84b0ce](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e84b0cef894bc5eb1ae34d820fdc0e7d7730474c))
* docs for library config ([3e18912](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3e1891268cb3b94e90149dae907f349be01972f8))



# [1.7.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.6.3...1.7.0) (2023-01-23)


### Bug Fixes

* exclude things that don't extend sfCommand or use args ([5c42964](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5c42964af2e24cb9bb0ad01fd93eb2a3c5384946))


### Features

* strict-false checks, docs catchup ([3c56c59](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/3c56c593db2ba447a862e24c6d7dd4de7e9f07a4))



## [1.6.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.6.2...1.6.3) (2023-01-15)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.48.0 to 5.48.1 ([82f0f93](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/82f0f932351556c10f3d5c589a27b4c26444dad5))



## [1.6.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.6.1...1.6.2) (2023-01-12)


### Bug Fixes

* handle more potential nulls ([#138](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/138)) ([4a36418](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/4a36418a44666ebd2013f5088dcf7614410fce5b))



## [1.6.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.6.0...1.6.1) (2023-01-11)


### Bug Fixes

* make deprecateAliases a suggestion ([#137](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/137)) ([cfb49d4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/cfb49d412486374281f1177fb2c342e072047764))



# [1.6.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.5.3...1.6.0) (2023-01-11)


### Features

* remove unnecessary command aliases ([#135](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/135)) ([454ecf0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/454ecf0d3dc286a92b4ab9fcec657777d953c5ac))



## [1.5.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.5.2...1.5.3) (2023-01-10)


### Bug Fixes

* add rule for salesforceId len both ([61bdebf](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/61bdebf2cad8faa0fbbe5ac110f6b84966f2fffd))



## [1.5.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.5.1...1.5.2) (2023-01-08)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.47.1 to 5.48.0 ([d5526c4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d5526c4b2190b6f1c425cac124f9b286ff640a23))



## [1.5.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.5.0...1.5.1) (2023-01-04)


### Bug Fixes

* **deps:** bump json5 from 1.0.1 to 1.0.2 ([214a8fa](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/214a8fad8d2201e6fb9b0ec023b7835a61e77dc0))



# [1.5.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.4.0...1.5.0) (2023-01-03)


### Features

* no-split-examples ([#120](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/120)) ([a7ddff0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a7ddff0a12f58f714d931885b0aa84ac8b1398d0))



# [1.4.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.3.1...1.4.0) (2023-01-03)


### Features

* username property conversion and removal of unnecessary default props ([ceebd69](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ceebd69b62c8d5e09dd5dad78c579042567ce9c3))



## [1.3.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.3.0...1.3.1) (2022-12-26)


### Bug Fixes

* add filepath -> file conversion ([#117](https://github.com/salesforcecli/eslint-plugin-sf-plugin/issues/117)) ([0de381c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0de381cf12c1f090c80f940e1b2f9644be7e1dc7))



# [1.3.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.3...1.3.0) (2022-12-22)


### Bug Fixes

* suggestion not working as expected for adding private prop for org ([cf4beea](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/cf4beea44d80bbb1479467a81df1c22ad0d3de33))


### Features

* autofix this.flags inside run method ([94fab3b](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/94fab3b1e2e4d906556fc296faeb99219aa1db98))
* convert time flags ([d8e39c3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d8e39c3f0f6461ec53eff224655c6de76c745e2a))
* deprecate args ([041f704](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/041f7047e35729c8cfb21606cf1d91302add7372))
* following naming/casing conventions, add docs ([fb75e49](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fb75e49f10e9cd65eba53a8a47e03f7cb9be18a7))
* migration of and suggestions for id flags ([bfbf6c4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/bfbf6c41af97699aca332de90838d75467c5d4ca))
* readonly properties for static class (ex: summary) ([7b60766](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/7b60766acc917d7dd71852483f454cad26b38d5d))



## [1.2.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.2...1.2.3) (2022-12-18)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.45.0 to 5.46.1 ([d681a09](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d681a096ce341a6e2d2558ae73908676cdd4c6fc))



## [1.2.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.1...1.2.2) (2022-12-16)


### Bug Fixes

* requiresProject ([1fca5bd](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/1fca5bd7816984a73186e2373bd4a5734870ee9d))



## [1.2.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.7...1.2.1) (2022-12-09)



# [1.2.0-beta.7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.6...1.2.0-beta.7) (2022-12-09)


### Bug Fixes

* cause prerelease ([7e33b8e](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/7e33b8eea13588dc253ffff2b530ee29b21b8341))



# [1.2.0-beta.6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.5...1.2.0-beta.6) (2022-12-08)


### Features

* detect duplicate aliases ([5ed9a39](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5ed9a39f4df9d161f30920f0f2b8f601db1a0775))



# [1.2.0-beta.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.4...1.2.0-beta.5) (2022-12-08)


### Features

* also handle requiresProject ([9a4dd96](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/9a4dd96a250df64222c8eeefab2cac22a2435550))
* no builtin boolean flags ([f3aadc8](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/f3aadc80d33440bb8fb4d7272b1ff6c623ff67ef))



# [1.2.0-beta.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.3...1.2.0-beta.4) (2022-12-08)


### Features

* handle longDescription ([b2fca2d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/b2fca2d2af4c1bf1310a356555f668998af78d5a))



# [1.2.0-beta.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.2...1.2.0-beta.3) (2022-12-07)


### Bug Fixes

* proper replacements on this.ux ([1a134ab](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/1a134ab17b8cb6346040e8c3667ba05ad339b667))


### Features

* stop oclif/command or flags import ([8f87695](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/8f876955a86003db1fa6a97532f64d484b0d0f35))



# [1.2.0-beta.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.2.0-beta.1...1.2.0-beta.2) (2022-12-05)


### Bug Fixes

* cause release ([03a0d41](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/03a0d41fb18c3bf261cd7013509f416fb2b2a5a1))
* cause release ([69fa0b7](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/69fa0b7b2189240df9bdc3bc2abe89c4df6181c8))
* don't do charnode twice ([902dfe1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/902dfe1e807959655f3b67ed2d3b6449afa58e6c))
* only underline the class identifier, not the entire class ([2db9e7d](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2db9e7d40911750f10d6284fd5080fc7980c384d))


### Features

* migration rules ([c0cd575](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c0cd57501f6c0588ff2ba2e6a86e4f43bfd35e51))


### Performance Improvements

* don't return rules when outside of commands dir ([fbc44d1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fbc44d113b2413d26b4a5f958444956c3c0b32c0))



# [1.2.0-beta.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.1.5...1.2.0-beta.1) (2022-12-02)


### Bug Fixes

* description on import/base rule ([fdbaa54](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fdbaa54d8cf7a54859b00d3a35d416903d493077))


### Features

* sfdx migration helpers ([fea79bb](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fea79bb330c82185dc98c76242d7f7ccf77829c6))



## [1.1.5](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.1.4...1.1.5) (2022-10-30)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.40.1 to 5.41.0 ([68c5c50](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/68c5c50fc14da604bd7d17b0729fbd36cc8b9557))



## [1.1.4](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.1.3...1.1.4) (2022-10-22)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.40.0 to 5.40.1 ([b862d98](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/b862d98d00a15d10f1eb31bf456326a5edcfa941))



## [1.1.3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.1.2...1.1.3) (2022-10-15)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.39.0 to 5.40.0 ([ddeedc6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ddeedc62c3bb31cb51c522612485768d0023b625))



## [1.1.2](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/1.1.1...1.1.2) (2022-10-08)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.38.1 to 5.39.0 ([ba80bda](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ba80bda50525bb29140b27594ede388ce032ca80))



## [1.1.1](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/v1.1.0...1.1.1) (2022-09-23)


### Bug Fixes

* **deps:** bump @typescript-eslint/utils from 5.36.1 to 5.38.0 ([a4ee673](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a4ee6734a94d03eed3e628e32e10d7e3f1ccf5cf))



# [1.1.0](https://github.com/salesforcecli/eslint-plugin-sf-plugin/compare/d2b7a12505c7a8056f839352a33fea4a022ec5a9...v1.1.0) (2022-08-15)


### Bug Fixes

* cause release ([a9051f3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/a9051f3b89eb6f255558c1ad65ceca3c3e1a9f6e))
* correct validation for duration flags's default value ([9fd41be](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/9fd41bee7f610b2a547e9d6545f560d889c03d9e))
* force release ([2824a62](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2824a620f52084b6a7b6fa98b6eadc40e287dfd6))
* module.exports from outermost ([c6e2670](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c6e2670c997936e70246313ab62c2fd2e2b42b39))
* plugin naming conventions with namespace ([fff3db3](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/fff3db3c68c607fefcb0ca7f6199f874190425f0))
* ts exports ([8dc541f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/8dc541f03d48b0f457b161e4ccff31984511fbfc))
* unit tests ([c8f55d9](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/c8f55d990dbd94df5793eb0de367b2cb90b64f13))


### Features

* cause release ([9c9446f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/9c9446f32e4ce8a70bb71a9b36d0931bfbcfe721))
* cause release ([5e5318f](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/5e5318f972748b1dabbfd3befa6a44c4d32de840))
* cause release ([2a6c99c](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/2a6c99cccc566b64d9e725afca5c51eb1e551d0e))
* cause release ([e9bf9ab](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/e9bf9abfe57504fe6a4f6b1f89f366d8d9ad08ba))
* command example and summaries ([8461761](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/8461761be31008fe8279c92a517c00532da8bcea))
* extract message on command summary/description ([6ffdebe](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/6ffdebea3215f81cf7e047e2f3db5103f36379a9))
* force commonjs ([222c345](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/222c345766091e9ec6a58ed94df1a8b7104b056d))
* handle possible non-static flags prop ([0cb2781](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0cb278185f740c1af7194eb414aa4365da72c809))
* importable config ([0cc5a6e](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/0cc5a6e3bdb4ce3787da1a536e86a61222458858))
* lower kebab-case for flags + autofix ([364dabd](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/364dabd695aee4f2e847cd8e0b1d83207137410d))
* min/max warns if no default ([49d58f6](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/49d58f634fc63ff968c6d12d99dd018b3638cf6e))
* only apply in /commands folder ([1c04f52](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/1c04f523cc9e05ae95099f271a5f620189f6a55b))
* prevent json flag ([ee39ddd](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/ee39ddd9f554c50c8b06c3b6e118b3e40d87fbd7))
* prevent use of h as short char ([46e2764](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/46e27648aa98cc4807364e507b062f8956203f3e))
* publish a config ([d2b7a12](https://github.com/salesforcecli/eslint-plugin-sf-plugin/commit/d2b7a12505c7a8056f839352a33fea4a022ec5a9))



