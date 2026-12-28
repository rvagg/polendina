## [3.3.4](https://github.com/rvagg/polendina/compare/v3.3.3...v3.3.4) (2026-10-24)

### Trivial Changes

* remove dead code, document and test raw-loader ([#206](https://github.com/rvagg/polendina/issues/206)) ([3ce94c0](https://github.com/rvagg/polendina/commit/3ce94c02208d72e8c174d6607bc30266e2ad69aa))

## [3.4.2](https://github.com/rvagg/polendina/compare/v3.4.1...v3.4.2) (2026-12-25)


### Trivial Changes

* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([#234](https://github.com/rvagg/polendina/issues/234)) ([85c4163](https://github.com/rvagg/polendina/commit/85c41637ba8db0f76704314c004876252b87b10c))
* **deps:** bump puppeteer from 25.19.0 to 26.3.0 ([#233](https://github.com/rvagg/polendina/issues/233)) ([08861ea](https://github.com/rvagg/polendina/commit/08861ea61ba8f89e302480d4611d87834112c941))
* **deps:** bump strip-ansi from 7.2.0 to 8.0.0 ([#232](https://github.com/rvagg/polendina/issues/232)) ([91f35eb](https://github.com/rvagg/polendina/commit/91f35eba61faed56c74aaefd3f3fc24f2002e9c1))

## [3.4.1](https://github.com/rvagg/polendina/compare/v3.4.0...v3.4.1) (2026-12-11)


### Tests

* run the suite with a pinned, locked mocha ([#226](https://github.com/rvagg/polendina/issues/226)) ([8fcfe9a](https://github.com/rvagg/polendina/commit/8fcfe9a772318c0b52e62e43052a4bff7082d9b4))


### Trivial Changes

* **deps:** bump actions/setup-node from 7.1.0 to 7.2.0 ([#224](https://github.com/rvagg/polendina/issues/224)) ([fc17ff7](https://github.com/rvagg/polendina/commit/fc17ff7e5d61d451b2f063d2d3a1a23c3185088d))
* **deps:** bump glob from 14.0.7 to 15.0.0 ([#222](https://github.com/rvagg/polendina/issues/222)) ([85c5179](https://github.com/rvagg/polendina/commit/85c517989dd02905b6705f4626b781d60529fc02))

## [3.4.0](https://github.com/rvagg/polendina/compare/v3.3.8...v3.4.0) (2026-11-07)


### Features

* test a consumer's page with --static and --page-url ([25db6e4](https://github.com/rvagg/polendina/commit/25db6e482fa8eb3b594bb160097f85d6d7cdfc46))


### Bug Fixes

* redirect page directories and clarify browser failures ([93dbf7d](https://github.com/rvagg/polendina/commit/93dbf7d7508994f226be554fabd5d324ae843edc))


### Tests

* remove request-timing race from navigation timeout check ([#221](https://github.com/rvagg/polendina/issues/221)) ([89e0f4a](https://github.com/rvagg/polendina/commit/89e0f4ae548915750b06a20322ec3d1e2910590d))

## [3.3.8](https://github.com/rvagg/polendina/compare/v3.3.7...v3.3.8) (2026-11-03)


### Trivial Changes

* **deps:** bump rvagg/waxseal from 0.2.1 to 0.2.3 ([#217](https://github.com/rvagg/polendina/issues/217)) ([a0a7f83](https://github.com/rvagg/polendina/commit/a0a7f8369df57dc430f8e32d79f05d95f0ff2f4c))

## [3.3.7](https://github.com/rvagg/polendina/compare/v3.3.6...v3.3.7) (2026-11-02)


### Trivial Changes

* **deps:** bump glob from 13.0.6 to 14.0.3 ([#215](https://github.com/rvagg/polendina/issues/215)) ([c59b162](https://github.com/rvagg/polendina/commit/c59b162ad8482e3cafec5f65328882ad2cf62c44))
* **deps:** bump rvagg/waxseal from 0.2.0 to 0.2.1 ([#214](https://github.com/rvagg/polendina/issues/214)) ([036c4c3](https://github.com/rvagg/polendina/commit/036c4c33b2493233920742cfeb23a8e573a86bbb))

## [3.3.6](https://github.com/rvagg/polendina/compare/v3.3.5...v3.3.6) (2026-10-30)


### Bug Fixes

* install Chrome at launch when npm blocked puppeteer's postinstall ([#213](https://github.com/rvagg/polendina/issues/213)) ([8c490a9](https://github.com/rvagg/polendina/commit/8c490a9a5315d935bcbd557956bd4c84161a071f))


### Trivial Changes

* **ci:** upgrade waxseal to v0.1.1 ([#209](https://github.com/rvagg/polendina/issues/209)) ([47e6600](https://github.com/rvagg/polendina/commit/47e66001eebacee74a7ec6d3717b648e10cc2125))
* **ci:** upgrade waxseal to v0.2.0 ([#212](https://github.com/rvagg/polendina/issues/212)) ([fcd12d1](https://github.com/rvagg/polendina/commit/fcd12d1cc14c05408109ff1c8be00ec584327373))
* **deps:** bump actions/upload-artifact from 7.0.1 to 7.0.2 ([#211](https://github.com/rvagg/polendina/issues/211)) ([8866036](https://github.com/rvagg/polendina/commit/886603605573110e2188aad09e4c203a1c63bba1))

## [3.3.5](https://github.com/rvagg/polendina/compare/v3.3.4...v3.3.5) (2026-10-28)


### Trivial Changes

* replace shared workflows and harden release automation ([#207](https://github.com/rvagg/polendina/issues/207)) ([13ab689](https://github.com/rvagg/polendina/commit/13ab68956a58dc3398d8d9fad041e7e7f8769a5c))

## [3.3.3](https://github.com/rvagg/polendina/compare/v3.3.2...v3.3.3) (2026-10-24)

### Tests

* run fixtures from a packed install in temporary consumers ([#205](https://github.com/rvagg/polendina/issues/205)) ([d1601fc](https://github.com/rvagg/polendina/commit/d1601fcc94b50bb6192629173500b85443a405f2))

## [3.3.2](https://github.com/rvagg/polendina/compare/v3.3.1...v3.3.2) (2026-10-24)

### Bug Fixes

* **tape:** resolve browser polyfills via createRequire, not by path ([#203](https://github.com/rvagg/polendina/issues/203)) ([f1441cf](https://github.com/rvagg/polendina/commit/f1441cfd77b2f4dc76f8f302abf0143f8e60d7fa))

### Trivial Changes

* add agent context files ([#204](https://github.com/rvagg/polendina/issues/204)) ([e822ab3](https://github.com/rvagg/polendina/commit/e822ab366f6b9a6ade72ab2e93ca08952b23e56a))

## [3.3.1](https://github.com/rvagg/polendina/compare/v3.3.0...v3.3.1) (2026-10-19)

### Trivial Changes

* **deps:** bump actions/setup-node from 7.0.0 to 7.1.0 ([#202](https://github.com/rvagg/polendina/issues/202)) ([72fbc6f](https://github.com/rvagg/polendina/commit/72fbc6f88df2ec9341e545c8fa7fdcbc85e9fd24))

## [3.3.0](https://github.com/rvagg/polendina/compare/v3.2.26...v3.3.0) (2026-09-21)

### Features

* **mocha:** support mocha@12 while maintaining 11 support ([#201](https://github.com/rvagg/polendina/issues/201)) ([0d05415](https://github.com/rvagg/polendina/commit/0d05415be4faeac5e53d378b87a1ac787c27a58f))

## [3.2.26](https://github.com/rvagg/polendina/compare/v3.2.25...v3.2.26) (2026-07-30)

### Bug Fixes

* disable tsconfig resolution in webpack config ([5d3a776](https://github.com/rvagg/polendina/commit/5d3a776a158d9e10c5dccb013e02d395eb20fa8f))

### Trivial Changes

* downgrade broken changelog maker, backfill entries ([5df59bf](https://github.com/rvagg/polendina/commit/5df59bf002411249979529904a92c9f01821f3dd))

## [3.2.25](https://github.com/rvagg/polendina/compare/v3.2.24...v3.2.25) (2026-07-14)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.4.0 to 7.0.0 ([#182](https://github.com/rvagg/polendina/issues/182)) ([d94a91f](https://github.com/rvagg/polendina/commit/d94a91f3d39e75139e8a3caeff92955bb3b1495a))

## [3.2.24](https://github.com/rvagg/polendina/compare/v3.2.23...v3.2.24) (2026-07-07)

### Trivial Changes

* **deps:** bump st from 3.0.4 to 4.0.2 ([#181](https://github.com/rvagg/polendina/issues/181)) ([b482f73](https://github.com/rvagg/polendina/commit/b482f73b8c08accf78b6a0c2242e8336a9ef5e3c))

## [3.2.23](https://github.com/rvagg/polendina/compare/v3.2.22...v3.2.23) (2026-06-22)

### Trivial Changes

* **deps:** bump actions/checkout from 6 to 7 ([#180](https://github.com/rvagg/polendina/issues/180)) ([47aacfe](https://github.com/rvagg/polendina/commit/47aacfe2b4f11fa03ef71c350ac8d56e7be8ef56))

## [3.2.22](https://github.com/rvagg/polendina/compare/v3.2.21...v3.2.22) (2026-05-20)

### Trivial Changes

* **deps:** bump puppeteer from 24.43.1 to 25.0.4 ([#179](https://github.com/rvagg/polendina/issues/179)) ([9c69228](https://github.com/rvagg/polendina/commit/9c692289ddb9104d87f06a896770beee830d8dcf))

## [3.2.21](https://github.com/rvagg/polendina/compare/v3.2.20...v3.2.21) (2026-04-28)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.3.0 to 6.4.0 ([#177](https://github.com/rvagg/polendina/issues/177)) ([f14e76b](https://github.com/rvagg/polendina/commit/f14e76b306e33cc2a70804226df112aa5119b6a0))

## [3.2.20](https://github.com/rvagg/polendina/compare/v3.2.19...v3.2.20) (2026-03-06)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.2.0 to 6.3.0 ([#176](https://github.com/rvagg/polendina/issues/176)) ([f8e9d55](https://github.com/rvagg/polendina/commit/f8e9d556784e7b4a9ed17f76e044837265d0fe58))

## [3.2.19](https://github.com/rvagg/polendina/compare/v3.2.18...v3.2.19) (2026-01-21)

### Trivial Changes

* **ci:** OIDC publishing ([#175](https://github.com/rvagg/polendina/issues/175)) ([6117276](https://github.com/rvagg/polendina/commit/611727608b2e5f29c17042392c56c7ea03f19c16))
* **deps:** bump actions/setup-node from 6.1.0 to 6.2.0 ([#174](https://github.com/rvagg/polendina/issues/174)) ([d82dd3e](https://github.com/rvagg/polendina/commit/d82dd3e77a77254c71f6bb003a800c15cf53a140))

## [3.2.18](https://github.com/rvagg/polendina/compare/v3.2.17...v3.2.18) (2025-12-05)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.0.0 to 6.1.0 ([#173](https://github.com/rvagg/polendina/issues/173)) ([1529a5b](https://github.com/rvagg/polendina/commit/1529a5b31d2dc15b14ea61109ed5ae30f2cd45bb))

## [3.2.17](https://github.com/rvagg/polendina/compare/v3.2.16...v3.2.17) (2025-11-24)

### Trivial Changes

* **deps:** bump actions/checkout from 5 to 6 ([#172](https://github.com/rvagg/polendina/issues/172)) ([fb47e06](https://github.com/rvagg/polendina/commit/fb47e0665408776d6d57cf6da067ab3494ef05b2))

## [3.2.16](https://github.com/rvagg/polendina/compare/v3.2.15...v3.2.16) (2025-11-24)

### Trivial Changes

* **deps:** bump glob from 11.1.0 to 13.0.0 ([#171](https://github.com/rvagg/polendina/issues/171)) ([ca356a5](https://github.com/rvagg/polendina/commit/ca356a52505e98d399e2faaa3f45c4e96971494f))

## [3.2.15](https://github.com/rvagg/polendina/compare/v3.2.14...v3.2.15) (2025-10-14)

### Trivial Changes

* **deps:** bump actions/setup-node from 5.0.0 to 6.0.0 ([#169](https://github.com/rvagg/polendina/issues/169)) ([5ca5fcb](https://github.com/rvagg/polendina/commit/5ca5fcb0b20cfb13a94e923a15838d1598edd454))

## [3.2.14](https://github.com/rvagg/polendina/compare/v3.2.13...v3.2.14) (2025-09-04)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.4.0 to 5.0.0 ([#168](https://github.com/rvagg/polendina/issues/168)) ([f6b32d6](https://github.com/rvagg/polendina/commit/f6b32d6e17d5b8b0bde43d696f91832dde2e96eb))

## [3.2.13](https://github.com/rvagg/polendina/compare/v3.2.12...v3.2.13) (2025-08-25)

### Trivial Changes

* **deps-dev:** bump chai from 5.3.3 to 6.0.1 in /test/fixtures/mocha ([#156](https://github.com/rvagg/polendina/issues/156)) ([12fe903](https://github.com/rvagg/polendina/commit/12fe9037f8abf2ff16d27e8fca8880aa97a9cc34))
* **deps-dev:** bump chai in /test/fixtures/bare-async ([#164](https://github.com/rvagg/polendina/issues/164)) ([da6a716](https://github.com/rvagg/polendina/commit/da6a716a257a55f4f8ab524b30402b1c075bf164))
* **deps-dev:** bump chai in /test/fixtures/bare-async-esm ([#167](https://github.com/rvagg/polendina/issues/167)) ([9040a8a](https://github.com/rvagg/polendina/commit/9040a8acb40413fe640e2ae6045c9bffb39e7965))
* **deps-dev:** bump chai in /test/fixtures/bare-async-failure ([#155](https://github.com/rvagg/polendina/issues/155)) ([ce38899](https://github.com/rvagg/polendina/commit/ce38899c11bdd28fa15d91c999c334a0330f4034))
* **deps-dev:** bump chai in /test/fixtures/bare-async-failure-esm ([#157](https://github.com/rvagg/polendina/issues/157)) ([8dd7b92](https://github.com/rvagg/polendina/commit/8dd7b929503959206342b9e5adc798ec7c0b88c8))
* **deps-dev:** bump chai in /test/fixtures/bare-sync ([#158](https://github.com/rvagg/polendina/issues/158)) ([6e28f77](https://github.com/rvagg/polendina/commit/6e28f77dbc0491345b03fd8c80d50f9d2c480236))
* **deps-dev:** bump chai in /test/fixtures/bare-sync-esm ([#163](https://github.com/rvagg/polendina/issues/163)) ([2fec658](https://github.com/rvagg/polendina/commit/2fec658f126f0ddfd1b314587e304be5927908fe))
* **deps-dev:** bump chai in /test/fixtures/bare-sync-failure ([#161](https://github.com/rvagg/polendina/issues/161)) ([1fb1255](https://github.com/rvagg/polendina/commit/1fb1255ebf654248e86250e724c03d7eae71f3df))
* **deps-dev:** bump chai in /test/fixtures/bare-sync-failure-esm ([#159](https://github.com/rvagg/polendina/issues/159)) ([40b0ae3](https://github.com/rvagg/polendina/commit/40b0ae3b0ebd3f6a6be5d4801f8ad5485bd12f03))
* **deps-dev:** bump chai in /test/fixtures/mocha-esm ([#162](https://github.com/rvagg/polendina/issues/162)) ([8680077](https://github.com/rvagg/polendina/commit/86800774ff313a9f6d7d71bec2eb1ae0b8aa7722))
* **deps-dev:** bump chai in /test/fixtures/mocha-failure ([#165](https://github.com/rvagg/polendina/issues/165)) ([861af99](https://github.com/rvagg/polendina/commit/861af992146d5ab44aecdea2f6bdc8806e9bcb35))
* **deps-dev:** bump chai in /test/fixtures/mocha-failure-esm ([#166](https://github.com/rvagg/polendina/issues/166)) ([72686c2](https://github.com/rvagg/polendina/commit/72686c2252150d0aae7606cb44b08727f355cf11))
* **deps-dev:** bump chai in /test/fixtures/webpack-merge ([#160](https://github.com/rvagg/polendina/issues/160)) ([9758096](https://github.com/rvagg/polendina/commit/97580965166e4a669f58350db204c8a07c9a9142))

## [3.2.12](https://github.com/rvagg/polendina/compare/v3.2.11...v3.2.12) (2025-08-13)

### Trivial Changes

* **deps:** bump actions/checkout from 4 to 5 ([#154](https://github.com/rvagg/polendina/issues/154)) ([8fadb93](https://github.com/rvagg/polendina/commit/8fadb93f46610eb3bf317429a89c4b4acd073f32))

## [3.2.11](https://github.com/rvagg/polendina/compare/v3.2.10...v3.2.11) (2025-05-31)

### Trivial Changes

* **deps:** bump yargs from 17.7.2 to 18.0.0 ([720a32d](https://github.com/rvagg/polendina/commit/720a32d6870e1ec5f70e916846119313601e27e3))
* update st to version that fixes deprecations ([c0c0636](https://github.com/rvagg/polendina/commit/c0c0636240cd93348f71ceed7f679a66aff592d3))

## [3.2.10](https://github.com/rvagg/polendina/compare/v3.2.9...v3.2.10) (2025-04-14)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.3.0 to 4.4.0 ([12fcf24](https://github.com/rvagg/polendina/commit/12fcf242f503693a1c4737e6ced422723745d040))

## [3.2.9](https://github.com/rvagg/polendina/compare/v3.2.8...v3.2.9) (2025-03-17)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.2.0 to 4.3.0 ([5a81af6](https://github.com/rvagg/polendina/commit/5a81af665d93c86776b6b8acd82305bad6d8a0d1))

## [3.2.8](https://github.com/rvagg/polendina/compare/v3.2.7...v3.2.8) (2025-01-28)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.1.0 to 4.2.0 ([c113908](https://github.com/rvagg/polendina/commit/c1139085228977340f9e49058a3fa8583adc4d66))

## [3.2.7](https://github.com/rvagg/polendina/compare/v3.2.6...v3.2.7) (2025-01-13)

### Trivial Changes

* **deps:** bump puppeteer from 23.11.1 to 24.0.0 ([3db9243](https://github.com/rvagg/polendina/commit/3db9243474c81e14331a373c310b655a216a9f99))

## [3.2.6](https://github.com/rvagg/polendina/compare/v3.2.5...v3.2.6) (2024-12-03)

### Trivial Changes

* **deps-dev:** bump mocha in /test/fixtures/mocha ([2694528](https://github.com/rvagg/polendina/commit/2694528c0dd35224c6dfa9f608cd89285afc187e))
* **deps-dev:** bump mocha in /test/fixtures/mocha-esm ([42d3c28](https://github.com/rvagg/polendina/commit/42d3c28e42513aa87204c1ecac9d960d54c275c6))
* **deps-dev:** bump mocha in /test/fixtures/mocha-failure ([56aef00](https://github.com/rvagg/polendina/commit/56aef004cd68f3c5c80fd4ba8344ae04c6b99193))
* **deps-dev:** bump mocha in /test/fixtures/mocha-failure-esm ([e685972](https://github.com/rvagg/polendina/commit/e685972590ad5bea7f7bc3b99fd63f4c5d81e7b3))

## [3.2.5](https://github.com/rvagg/polendina/compare/v3.2.4...v3.2.5) (2024-10-25)

### Bug Fixes

* adapt to Node.js 23 ESM CJS import wrapper ([85c1353](https://github.com/rvagg/polendina/commit/85c13537efa1316f7e77e269cf9a4e7664fa6e59))

### Trivial Changes

* **deps:** bump actions/setup-node from 4.0.4 to 4.1.0 ([f52212d](https://github.com/rvagg/polendina/commit/f52212d85c8e2a06a3ef596a7f0130a65fda76a2))
* update deps ([cfd7be4](https://github.com/rvagg/polendina/commit/cfd7be4fff78503eccef4fc328cec14ecff68f0e))

## [3.2.4](https://github.com/rvagg/polendina/compare/v3.2.3...v3.2.4) (2024-09-26)

### Trivial Changes

* **deps-dev:** bump chai from 4.5.0 to 5.1.1 in /test/fixtures/mocha ([ab2e24f](https://github.com/rvagg/polendina/commit/ab2e24fd27591fa820c12eb5c667904047afc023))
* **deps-dev:** bump chai in /test/fixtures/bare-async-esm ([3cd6cda](https://github.com/rvagg/polendina/commit/3cd6cda77d356c18617c376c65737a025f790c7c))
* **deps-dev:** bump chai in /test/fixtures/bare-async-failure-esm ([093dd73](https://github.com/rvagg/polendina/commit/093dd73580347d783fe55231b8ba77fa53afca95))
* **deps-dev:** bump chai in /test/fixtures/bare-sync-esm ([7249d99](https://github.com/rvagg/polendina/commit/7249d995edf86cfc756cbca2e305cbf35c68f5af))
* **deps-dev:** bump chai in /test/fixtures/bare-sync-failure-esm ([dfa8b32](https://github.com/rvagg/polendina/commit/dfa8b3253a5038f2ac9748b7b21db56380da7808))
* **deps-dev:** bump chai in /test/fixtures/mocha-esm ([2f437a2](https://github.com/rvagg/polendina/commit/2f437a23b5249a75e68854a8e41b8c5039063827))
* **deps-dev:** bump chai in /test/fixtures/mocha-failure ([a27175a](https://github.com/rvagg/polendina/commit/a27175ab02c7bee34dbb3be443accae34913818e))
* **deps-dev:** bump chai in /test/fixtures/mocha-failure-esm ([24d22a7](https://github.com/rvagg/polendina/commit/24d22a71bb48875c279956b608fc49e9a3efe69e))
* **deps-dev:** bump chai in /test/fixtures/webpack-merge ([850adbb](https://github.com/rvagg/polendina/commit/850adbbe29c6e668fb61c1ca30e4634b99a96a13))

## [3.2.3](https://github.com/rvagg/polendina/compare/v3.2.2...v3.2.3) (2024-09-26)

### Trivial Changes

* **deps:** bump actions/checkout from 3 to 4 ([c49b799](https://github.com/rvagg/polendina/commit/c49b7993eafccb7815a80950ff4bd3f10934a7f4))

## [3.2.2](https://github.com/rvagg/polendina/compare/v3.2.1...v3.2.2) (2024-09-25)

### Trivial Changes

* **deps:** bump actions/setup-node from 3.5.1 to 4.0.4 ([479fa2a](https://github.com/rvagg/polendina/commit/479fa2a7c5809d19fd5f0e0611307fe228ce2313))
* update deps ([488fd9c](https://github.com/rvagg/polendina/commit/488fd9caca279a8c07d6a17cde2f5b81d8066d78))

## [3.2.1](https://github.com/rvagg/polendina/compare/v3.2.0...v3.2.1) (2023-05-16)


### Bug Fixes

* properly handle subdirectories & relative directory tests ([4ea4a50](https://github.com/rvagg/polendina/commit/4ea4a5011385abdff614f2602e9be6be8cdd1d47))

## [3.2.0](https://github.com/rvagg/polendina/compare/v3.1.0...v3.2.0) (2023-05-15)


### Features

* big 'ol dependency update & associated fixes ([7e7bfc1](https://github.com/rvagg/polendina/commit/7e7bfc148c97384cd7c5f05d4b1a2894d0eb90d1))


### Bug Fixes

* ./ for registry loading, even on windows ([70d4c1f](https://github.com/rvagg/polendina/commit/70d4c1ff50616ad79def41c0d3b55f2668716d80))
* debug nonzero exit codes (windows, CI) ([362f6c5](https://github.com/rvagg/polendina/commit/362f6c55437dc11a164f821ef31f9f1fe130a10b))
* defer final console.log() ([b524822](https://github.com/rvagg/polendina/commit/b524822ea77ce72236190a2bffa2cf147a8f7c97))
* extend timeouts, add debugging (for CI) ([f71ad1a](https://github.com/rvagg/polendina/commit/f71ad1a0bb497898082a55823647061ab696e4ca))
* remove extraneous 'console' event ([02b884a](https://github.com/rvagg/polendina/commit/02b884a7504079ee1b9f27643f53653bafa0f017))
* sequence console.log() calls ([839fceb](https://github.com/rvagg/polendina/commit/839fceb045b60ef9b8e27e9a7b41ec26e37f898c))
* update node versions in CI ([aa2f616](https://github.com/rvagg/polendina/commit/aa2f616a1e2e92589b05c618e873758ab0aa6d46))


### Trivial Changes

* **no-release:** bump actions/setup-node from 3.1.1 to 3.2.0 ([#58](https://github.com/rvagg/polendina/issues/58)) ([115db86](https://github.com/rvagg/polendina/commit/115db867ce096bae7dcb34c94eed86c94738409e))
* **no-release:** bump actions/setup-node from 3.2.0 to 3.3.0 ([#59](https://github.com/rvagg/polendina/issues/59)) ([313dffd](https://github.com/rvagg/polendina/commit/313dffd40fb58a19bc528d4a31b937e34cab7a1f))
* **no-release:** bump actions/setup-node from 3.3.0 to 3.4.0 ([#67](https://github.com/rvagg/polendina/issues/67)) ([6d1aa17](https://github.com/rvagg/polendina/commit/6d1aa176013ab76e9370df360a4a39ad87644bdd))
* **no-release:** bump actions/setup-node from 3.4.0 to 3.4.1 ([#70](https://github.com/rvagg/polendina/issues/70)) ([9de3e55](https://github.com/rvagg/polendina/commit/9de3e554bbc2eab075cd8bf6a31e2ad1838f17ab))
* **no-release:** bump actions/setup-node from 3.4.1 to 3.5.0 ([#85](https://github.com/rvagg/polendina/issues/85)) ([3bc465c](https://github.com/rvagg/polendina/commit/3bc465cc3c7853036020e70db170e4d76327d610))
* **no-release:** bump actions/setup-node from 3.5.0 to 3.5.1 ([#88](https://github.com/rvagg/polendina/issues/88)) ([113e5e4](https://github.com/rvagg/polendina/commit/113e5e4bf3cab293084f6ef6c3d2206b164da7cf))

## [3.1.0](https://github.com/rvagg/polendina/compare/v3.0.0...v3.1.0) (2022-05-10)


### Features

* bump puppeteer from 13.7.0 to 14.0.0 ([#57](https://github.com/rvagg/polendina/issues/57)) ([8ab4886](https://github.com/rvagg/polendina/commit/8ab48869f24984025aa3d38e90502c02729a1008))

## [3.0.0](https://github.com/rvagg/polendina/compare/v2.0.15...v3.0.0) (2022-05-02)


### ⚠ BREAKING CHANGES

* update deps (incl mocha@10) & silence mocha warning

### Bug Fixes

* update deps (incl mocha@10) & silence mocha warning ([c631362](https://github.com/rvagg/polendina/commit/c63136264d1663641c0ff5e92d003361a312ce7a))


### Trivial Changes

* **deps:** bump glob from 7.2.0 to 8.0.1 ([3e96580](https://github.com/rvagg/polendina/commit/3e96580427e685f3dece4226df42eae9670d1515))
* **deps:** bump puppeteer from 13.5.2 to 13.7.0 ([5489ebb](https://github.com/rvagg/polendina/commit/5489ebb84d7b30e28783d61011c57e46a9681402))
* **deps:** bump webpack from 5.70.0 to 5.72.0 ([ff7f9dd](https://github.com/rvagg/polendina/commit/ff7f9ddaa661683121ab6b4178a9a9678b854be6))
* **no-release:** bump actions/setup-node from 3.0.0 to 3.1.0 ([#50](https://github.com/rvagg/polendina/issues/50)) ([b59e0c1](https://github.com/rvagg/polendina/commit/b59e0c19fc72c45bbddadf560ba8cc78b71ce856))
* **no-release:** bump actions/setup-node from 3.1.0 to 3.1.1 ([#52](https://github.com/rvagg/polendina/issues/52)) ([0dd2cea](https://github.com/rvagg/polendina/commit/0dd2cea8a9ff43926db45db1b02c356e3eb56926))

### [2.0.15](https://github.com/rvagg/polendina/compare/v2.0.14...v2.0.15) (2022-03-08)


### Trivial Changes

* **deps:** bump puppeteer from 13.4.1 to 13.5.0 ([bb52f19](https://github.com/rvagg/polendina/commit/bb52f1987f9a686a81ec9b273a51e2b03ecb0a32))

### [2.0.14](https://github.com/rvagg/polendina/compare/v2.0.13...v2.0.14) (2022-03-04)


### Trivial Changes

* **deps:** bump webpack from 5.69.1 to 5.70.0 ([fb30b7b](https://github.com/rvagg/polendina/commit/fb30b7b75656d59afaf812e335e55cfec0033aba))
* **no-release:** bump actions/checkout from 2.4.0 to 3 ([#46](https://github.com/rvagg/polendina/issues/46)) ([6beb163](https://github.com/rvagg/polendina/commit/6beb163d51707a158374c304e40df0fc2bcd1a0c))

### [2.0.13](https://github.com/rvagg/polendina/compare/v2.0.12...v2.0.13) (2022-02-25)


### Trivial Changes

* **deps:** bump puppeteer from 13.3.2 to 13.4.0 ([b786a7e](https://github.com/rvagg/polendina/commit/b786a7eb637b9046b54473135e2ccce53b7d6d9b))
* **no-release:** bump actions/setup-node from 2.5.1 to 3.0.0 ([#45](https://github.com/rvagg/polendina/issues/45)) ([3f60aba](https://github.com/rvagg/polendina/commit/3f60aba983d7706aeff9fc955d161344ed9cb72f))

### [2.0.12](https://github.com/rvagg/polendina/compare/v2.0.11...v2.0.12) (2022-02-16)


### Trivial Changes

* **deps:** bump webpack from 5.68.0 to 5.69.0 ([76c656d](https://github.com/rvagg/polendina/commit/76c656dbffd076811f964b3792600ae238325eae))

### [2.0.11](https://github.com/rvagg/polendina/compare/v2.0.10...v2.0.11) (2022-02-10)


### Trivial Changes

* **deps:** bump puppeteer from 13.2.0 to 13.3.0 ([d0edab3](https://github.com/rvagg/polendina/commit/d0edab380271d915e8340c72fd76c0bfec35c23d))

### [2.0.10](https://github.com/rvagg/polendina/compare/v2.0.9...v2.0.10) (2022-02-09)


### Trivial Changes

* **deps:** bump puppeteer from 13.1.3 to 13.2.0 ([1583a26](https://github.com/rvagg/polendina/commit/1583a261f243b238a227afb4f7f5588e1760384c))

### [2.0.9](https://github.com/rvagg/polendina/compare/v2.0.8...v2.0.9) (2022-02-01)


### Trivial Changes

* **deps:** bump webpack from 5.67.0 to 5.68.0 ([3f796b4](https://github.com/rvagg/polendina/commit/3f796b44adf09fdbc32bd53f51c54a17cac469dc))

### [2.0.8](https://github.com/rvagg/polendina/compare/v2.0.7...v2.0.8) (2022-01-28)


### Trivial Changes

* **deps-dev:** bump tape from 5.4.1 to 5.5.0 in /test/fixtures/tape ([b564b82](https://github.com/rvagg/polendina/commit/b564b82aee325d58184ab2a0941352c482208e10))
* **deps-dev:** bump tape in /test/fixtures/tape-esm ([3f5db65](https://github.com/rvagg/polendina/commit/3f5db65286ca661cb0045f72752849c66fb04fb6))
* **deps-dev:** bump tape in /test/fixtures/tape-failure ([a928b0a](https://github.com/rvagg/polendina/commit/a928b0a0a0e381c06f6a27976bd9213c5d5b23f9))
* **deps-dev:** bump tape in /test/fixtures/tape-failure-esm ([4eba814](https://github.com/rvagg/polendina/commit/4eba81491603f947d778c22b48aa62b4a0585259))

### [2.0.7](https://github.com/rvagg/polendina/compare/v2.0.6...v2.0.7) (2022-01-25)


### Trivial Changes

* **deps-dev:** bump mocha from 9.1.4 to 9.2.0 in /test/fixtures/mocha ([600cd7c](https://github.com/rvagg/polendina/commit/600cd7c651b8d47cb9b99a296554c0fbe7eac605))
* **deps-dev:** bump mocha in /test/fixtures/mocha-esm ([9b3e67e](https://github.com/rvagg/polendina/commit/9b3e67e5f5cdafbcd6c5bd1b0b5b3b2addea4e6b))
* **deps-dev:** bump mocha in /test/fixtures/mocha-failure ([1e63d87](https://github.com/rvagg/polendina/commit/1e63d87bb156a6e6654843d0d60c3516f34e0a2c))
* **deps-dev:** bump mocha in /test/fixtures/mocha-failure-esm ([6efe0ee](https://github.com/rvagg/polendina/commit/6efe0ee4be480b2172717259735c8d9e36c7f2fd))

### [2.0.6](https://github.com/rvagg/polendina/compare/v2.0.5...v2.0.6) (2022-01-24)


### Trivial Changes

* **deps:** bump webpack from 5.66.0 to 5.67.0 ([#31](https://github.com/rvagg/polendina/issues/31)) ([e4b90f0](https://github.com/rvagg/polendina/commit/e4b90f059b1e35da553a343c9b1156330a653add))

### [2.0.5](https://github.com/rvagg/polendina/compare/v2.0.4...v2.0.5) (2022-01-18)


### Trivial Changes

* **deps:** bump puppeteer from 13.0.1 to 13.1.0 ([#30](https://github.com/rvagg/polendina/issues/30)) ([bbc956c](https://github.com/rvagg/polendina/commit/bbc956c9fae046cfdc67247e7d46042c329964cf))

### [2.0.4](https://github.com/rvagg/polendina/compare/v2.0.3...v2.0.4) (2022-01-13)


### Trivial Changes

* **deps:** bump webpack from 5.65.0 to 5.66.0 ([#29](https://github.com/rvagg/polendina/issues/29)) ([58a81f9](https://github.com/rvagg/polendina/commit/58a81f91fe326ab9a155d8339bab7fe42001a410))

### [2.0.3](https://github.com/rvagg/polendina/compare/v2.0.2...v2.0.3) (2022-01-04)


### Trivial Changes

* **deps-dev:** bump tape from 5.3.2 to 5.4.0 in /test/fixtures/tape ([c229ba3](https://github.com/rvagg/polendina/commit/c229ba3425c85a2dd050673da3321e329d745ab2))
* **deps-dev:** bump tape in /test/fixtures/tape-esm ([00d0e36](https://github.com/rvagg/polendina/commit/00d0e36b2850482e041fe61291cefe4d8a54d0b8))
* **deps-dev:** bump tape in /test/fixtures/tape-failure ([9517259](https://github.com/rvagg/polendina/commit/9517259f5f5ea05dae1a04c1f1a606afda467476))
* **deps-dev:** bump tape in /test/fixtures/tape-failure-esm ([f70b2d9](https://github.com/rvagg/polendina/commit/f70b2d97157545f89f61eed5363ccbda1b22257e))
* **deps:** bump actions/setup-node from 2.5.0 to 2.5.1 ([5bd1e5e](https://github.com/rvagg/polendina/commit/5bd1e5e6e668e1a66ebadfbf936b04bd1b5a82a7))

### [2.0.2](https://github.com/rvagg/polendina/compare/v2.0.1...v2.0.2) (2021-12-13)


### Trivial Changes

* **deps:** bump puppeteer from 12.0.1 to 13.0.0 ([4d82a04](https://github.com/rvagg/polendina/commit/4d82a04733e5adbd692e2c7ee5b8d91e7a275457))

### [2.0.1](https://github.com/rvagg/polendina/compare/v2.0.0...v2.0.1) (2021-12-09)


### Trivial Changes

* **deps-dev:** bump tape in /test/fixtures/tape-failure ([8e6bd35](https://github.com/rvagg/polendina/commit/8e6bd3575b9fe8cd3e3f252865aa7322dd724b5d))
* **deps-dev:** bump tape in /test/fixtures/tape-failure-esm ([325e8d4](https://github.com/rvagg/polendina/commit/325e8d4b5fb35de6b950044173b733e9233114ec))
* **deps:** bump actions/checkout from 2.3.4 to 2.4.0 ([0ff4939](https://github.com/rvagg/polendina/commit/0ff49399120f162955512827b427f5336e951280))
* **deps:** bump actions/setup-node from 2.4.0 to 2.5.0 ([cf1d48f](https://github.com/rvagg/polendina/commit/cf1d48f01b105f945b7a393703625cbd60348b18))
* **deps:** bump strip-ansi from 6.0.1 to 7.0.1 ([feeba0d](https://github.com/rvagg/polendina/commit/feeba0db755a83ee1d5b1e0d2730a8f9ae90a635))

## [2.0.0](https://github.com/rvagg/polendina/compare/v1.1.1...v2.0.0) (2021-12-08)


### ⚠ BREAKING CHANGES

* upgrade to webpack5

### Features

* support both ESM and CJS ([4de7f38](https://github.com/rvagg/polendina/commit/4de7f38ae789463c5907e8e3fcab05052b441730))
* upgrade to webpack5 ([4e99018](https://github.com/rvagg/polendina/commit/4e99018837d51cc125324804755593a50205a28d))


### Trivial Changes

* add dependabot config, also for fixtures ([d074252](https://github.com/rvagg/polendina/commit/d0742522961100022597f9e92512164ade788bee))
* update deps (those that can be updated without code changes) ([7cca22c](https://github.com/rvagg/polendina/commit/7cca22cbc3847757ca887cfc632cceb99ff6439f))

### [1.1.1](https://github.com/rvagg/polendina/compare/v1.1.0...v1.1.1) (2021-12-07)


### Bug Fixes

* no build step for release ([b91faf0](https://github.com/rvagg/polendina/commit/b91faf08395e6f8bc44b21d02d94c2136bcac942))


### Trivial Changes

* add auto-releases ([#17](https://github.com/rvagg/polendina/issues/17)) ([9e71246](https://github.com/rvagg/polendina/commit/9e71246667ba96d8253aa180271728b35e700b45))
