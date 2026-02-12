# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## 0.26.0 (2026-02-12)


### ⚠ BREAKING CHANGES

* update new LSP7/8 interface IDs ([#367](https://github.com/blaze-dev4980ertw/erc725.js/issues/367))
* remove supportsInterface
* update lsp3/lsp4 verificationData
* change LSP3 to SupportedStandards:LSP3Profile ([#307](https://github.com/blaze-dev4980ertw/erc725.js/issues/307))
* new encoding for static value types (not arrays `[]`) ([#288](https://github.com/blaze-dev4980ertw/erc725.js/issues/288))
* change `ArrayLength` value from `uint256` to `uint128` ([#287](https://github.com/blaze-dev4980ertw/erc725.js/issues/287))
* update schemas ([#274](https://github.com/blaze-dev4980ertw/erc725.js/issues/274))
* add LSP6 `ENCRYPT` permission in for encrypt/decrypt permissions methods. ([#223](https://github.com/blaze-dev4980ertw/erc725.js/issues/223))

### refactor

* change `ArrayLength` value from `uint256` to `uint128` ([#287](https://github.com/blaze-dev4980ertw/erc725.js/issues/287)) ([8903ab7](https://github.com/blaze-dev4980ertw/erc725.js/commit/8903ab7ed16c4aabe87c6bdae25f49143a547935))
* change LSP3 to SupportedStandards:LSP3Profile ([#307](https://github.com/blaze-dev4980ertw/erc725.js/issues/307)) ([7b5682b](https://github.com/blaze-dev4980ertw/erc725.js/commit/7b5682b49f8f8a1d64c713b60d98b40d7bf18578))
* new encoding for static value types (not arrays `[]`) ([#288](https://github.com/blaze-dev4980ertw/erc725.js/issues/288)) ([38586ea](https://github.com/blaze-dev4980ertw/erc725.js/commit/38586eaee937e0022dbd22741218651b87fe052d))
* remove supportsInterface ([b110a65](https://github.com/blaze-dev4980ertw/erc725.js/commit/b110a65487f440708ede6d508017c4914918c04f))
* update lsp3/lsp4 verificationData ([070ee76](https://github.com/blaze-dev4980ertw/erc725.js/commit/070ee76a1096f2b6f124a124a8f9f623a318f109))
* update new LSP7/8 interface IDs ([#367](https://github.com/blaze-dev4980ertw/erc725.js/issues/367)) ([f2775bc](https://github.com/blaze-dev4980ertw/erc725.js/commit/f2775bc4339f01e6751db80bb72ee1522c7499d2))
* update schemas ([#274](https://github.com/blaze-dev4980ertw/erc725.js/issues/274)) ([6b017bb](https://github.com/blaze-dev4980ertw/erc725.js/commit/6b017bb9aad3744f52b9ef969de71d18662ecc06))


### Features

* add  encoding / decoding for `bytes[CompactBytesArray]` ([#261](https://github.com/blaze-dev4980ertw/erc725.js/issues/261)) ([e9be194](https://github.com/blaze-dev4980ertw/erc725.js/commit/e9be1946fbe9dd12eb6654580bf22ab960d69d60))
* add `dynamicPart` in schema returned by `getSchema` ([b351362](https://github.com/blaze-dev4980ertw/erc725.js/commit/b351362385740bc6f7400b292c2850723a8d1d40))
* add `encode/decodeValueType` as public callable methods ([#325](https://github.com/blaze-dev4980ertw/erc725.js/issues/325)) ([feec38e](https://github.com/blaze-dev4980ertw/erc725.js/commit/feec38e1af94dd2bcf945bab9fde28a315411637))
* add ALL_PERMISSIONS flag to encoding ([ebad05c](https://github.com/blaze-dev4980ertw/erc725.js/commit/ebad05cd6a4345c1874ef3729ebaed7cd062ef0d))
* add checkPermissions function ([49c7eb5](https://github.com/blaze-dev4980ertw/erc725.js/commit/49c7eb5266601083257a99fcfd498a26e6956bab))
* add decoding/encoding support for tuples of CompactBytesArray ([#264](https://github.com/blaze-dev4980ertw/erc725.js/issues/264)) ([5906a7f](https://github.com/blaze-dev4980ertw/erc725.js/commit/5906a7f7d2ab93eb361aab3ae74b003f8760b1bd))
* add dynamic array encoding ([9c8cbf5](https://github.com/blaze-dev4980ertw/erc725.js/commit/9c8cbf5ab50ea49e47d456ff2af91820702a2e1e))
* add encoding/decoding for other types of compactBytesArray ([#262](https://github.com/blaze-dev4980ertw/erc725.js/issues/262)) ([2967ca9](https://github.com/blaze-dev4980ertw/erc725.js/commit/2967ca911ac7f10d285274836cd5f133b159c2ed))
* add LSP6 `ENCRYPT` permission in for encrypt/decrypt permissions methods. ([#223](https://github.com/blaze-dev4980ertw/erc725.js/issues/223)) ([098a9dc](https://github.com/blaze-dev4980ertw/erc725.js/commit/098a9dca2772a8a3ac0cb8ee9f6b8ee4f0c21d29))
* add more schemas available to parse via `getSchema` ([#351](https://github.com/blaze-dev4980ertw/erc725.js/issues/351)) ([ab66f9c](https://github.com/blaze-dev4980ertw/erc725.js/commit/ab66f9c6ebc2e24707c859caf0458225c538c1c8))
* Add new feature "Decode Mapping Key" ([19559b9](https://github.com/blaze-dev4980ertw/erc725.js/commit/19559b9a7cf94240aa5a0f22ebe8203b64c3ab86))
* add permission `EXECUTE_RELAY_CALL` ([39c6084](https://github.com/blaze-dev4980ertw/erc725.js/commit/39c6084e8bc915c5e69aae6c75ec724250dc021f))
* add permission related to 4337 ([be67de3](https://github.com/blaze-dev4980ertw/erc725.js/commit/be67de369fd6d6ad90c7b455b659365123049ef3))
* add schemas for LSP8 + LSP17 ([#311](https://github.com/blaze-dev4980ertw/erc725.js/issues/311)) ([445d511](https://github.com/blaze-dev4980ertw/erc725.js/commit/445d511a8af37830bc1d6d2bef707fc1f05b9890))
* Add support for `bool` (valueType) and `Boolean` (valueContent) ([#266](https://github.com/blaze-dev4980ertw/erc725.js/issues/266)) ([d87f683](https://github.com/blaze-dev4980ertw/erc725.js/commit/d87f683117e383f4d1dfc4178a5dfaa682592b25))
* add support for `bytesN` valueType from 1 to 32 ([d59bfdb](https://github.com/blaze-dev4980ertw/erc725.js/commit/d59bfdb372f096649bbc3f8c3079746b3c49ab2e))
* add support for multi types in mappings ([#357](https://github.com/blaze-dev4980ertw/erc725.js/issues/357)) ([119296c](https://github.com/blaze-dev4980ertw/erc725.js/commit/119296c1d7f40410657fc8a542335d6933ed1f06))
* add support to encode / decode any `uint8` to `uint256` types ([#355](https://github.com/blaze-dev4980ertw/erc725.js/issues/355)) ([4e4902b](https://github.com/blaze-dev4980ertw/erc725.js/commit/4e4902b8cd1ffa3cd9f2a2b26b5509e98d07ea65))
* add supportsInterface ([#243](https://github.com/blaze-dev4980ertw/erc725.js/issues/243)) ([1107f57](https://github.com/blaze-dev4980ertw/erc725.js/commit/1107f57dd0d0d73a441a5ebf9cd15b7b00e35e5b))
* allow to encode LSP2 Array length only ([#326](https://github.com/blaze-dev4980ertw/erc725.js/issues/326)) ([dcd8ad8](https://github.com/blaze-dev4980ertw/erc725.js/commit/dcd8ad8c9e5217b34e6d0a19ac1ca64f3fc39f8a))
* allow to load typed schemas from `schemas/` folder ([087bdc8](https://github.com/blaze-dev4980ertw/erc725.js/commit/087bdc860db864e39a3d92cdde2a549d01fd35ea))
* allow to pass `number` directly in array when encoding tuples ([7722fbc](https://github.com/blaze-dev4980ertw/erc725.js/commit/7722fbc641feeb6a221f09b6de01bb8fcead4915))
* allow to use `decodeData` to decode Array length only ([b6f82b7](https://github.com/blaze-dev4980ertw/erc725.js/commit/b6f82b742bc463a069425f60e3d9a3738e2487f1))
* export `getSchema` as a standalone function outside of class instance ([f1437b6](https://github.com/blaze-dev4980ertw/erc725.js/commit/f1437b6e8abfdf6856f44cb5881850ab61bd0d23))
* export `mapPermission` function and don't make it throw an error ([a1f258f](https://github.com/blaze-dev4980ertw/erc725.js/commit/a1f258f26bda4587f704b7c44e354322b30f364c))
* export function to get verification method ([2f5c41d](https://github.com/blaze-dev4980ertw/erc725.js/commit/2f5c41d222c8b5fbf25f098c62ee0cd6a3916f84))
* export method `isDataAuthentic` as static, single method or member of class ([87f1e94](https://github.com/blaze-dev4980ertw/erc725.js/commit/87f1e94f11d3fa65f1bc84f297004c3b5fc93ca1))
* export methods for encoding/decoding dataSourceWithHash and valueContent ([b26538f](https://github.com/blaze-dev4980ertw/erc725.js/commit/b26538fc6ff6d1cabbe4dc63b29866dd6dd479a4))
* include also `dynamicKeyPart` in the schema return by `getSchema` ([efe1a57](https://github.com/blaze-dev4980ertw/erc725.js/commit/efe1a57faf442ab5fb3d3bf242f0295e73024e3d))
* make library compatible with RPC urls ([3a91399](https://github.com/blaze-dev4980ertw/erc725.js/commit/3a91399fac341ce2e89c82c0405d5bb5a0115b63))
* new gas parameter ([bac6ad6](https://github.com/blaze-dev4980ertw/erc725.js/commit/bac6ad68c8268827e2e7e234afbb3c6711accd74))
* replace dynamic part with hex value when parsing schemas for `Mapping` keys ([33dd760](https://github.com/blaze-dev4980ertw/erc725.js/commit/33dd76092d7e3ea255ad982d3e80a5669d2a95b0))
* return `dynamicKeyName` and `dynamicKeyPart` for `getSchema` with Array ([1695a9f](https://github.com/blaze-dev4980ertw/erc725.js/commit/1695a9fa8acafe69539f9c065ccb8aec433c9ae5))
* Upgrade to viem and bigint. ([8b9fa5e](https://github.com/blaze-dev4980ertw/erc725.js/commit/8b9fa5e662568df5ec33f4ea31eebfe79a6f91d0))


### Bug Fixes

* [CompactBytesArray] type of arrays only work at the end of a tuple ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Add array support inside of tuples ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Add check for pretty printed and non-pretty printed versions of JSON ([f3f9303](https://github.com/blaze-dev4980ertw/erc725.js/commit/f3f9303c00464b6db6bd8758baece8c729a9fee3))
* Add for unknown verification method to allow for null verification data in LSP2 ([2497b6f](https://github.com/blaze-dev4980ertw/erc725.js/commit/2497b6feb3e7accc7b4b89fc1ccd4dacc65c9e75))
* Add missing exports due to merge conflict. ([599c67f](https://github.com/blaze-dev4980ertw/erc725.js/commit/599c67f003c12eef91ff6e4a8da85c4a0804a3bf))
* Add more fixes per PR comments ([bbb2569](https://github.com/blaze-dev4980ertw/erc725.js/commit/bbb2569bef116d57f2b8bb4736851a96dec715a0))
* Add test case to cover https://github.com/ERC725Alliance/erc725.js/issues/499 ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Add testing using legacy RPC provider supporting send(payload, callback) in addition to supporting async send(payload). We don't currently use async send(method, params) at all. ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Add workaround to read (bytes4,URI), repair none vs unknown signature. ([72f8212](https://github.com/blaze-dev4980ertw/erc725.js/commit/72f82123575c34ac2b53e9a1aa7cd1dae156393a))
* Additional PR repair ([87d8813](https://github.com/blaze-dev4980ertw/erc725.js/commit/87d8813b79e18bc5233154e9753925cdcb47403b))
* allow `number` in types for `dynamicKeyParts` ([1d33088](https://github.com/blaze-dev4980ertw/erc725.js/commit/1d33088044ccdbaf9dfd018366ce1075300efcbf))
* Allow external spec for fetch/convert ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* allow to decode `0x` as `0` for keyType `Array` ([6993b52](https://github.com/blaze-dev4980ertw/erc725.js/commit/6993b5279cd790ec77523bb547472d6788bf0b18))
* Apply suggestions from review ([46dd3d8](https://github.com/blaze-dev4980ertw/erc725.js/commit/46dd3d819ef3d8e80255cdb4dc1527b78755b40c))
* Apply suggestions. ([2e2a296](https://github.com/blaze-dev4980ertw/erc725.js/commit/2e2a2963b36af1424c7185a55d535672b6c5f350))
* BodyInit should be just string or buffer and not already Uint8Array ([1cfcaea](https://github.com/blaze-dev4980ertw/erc725.js/commit/1cfcaea2427d9aa9c3e3f396b0aef4db57858755))
* broken link in README.md ([618b1f8](https://github.com/blaze-dev4980ertw/erc725.js/commit/618b1f8692da0405d1afab78a2cf6e9bd0a0b194))
* Capture final coverage for the last commit ([03b0aa9](https://github.com/blaze-dev4980ertw/erc725.js/commit/03b0aa971e0335dbed4f7d5d9429f70e269ac90b))
* change lsp7 interface id from `0xe33f65c3` to `0x5fcaac27` ([2256214](https://github.com/blaze-dev4980ertw/erc725.js/commit/22562148d1126e36edc2a4969ff8482f99b60f44))
* Change to verification object ([be8d11c](https://github.com/blaze-dev4980ertw/erc725.js/commit/be8d11c3fbf1b8e2f87086bd2d11b3cac310cf3f))
* Change to version 20 and 22 of node. ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Cleanup ([82e6ab6](https://github.com/blaze-dev4980ertw/erc725.js/commit/82e6ab6033bd1203028ab2614d18fbe0f961faa4))
* Cleanup a bit with comments. ([869da5c](https://github.com/blaze-dev4980ertw/erc725.js/commit/869da5c5a9df68dfaae92797f505ec6f8e2f3adb))
* Cleanup and handle situation where one of many keys fails. Return null. ([ed5c7ba](https://github.com/blaze-dev4980ertw/erc725.js/commit/ed5c7bad79961807a54b3f952040f9f767cb9679))
* Cleanup error handler inside of getDataFromExternalSources ([0dbcbdd](https://github.com/blaze-dev4980ertw/erc725.js/commit/0dbcbdd28f72c0c171fc95ca3eca7fbe50fa5780))
* Cleanup Hash typedef. ([dee6240](https://github.com/blaze-dev4980ertw/erc725.js/commit/dee6240f4b3b1e64799a07feb8a35b26cb2bef2c))
* Cleanup old eslint and mov msw to be properly in devDeps. Also do some upgrades and npm audit checks. ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Cleanup to use size, slice and concat instead of messing around with chars. ([92907b8](https://github.com/blaze-dev4980ertw/erc725.js/commit/92907b85586e94bf680324d51d48e554ae33f949))
* Compile temporary patch ([c7f8f3c](https://github.com/blaze-dev4980ertw/erc725.js/commit/c7f8f3ccd576e1acd657f7d5933295cb82c10ee1))
* Debug and repair test scripts. Implement detecting of JSON inside of Uint8Array ([66e2bb3](https://github.com/blaze-dev4980ertw/erc725.js/commit/66e2bb369eee0300a74952e5f81f9423fb6492de))
* decode any uint256 as number not string ([#289](https://github.com/blaze-dev4980ertw/erc725.js/issues/289)) ([dd484d2](https://github.com/blaze-dev4980ertw/erc725.js/commit/dd484d2b7be2385a111c08ec891601b6fbfd1d51))
* decode array indexes correctly from hex to number in `dynamicName` returned by `getSchema` ([5496efa](https://github.com/blaze-dev4980ertw/erc725.js/commit/5496efa862bac21221770e4d0e6a40a7c49e6269))
* dependencies & example ([#302](https://github.com/blaze-dev4980ertw/erc725.js/issues/302)) ([c1b8f7c](https://github.com/blaze-dev4980ertw/erc725.js/commit/c1b8f7c98f692c72b4c7ce4eed11db4c2cf47413))
* Disable codecov badge since we don't currently have it. ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* encode `uintN` with correct padding and bytes length ([edc6fc1](https://github.com/blaze-dev4980ertw/erc725.js/commit/edc6fc154751f60fbef7fa682c53e8bf9c359621))
* Encode key name should parse any number (hex or decimal) for uint type ([1dadb83](https://github.com/blaze-dev4980ertw/erc725.js/commit/1dadb8386005fdff1103099c96ce8b3e57c61634))
* Final small fixes to repair exports. ([b512dc1](https://github.com/blaze-dev4980ertw/erc725.js/commit/b512dc14691fc91501143f4a4a71cd724855b14d))
* Fix mocha to use full esm and tsx ([5db956d](https://github.com/blaze-dev4980ertw/erc725.js/commit/5db956de518c2b308a07307824d555c89e3b8b1d))
* Forgot to run lint ([302b0b5](https://github.com/blaze-dev4980ertw/erc725.js/commit/302b0b58538c18e2dbdcfb9472247d966390aa81))
* Found some more testscripts missing and unexpected schema concat (provided needs to be first.) ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Found some small lint problems ([0e2f1d4](https://github.com/blaze-dev4980ertw/erc725.js/commit/0e2f1d405629cb41a857357ff72c872428a0a8ca))
* Hmm test scripts not running ([c4de4ab](https://github.com/blaze-dev4980ertw/erc725.js/commit/c4de4ab45af5069b992da3935f8605fd4324d7a8))
* Ignore formatting in package.json inside of biome ([d721e9f](https://github.com/blaze-dev4980ertw/erc725.js/commit/d721e9f705d6a241812631dd368fe643b11b2275))
* Improve coverage a little more. ([d576e11](https://github.com/blaze-dev4980ertw/erc725.js/commit/d576e11c7b678f384da7cff8daeee173f9cd0f43))
* Improve some coverage ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* incorrect hex for `LSP8MetadataTokenURI` ([6e89f62](https://github.com/blaze-dev4980ertw/erc725.js/commit/6e89f6211824ffed14493f953e5d1028aff673cf))
* incorrect permission value for `EXECUTE_RELAY_CALL` ([70b0cee](https://github.com/blaze-dev4980ertw/erc725.js/commit/70b0cee273cfcf9c71b65fee53d9ea262842b7f8))
* incorrect value in schema for array length in `...Map` ([#310](https://github.com/blaze-dev4980ertw/erc725.js/issues/310)) ([742f290](https://github.com/blaze-dev4980ertw/erc725.js/commit/742f2901eb54c56efacc57175a9808b157ec8125))
* Make all test scripts pass, use real msw, test ethers and viem. ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Make explicitely sure that method === 0x0000000 is also ignored in isDataAuthentic ([13c26c6](https://github.com/blaze-dev4980ertw/erc725.js/commit/13c26c654d79f041f2935543e89a96a6793ec159))
* Make sure unknown verification methods or 0x00000000 doesn't cause an error within decoder. ([33858a4](https://github.com/blaze-dev4980ertw/erc725.js/commit/33858a48f9a60df37bbcd76bfbd37816b5210036))
* Minimize changes ([d8689a5](https://github.com/blaze-dev4980ertw/erc725.js/commit/d8689a5f343978675611e73b368fd84770aa5207))
* Missing commit ([e0f0d09](https://github.com/blaze-dev4980ertw/erc725.js/commit/e0f0d099dceb496468d4784ea8d097f10dd8639e))
* Missing exports patchIPFSUrlsIfApplicable and ERC725Options ([949b2fe](https://github.com/blaze-dev4980ertw/erc725.js/commit/949b2fe979d9569c7cdd9aac0fd0ebd717429241))
* Missing line ([a28c2c2](https://github.com/blaze-dev4980ertw/erc725.js/commit/a28c2c27ec0cc7f3d24de4f728567e71a0c2bafa))
* More cleanup ([4bcbc80](https://github.com/blaze-dev4980ertw/erc725.js/commit/4bcbc80a5e014b52bb74c34cf3a7ab0fd7e9b431))
* More fixes ([119c13a](https://github.com/blaze-dev4980ertw/erc725.js/commit/119c13a8b7e9de1cb6f2d493e57f6464a6a0f9ce))
* More renames _FUNCTIONS to _METHODS ([296ec14](https://github.com/blaze-dev4980ertw/erc725.js/commit/296ec14ff4844550361f17ce390cbebb7433480e))
* Move @types/jest and jest ([a3b329c](https://github.com/blaze-dev4980ertw/erc725.js/commit/a3b329cc3ac4f41b0489c1d7e1a8e62489c676e1))
* new doc redirects for trailing slash flag ([c055965](https://github.com/blaze-dev4980ertw/erc725.js/commit/c055965222a446ebfe1cea390e373fa14ef81703))
* Normalize tests and add name as a constant in the schema. Add nonDynamicName to capture resolved schema names. ([67907a8](https://github.com/blaze-dev4980ertw/erc725.js/commit/67907a86a8960b480ac93a1e0f7cf148dab67929))
* Patch full pretty printed with LF and TAB. ([0b103ad](https://github.com/blaze-dev4980ertw/erc725.js/commit/0b103ad94b2d52c4e597446c2084e732c144606d))
* prettier + redirects ([a811f73](https://github.com/blaze-dev4980ertw/erc725.js/commit/a811f73756c9040efa21d2f8ac515db682148998))
* Push a change ([66a7f3e](https://github.com/blaze-dev4980ertw/erc725.js/commit/66a7f3e943fe75b7b637ef61dbdc1c0de490db34))
* Re-do PR with minimal changes ([33b6260](https://github.com/blaze-dev4980ertw/erc725.js/commit/33b6260570fabc7f32e6e6dfd0ce36a3ba0108d7))
* Rebase and merge support for VerifiableURL ([38074b2](https://github.com/blaze-dev4980ertw/erc725.js/commit/38074b227bb33b27c75cbffc061dc761ae403f4d))
* recent NPM upgrades ([542808c](https://github.com/blaze-dev4980ertw/erc725.js/commit/542808c28c83e37ae46af24abc04c2970467325c))
* Remove .only call for testing. ([824d9ce](https://github.com/blaze-dev4980ertw/erc725.js/commit/824d9ceeae44a3027e29270ecae17456adeb1737))
* Remove console debugging. ([fcfa6e1](https://github.com/blaze-dev4980ertw/erc725.js/commit/fcfa6e1313505a6c3cf9580297306b02707b9a48))
* Remove eslint script ([8b7622d](https://github.com/blaze-dev4980ertw/erc725.js/commit/8b7622df1728b6bef00cf70b2ed03c773e51a61b))
* Remove hardcoded require ([214d53f](https://github.com/blaze-dev4980ertw/erc725.js/commit/214d53f4ce1b69b764d790ee59a188c3ab0c145b))
* Remove jest and @types/jest from package.json (not needed) ([a934a2e](https://github.com/blaze-dev4980ertw/erc725.js/commit/a934a2ec94f1fd29cde461464dd24e5ef8386b7c))
* Remove unnecessary special case for 0x00000000 ([37168f9](https://github.com/blaze-dev4980ertw/erc725.js/commit/37168f9fb5f8a3527bfff54050895ec96401fd33))
* removed ERC725JSONSchemaKeyType duplicate value ([2275be8](https://github.com/blaze-dev4980ertw/erc725.js/commit/2275be83ed3c168eb8f53a8b71832f63d50bbfb8))
* Rename JSONURLDataToEncode ([c085779](https://github.com/blaze-dev4980ertw/erc725.js/commit/c08577974b75880118c2a058b3bdf1b8455036ef))
* Repair and enhance test scripts ([2e49335](https://github.com/blaze-dev4980ertw/erc725.js/commit/2e493356d04de466035a030f97212e6ccf4f2789))
* Repair and use dynamicName and dynamicKeyParts. ([3a5a5a4](https://github.com/blaze-dev4980ertw/erc725.js/commit/3a5a5a463d482b0cbdef7c6b6fc4c4ae942d719c))
* Repair as per PR review ([8a2916b](https://github.com/blaze-dev4980ertw/erc725.js/commit/8a2916b86393e10e5fdb3c18f07d99a7038e88e7))
* Repair console.log and expand types of URLs (ar://, ipfs://, https\?://, data:) ([b76d6b3](https://github.com/blaze-dev4980ertw/erc725.js/commit/b76d6b3b5cca0553f618fc0cd692098539378b33))
* Repair data: urls from not triggering the baseURI test. ([282b363](https://github.com/blaze-dev4980ertw/erc725.js/commit/282b3637e4d4986c61b8254ee318176fb805b999))
* Repair github action test run. ([6e11564](https://github.com/blaze-dev4980ertw/erc725.js/commit/6e115647938e06a407061709536ac0a0b774ec5a))
* Repair limitation ([4706488](https://github.com/blaze-dev4980ertw/erc725.js/commit/47064880953f6345743dcb4af30d3ce9649c9a3f))
* Repair lint ([bfb6715](https://github.com/blaze-dev4980ertw/erc725.js/commit/bfb6715b2f7d58e75495e8b4cb0240fca3f6ef3c))
* Repair lint ([03c0295](https://github.com/blaze-dev4980ertw/erc725.js/commit/03c02950eb3c943449cbdf07e100585c8788650e))
* Repair mistaken hardcoded RPC URL thanks [@doubleppereira](https://github.com/doubleppereira) ([2925167](https://github.com/blaze-dev4980ertw/erc725.js/commit/29251675caeca2c19c2e59979b30bbe85a2a0276))
* Repair package-lock to be just as on main ([8ae89da](https://github.com/blaze-dev4980ertw/erc725.js/commit/8ae89da041e80fcbeed8d30ff95b4b32a84554e3))
* Repair patchIPFSUtlsIfApplication to only replace if the URL starts with ipfs:// ([b2334e7](https://github.com/blaze-dev4980ertw/erc725.js/commit/b2334e78f4d9dfbb1de6987005609341eaddb11a))
* Repair problems with IPFS, fetch and VerifiableURI ([d96f4a5](https://github.com/blaze-dev4980ertw/erc725.js/commit/d96f4a51d8305a0774db7246e821210532c19c1d))
* Repair test script to remove build dependency ([f9cd2f6](https://github.com/blaze-dev4980ertw/erc725.js/commit/f9cd2f60950cfbb48220a27c3b11360151de1dc4))
* Repair tests and 0x prefix for dynamic fields in some places. ([c17ca18](https://github.com/blaze-dev4980ertw/erc725.js/commit/c17ca18ffde90f64a8dd3d5e999b80ded8ae36b2))
* Repair to not throw errors when data is not authentica or not accessible withing getDataFromExternalSources. ([2b7ce76](https://github.com/blaze-dev4980ertw/erc725.js/commit/2b7ce76faea2a3048a8af70c89792c5664d475a0))
* Repair tuples containing numeric types uintX/intX, add Number to output data type. ([4b5703b](https://github.com/blaze-dev4980ertw/erc725.js/commit/4b5703bb3a0143527b739e71da536ca307c7f5a8))
* Repair vulnerabilities ([7d18f69](https://github.com/blaze-dev4980ertw/erc725.js/commit/7d18f69df544a4367d08f083d8dfa9b45816a67a))
* Simplify buffer to string conversion. ([83a2268](https://github.com/blaze-dev4980ertw/erc725.js/commit/83a2268e14a45ab5947cf021e5d2c5bf45fd200f))
* Simplify creation of key to detect JSON. ([cb118eb](https://github.com/blaze-dev4980ertw/erc725.js/commit/cb118eb65142545eee04e71974349f2b3b227fd5))
* Since pad defaults to dir: 'left' don't pass dir if it's left ([ceecc30](https://github.com/blaze-dev4980ertw/erc725.js/commit/ceecc306c359a407542b805e795f8040f9768dc6))
* Some cleanup, remove global-agent, some new minor upgrades ([30321bc](https://github.com/blaze-dev4980ertw/erc725.js/commit/30321bcb10ad5eb304abc256454094ae8095881a))
* spelling ([9cb4003](https://github.com/blaze-dev4980ertw/erc725.js/commit/9cb40030f85b2028888580b2558c2492b24000fc))
* Switch to biome ([8549f7c](https://github.com/blaze-dev4980ertw/erc725.js/commit/8549f7c68f588148e47519d9828f8eb673516520))
* Switch to tsup to import raw json. The new json with { type: 'json' } will cause huge problems for everyone. ([6d72d4d](https://github.com/blaze-dev4980ertw/erc725.js/commit/6d72d4decb2245f0c07c5e6c24749d1008db901c))
* update lsp6 schema ([59883d3](https://github.com/blaze-dev4980ertw/erc725.js/commit/59883d33c1d3b907681c215754f418c01911c728))
* update return type for `fetchData` ([#247](https://github.com/blaze-dev4980ertw/erc725.js/issues/247)) ([d0cf1ef](https://github.com/blaze-dev4980ertw/erc725.js/commit/d0cf1ef7a12feab9ea48a9b319bc03e9e5883b08))
* Upgrades in examples folder. ([6a1ac7e](https://github.com/blaze-dev4980ertw/erc725.js/commit/6a1ac7ea3ac2ce1bf7c9a2fd96be2669fd9862f4))
* Use a single keccak function since ethereumjs converts it to a Buffer no matter what. ([4f25526](https://github.com/blaze-dev4980ertw/erc725.js/commit/4f2552625ce359babb5ca415aa4b2fa973ceffe9))
* valueContent from `bytes32` -&gt; `Bytes32` for `LSP8ReferenceContract` ([085e1ff](https://github.com/blaze-dev4980ertw/erc725.js/commit/085e1ff5a1b5449ee607c66513a47405a9eb2fbe))
* variable naming ([0480599](https://github.com/blaze-dev4980ertw/erc725.js/commit/0480599dfca2a896f38c33b387b67786d7dd5fe9))
* Work on making extension tests pass, they are more extensive ([b8018f7](https://github.com/blaze-dev4980ertw/erc725.js/commit/b8018f7c4a67c9dba9c079d389785eed50a89f48))
* wrong web3 import ([8f52f92](https://github.com/blaze-dev4980ertw/erc725.js/commit/8f52f92ea79d25737886df85d79bb54e26d0e452))


### Miscellaneous

* add deprecation notice on load ([963f98b](https://github.com/blaze-dev4980ertw/erc725.js/commit/963f98bf966e5d6170ccc00da56ab6991d084f90))
* add error handling for edge cases ([0c78eed](https://github.com/blaze-dev4980ertw/erc725.js/commit/0c78eed24fe47e599dae9bdc64c00131355ca5d0))
* add function natspec ([8a9a524](https://github.com/blaze-dev4980ertw/erc725.js/commit/8a9a524845a947698b82cd081bc59e949a63edce))
* add more deprecation warnings ([657722d](https://github.com/blaze-dev4980ertw/erc725.js/commit/657722d2496f138489ee419ff953427d62560559))
* apply prettier ([ed3dbc0](https://github.com/blaze-dev4980ertw/erc725.js/commit/ed3dbc01668ed0d987df9cd20dca5f315d28849a))
* **deps-dev:** bump @babel/traverse from 7.20.13 to 7.23.2 ([9f2cf88](https://github.com/blaze-dev4980ertw/erc725.js/commit/9f2cf88a7b6a7fc5b50dd488f553731b1a4fa290))
* **deps-dev:** bump semver from 5.7.1 to 5.7.2 ([#345](https://github.com/blaze-dev4980ertw/erc725.js/issues/345)) ([2126b31](https://github.com/blaze-dev4980ertw/erc725.js/commit/2126b31acd3c0aea040ad8516dda82a3d988c07f))
* **deps-dev:** bump word-wrap from 1.2.3 to 1.2.4 ([737b454](https://github.com/blaze-dev4980ertw/erc725.js/commit/737b454406152ff7c5c13ec55d990b69ded42ace))
* **deps:** bump cookiejar from 2.1.3 to 2.1.4 ([#263](https://github.com/blaze-dev4980ertw/erc725.js/issues/263)) ([15d3487](https://github.com/blaze-dev4980ertw/erc725.js/commit/15d34870817e11237211218e3533aecb1cd6de01))
* **deps:** bump decode-uri-component from 0.2.0 to 0.2.2 ([#257](https://github.com/blaze-dev4980ertw/erc725.js/issues/257)) ([663725b](https://github.com/blaze-dev4980ertw/erc725.js/commit/663725bd2abb9cd67689621d18c7cb2f16915d26))
* **deps:** bump decode-uri-component from 0.2.0 to 0.2.2 in /examples ([#258](https://github.com/blaze-dev4980ertw/erc725.js/issues/258)) ([a554df5](https://github.com/blaze-dev4980ertw/erc725.js/commit/a554df52ed3661581ecbbc64f9083d998e8501a3))
* **deps:** bump got and web3 in /examples ([#228](https://github.com/blaze-dev4980ertw/erc725.js/issues/228)) ([984185b](https://github.com/blaze-dev4980ertw/erc725.js/commit/984185b21bf87cbc616a87e2ac36ed86698f2f70))
* **deps:** bump http-cache-semantics from 4.1.0 to 4.1.1 ([#270](https://github.com/blaze-dev4980ertw/erc725.js/issues/270)) ([0c9bbb8](https://github.com/blaze-dev4980ertw/erc725.js/commit/0c9bbb85e4ccbeb17ce1336876bc08e22110c1d6))
* **deps:** bump http-cache-semantics from 4.1.0 to 4.1.1 in /examples ([#269](https://github.com/blaze-dev4980ertw/erc725.js/issues/269)) ([6ebb65e](https://github.com/blaze-dev4980ertw/erc725.js/commit/6ebb65e53bf87ec299b54dc0424da912e5a095c9))
* **deps:** bump json-schema from 0.2.3 to 0.4.0 in /examples ([#227](https://github.com/blaze-dev4980ertw/erc725.js/issues/227)) ([d1d8787](https://github.com/blaze-dev4980ertw/erc725.js/commit/d1d8787ef3304dd66c6a2ccdd1c0f114e4c721c1))
* **deps:** bump json5 from 1.0.1 to 1.0.2 ([#259](https://github.com/blaze-dev4980ertw/erc725.js/issues/259)) ([0edcacc](https://github.com/blaze-dev4980ertw/erc725.js/commit/0edcacc0d29d5299b6b7348c96e47e565841ce93))
* **deps:** bump minimatch from 3.0.4 to 3.1.2 ([#265](https://github.com/blaze-dev4980ertw/erc725.js/issues/265)) ([0279e35](https://github.com/blaze-dev4980ertw/erc725.js/commit/0279e350fa0f8385e4b22a332d59ccd59ecd0297))
* **deps:** bump shell-quote from 1.7.2 to 1.7.3 ([#195](https://github.com/blaze-dev4980ertw/erc725.js/issues/195)) ([81caff1](https://github.com/blaze-dev4980ertw/erc725.js/commit/81caff1b3c401ddd35e5854eb4efb9927a3553d9))
* **deps:** bump tar and web3 in /examples ([8d4acdb](https://github.com/blaze-dev4980ertw/erc725.js/commit/8d4acdbd2bedaa9f0b9844b50e299ffed6bcc13c))
* **deps:** bump tough-cookie and web3 in /examples ([dcd32d3](https://github.com/blaze-dev4980ertw/erc725.js/commit/dcd32d376ee8893cd46a47b9302dc912f4959f1a))
* **deps:** bump web3-utils from 4.2.0 to 4.3.0 in /examples ([049ce80](https://github.com/blaze-dev4980ertw/erc725.js/commit/049ce804ee1f016db86ddfda011bd30fb72a5b2c))
* **deps:** bump ws from 8.16.0 to 8.18.0 in /examples ([c8cda52](https://github.com/blaze-dev4980ertw/erc725.js/commit/c8cda527cb08f9ff65c428b2eb0578d96495d662))
* fix biome linting errors ([455287b](https://github.com/blaze-dev4980ertw/erc725.js/commit/455287b2dedf5cd580100ef23a6b6978911d1aae))
* fix linter and remove accidentally commited file ([cd29a8e](https://github.com/blaze-dev4980ertw/erc725.js/commit/cd29a8ecf14e63ba009ff02e326e4698da429a89))
* fix linter errors ([93ba964](https://github.com/blaze-dev4980ertw/erc725.js/commit/93ba9641876c6cf7fd221317e0c8a4ab089973cb))
* fix linter errors ([1b240d2](https://github.com/blaze-dev4980ertw/erc725.js/commit/1b240d22f4fc3076e65d90d70e22808f87910b39))
* fix package-json merge conflict ([76b3750](https://github.com/blaze-dev4980ertw/erc725.js/commit/76b3750732661d0454db2cd73f1a7044885456bd))
* fix PR comment ([984de91](https://github.com/blaze-dev4980ertw/erc725.js/commit/984de9160638221e5a66864ad74dfb54de47ae57))
* group together permissions functions in the ERC725 class ([4f2f35a](https://github.com/blaze-dev4980ertw/erc725.js/commit/4f2f35a8be0e1f68517c6c7efef4ff6212a22563))
* **main:** release 0.19.0 ([7bec84b](https://github.com/blaze-dev4980ertw/erc725.js/commit/7bec84b2b2d0762fadbfdc8b014b48e42aafc52c))
* **main:** release 0.20.0 ([8ad5c3e](https://github.com/blaze-dev4980ertw/erc725.js/commit/8ad5c3e7f82437ca08e0c912f4129207d5e07c64))
* **main:** release 0.20.1 ([14d1a6d](https://github.com/blaze-dev4980ertw/erc725.js/commit/14d1a6d6257c0af652f5494468fac119a68c4af5))
* **main:** release 0.21.0 ([4fcced8](https://github.com/blaze-dev4980ertw/erc725.js/commit/4fcced83a5301dd049a7dba94974d4476d292b25))
* **main:** release 0.21.1 ([cd7b1aa](https://github.com/blaze-dev4980ertw/erc725.js/commit/cd7b1aa4aa9598df386a934c7b6a54bfe15ea545))
* **main:** release 0.21.2 ([3204c18](https://github.com/blaze-dev4980ertw/erc725.js/commit/3204c18af0fdb34662964375b3d949c6ce34b712))
* **main:** release 0.21.3 ([1e865a3](https://github.com/blaze-dev4980ertw/erc725.js/commit/1e865a3c9eac6d8787d2db0f2367e6af21146af7))
* **main:** release 0.22.0 ([1f27ac6](https://github.com/blaze-dev4980ertw/erc725.js/commit/1f27ac6956027c3f9d2ffe3fdea2a5a443b6194c))
* **main:** release 0.23.0 ([447a022](https://github.com/blaze-dev4980ertw/erc725.js/commit/447a022841f7f99eeddcee0e43f38f56e31becb6))
* **main:** release 0.23.1 ([5258384](https://github.com/blaze-dev4980ertw/erc725.js/commit/5258384a2c1a8ee4a04efa2902b077f979dcef36))
* **main:** release 0.24.0 ([537a413](https://github.com/blaze-dev4980ertw/erc725.js/commit/537a4137ed57cdb6f52d6b4cb6e0de05f33130a8))
* **main:** release 0.24.1 ([17230f0](https://github.com/blaze-dev4980ertw/erc725.js/commit/17230f04699784a24334515f3b175dedeec56d4f))
* **main:** release 0.24.2 ([0e8d8f0](https://github.com/blaze-dev4980ertw/erc725.js/commit/0e8d8f0a8538202c6a556233a62ecd0891a9d94f))
* **main:** release 0.25.0 ([dbc011a](https://github.com/blaze-dev4980ertw/erc725.js/commit/dbc011adb009b23e31045cad67d42e22d033c7a3))
* **main:** release 0.25.0 ([740c3ce](https://github.com/blaze-dev4980ertw/erc725.js/commit/740c3ce99f4e1c3f3b5dbc15215d6c473df400ab))
* **main:** release 0.25.0 ([7e51798](https://github.com/blaze-dev4980ertw/erc725.js/commit/7e517985cbd012433c7d3f76ac97c74155d843fc))
* **main:** release 0.26.0 ([2d5d58d](https://github.com/blaze-dev4980ertw/erc725.js/commit/2d5d58de63f4c0d30ec93ceb4a54eeb4a366ea35))
* **main:** release 0.26.0 ([2c41a4a](https://github.com/blaze-dev4980ertw/erc725.js/commit/2c41a4aaf85b9ebbbd09dc85c057ea3688dd68a7))
* **main:** release 0.27.0 ([8327fc6](https://github.com/blaze-dev4980ertw/erc725.js/commit/8327fc6fe0ecac534a66792a0004f8f7b1931fb2))
* **main:** release 0.27.1 ([ed61103](https://github.com/blaze-dev4980ertw/erc725.js/commit/ed61103ebf7262b09579906683ce552474dfaaad))
* **main:** release 0.27.2 ([ad7a400](https://github.com/blaze-dev4980ertw/erc725.js/commit/ad7a400b731d3f3a5feffe7a5ee178e74f96e09b))
* **main:** release 0.27.3 ([43b2c0c](https://github.com/blaze-dev4980ertw/erc725.js/commit/43b2c0cea96e3f848f83f538c76e33b1965ed54a))
* **main:** release 0.28.0 ([77f89d4](https://github.com/blaze-dev4980ertw/erc725.js/commit/77f89d4d0dcfb50845f6e06b41f6f83c4f8f5a95))
* **main:** release 0.28.1 ([30c6d40](https://github.com/blaze-dev4980ertw/erc725.js/commit/30c6d4077e3e3a9afb68d663f9a1193dfa3a0bf1))
* **main:** release 0.28.2 ([342100e](https://github.com/blaze-dev4980ertw/erc725.js/commit/342100e31a4d2f43e122ce23f568770ab79c6fbe))
* missing - rename ERC725 to ERC725_v2 ([a3a2c2b](https://github.com/blaze-dev4980ertw/erc725.js/commit/a3a2c2b9a254983c14623a44bb88ca46811bf6a1))
* put correct latest version in `package.json` ([f89a8c8](https://github.com/blaze-dev4980ertw/erc725.js/commit/f89a8c826bfc4a8b67d8b7cec79c829be2c81a0a))
* release 0.21.3 ([#361](https://github.com/blaze-dev4980ertw/erc725.js/issues/361)) ([d12152d](https://github.com/blaze-dev4980ertw/erc725.js/commit/d12152d6f2c3c57e5cc681993bc8adb6375832ed))
* release 0.25.0 ([1b31d68](https://github.com/blaze-dev4980ertw/erc725.js/commit/1b31d684368b83fa0b31645dc6f789b8e10468f8))
* release 0.25.0 ([938b4aa](https://github.com/blaze-dev4980ertw/erc725.js/commit/938b4aa5c01e7791257ae910c85b02cedaf936ec))
* release 0.25.1 ([12013f4](https://github.com/blaze-dev4980ertw/erc725.js/commit/12013f4fc1780d6af784824e854c883c133c1ab2))
* release 0.26.0 ([55e3087](https://github.com/blaze-dev4980ertw/erc725.js/commit/55e30871f53e1d18d46940f42329fd461ecf73ac))
* **release:** 0.15.0 ([#225](https://github.com/blaze-dev4980ertw/erc725.js/issues/225)) ([f831f19](https://github.com/blaze-dev4980ertw/erc725.js/commit/f831f196e115489e8a18bb91d07155394e6d45d1))
* **release:** 0.16.0 ([#249](https://github.com/blaze-dev4980ertw/erc725.js/issues/249)) ([081bb38](https://github.com/blaze-dev4980ertw/erc725.js/commit/081bb381001610d97ee491d285d3965ba1b19116))
* **release:** 0.17.0 ([e4ce2e9](https://github.com/blaze-dev4980ertw/erc725.js/commit/e4ce2e9d2294c3adeea0ee957961db655be965a3))
* **release:** 0.17.1 ([d7fe4cb](https://github.com/blaze-dev4980ertw/erc725.js/commit/d7fe4cbffc680a95dbe57df6d36b230688f3b2d8))
* **release:** 0.17.2 ([6b6ee6a](https://github.com/blaze-dev4980ertw/erc725.js/commit/6b6ee6a9415bb54910c1d78ea047a72a6f3abe07))
* **release:** 0.18.0 ([d4bff16](https://github.com/blaze-dev4980ertw/erc725.js/commit/d4bff162baa8aaf1c04e5b5b32f2d4aa70b75b0e))
* remove `.only` ([51c2d84](https://github.com/blaze-dev4980ertw/erc725.js/commit/51c2d8411dda40dee364e820ee87f2710f702c5d))
* remove `.only` and `console.log` ([b70206a](https://github.com/blaze-dev4980ertw/erc725.js/commit/b70206a572d9e3a6176ab6eb3ab136a68fb0a856))
* rename by version instead of feature ([5c4c09e](https://github.com/blaze-dev4980ertw/erc725.js/commit/5c4c09eb4b9a3456f70613e0a0e2d7534291b649))
* replace incorrect reference `LSP3IssuedAssets[]` -&gt; `LSP12IssuedAssets[]` ([97a8e4d](https://github.com/blaze-dev4980ertw/erc725.js/commit/97a8e4d743c2b248e6112df2662fc36e748ae4db))
* replace incorrect valueType and valueContent in tests ([48532be](https://github.com/blaze-dev4980ertw/erc725.js/commit/48532be9d6b7419c505ebbd11ef2be53e56ccfd8))
* replace JSONURL to VerifiableURI in schemas ([3dbb5d6](https://github.com/blaze-dev4980ertw/erc725.js/commit/3dbb5d68b97439c0f12f4fda28fb43e661629836))
* resolve linter ([101c846](https://github.com/blaze-dev4980ertw/erc725.js/commit/101c84670b1ac76a44b25e0d9f42d1a31cf95bed))
* run tests on node 18 and 20 ([5f586b5](https://github.com/blaze-dev4980ertw/erc725.js/commit/5f586b5824f8f484b83b8af24f0ed9f6d77ca19d))
* update dependencies ([#271](https://github.com/blaze-dev4980ertw/erc725.js/issues/271)) ([ed2586c](https://github.com/blaze-dev4980ertw/erc725.js/commit/ed2586ceedeb987c929622e27e420bd3755e616f))
* Update permission name from `CHANGEPERMISSIONS` to `EDITPERMISSIONS` ([de2d811](https://github.com/blaze-dev4980ertw/erc725.js/commit/de2d811221e34764387a9f54258abda86b1861e1))
* update schemas with latest LSP8 specs ([#366](https://github.com/blaze-dev4980ertw/erc725.js/issues/366)) ([928c9c0](https://github.com/blaze-dev4980ertw/erc725.js/commit/928c9c08c33d413c3aedebc3de97928e061bf3b5))
* update web3 to v1.10.0 and prettier to v3 ([#301](https://github.com/blaze-dev4980ertw/erc725.js/issues/301)) ([6319a30](https://github.com/blaze-dev4980ertw/erc725.js/commit/6319a30395e9407eabdd3d76edd3893c3d620b7e))
* use web3-utils instead of bignumber.js ([#304](https://github.com/blaze-dev4980ertw/erc725.js/issues/304)) ([cbd4c41](https://github.com/blaze-dev4980ertw/erc725.js/commit/cbd4c41d613d31b2b7a8ff4a5a171238e0c147df))
* **wip:** improve documentation structure of _erc725.js_ ([b9176ae](https://github.com/blaze-dev4980ertw/erc725.js/commit/b9176ae6862e2bcd6853ef5e17448711ae9de979))

## [0.28.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.28.1...v0.28.2) (2025-10-01)


### Bug Fixes

* broken link in README.md ([36c58fa](https://github.com/ERC725Alliance/erc725.js/commit/36c58fab23118a26e75aafed8823b5aedfdccfef))
* decode array indexes correctly from hex to number in `dynamicName` returned by `getSchema` ([ee694bd](https://github.com/ERC725Alliance/erc725.js/commit/ee694bdb03e0b474ebb02030736d918bf182fc57))
* Fix mocha to use full esm and tsx ([aba90a4](https://github.com/ERC725Alliance/erc725.js/commit/aba90a45a313bf686a9bb69e8f3cc41227bbe2bd))
* Missing exports patchIPFSUrlsIfApplicable and ERC725Options ([f85039e](https://github.com/ERC725Alliance/erc725.js/commit/f85039eb67b0621c74ea0cab54426b8a6f6bea64))
* new doc redirects for trailing slash flag ([35940ad](https://github.com/ERC725Alliance/erc725.js/commit/35940ad8250205d4b0287dea1f2ffa9cdf65e932))
* prettier + redirects ([ffcd874](https://github.com/ERC725Alliance/erc725.js/commit/ffcd8743fc2692680fdc68763e72011f15f611cc))
* Repair lint ([08be2cf](https://github.com/ERC725Alliance/erc725.js/commit/08be2cfccdc22242824565e8b94b66608600aa60))
* Repair lint ([b4e002f](https://github.com/ERC725Alliance/erc725.js/commit/b4e002f99e573d04db99578c7c9a659253ad56b1))
* spelling ([5a89f78](https://github.com/ERC725Alliance/erc725.js/commit/5a89f78afc858b205aa6d2b49950cf60cc5b310d))
* Switch to tsup to import raw json. The new json with { type: 'json' } will cause huge problems for everyone. ([452ecf7](https://github.com/ERC725Alliance/erc725.js/commit/452ecf769cb249743295fb888b3d9585f4cfe0d6))

## [0.28.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.28.0...v0.28.1) (2025-05-26)


### Bug Fixes

* Final small fixes to repair exports. ([4083269](https://github.com/ERC725Alliance/erc725.js/commit/4083269f856df7d4d23074c19fbd27af88d82d02))
* Forgot to run lint ([690cf4d](https://github.com/ERC725Alliance/erc725.js/commit/690cf4d6ac775ab8d50f41d6dbd52a9d0e7dd605))
* Hmm test scripts not running ([901dc28](https://github.com/ERC725Alliance/erc725.js/commit/901dc2845212dc5b1d134cd4493f91b471cbd22d))
* Improve coverage a little more. ([81320c8](https://github.com/ERC725Alliance/erc725.js/commit/81320c887bc3598c4d16ce860d662e1cf7ef02e3))
* Repair github action test run. ([c913b78](https://github.com/ERC725Alliance/erc725.js/commit/c913b785b4884c41b8dbe769c05b54b00b975241))
* Upgrades in examples folder. ([39f6cec](https://github.com/ERC725Alliance/erc725.js/commit/39f6cecf6e8acd6c7e3478698003ee5c01fa7f0d))
* Work on making extension tests pass, they are more extensive ([a1d9eda](https://github.com/ERC725Alliance/erc725.js/commit/a1d9eda0e29d5cbfff9714c4a6a99743efc3e11d))

## [0.28.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.27.3...v0.28.0) (2025-05-13)


### Features

* Upgrade to viem and bigint. ([6a964ac](https://github.com/ERC725Alliance/erc725.js/commit/6a964acb20d2a655d95ac7737f0e708f5294f217))


### Bug Fixes

* Cleanup Hash typedef. ([0a4ec97](https://github.com/ERC725Alliance/erc725.js/commit/0a4ec97caaf21873ea1f62bfa655fd816381e027))
* Cleanup to use size, slice and concat instead of messing around with chars. ([a17a45f](https://github.com/ERC725Alliance/erc725.js/commit/a17a45f1317b2f6c08819b31b821d9d4bbece88d))
* More cleanup ([5d19c18](https://github.com/ERC725Alliance/erc725.js/commit/5d19c18f9d80a3a2a2b0b6455414d45ef91d904c))
* recent NPM upgrades ([e8300c1](https://github.com/ERC725Alliance/erc725.js/commit/e8300c189c7c395b23191a6e7512897fce1ac64d))
* Repair mistaken hardcoded RPC URL thanks [@doubleppereira](https://github.com/doubleppereira) ([5b370d8](https://github.com/ERC725Alliance/erc725.js/commit/5b370d8866400b6cf80dea40da7fbdbac8560d01))
* Since pad defaults to dir: 'left' don't pass dir if it's left ([adc487a](https://github.com/ERC725Alliance/erc725.js/commit/adc487ad3483ba81321146fcffad0dfc445553d5))

## [0.27.3](https://github.com/ERC725Alliance/erc725.js/compare/v0.27.2...v0.27.3) (2025-05-13)


### Bug Fixes

* [CompactBytesArray] type of arrays only work at the end of a tuple ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Add array support inside of tuples ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Add test case to cover https://github.com/ERC725Alliance/erc725.js/issues/499 ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Add testing using legacy RPC provider supporting send(payload, callback) in addition to supporting async send(payload). We don't currently use async send(method, params) at all. ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Allow external spec for fetch/convert ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Apply suggestions from review ([6847ac6](https://github.com/ERC725Alliance/erc725.js/commit/6847ac6042f7330d2ac14d6dea270fac9eb8575f))
* Capture final coverage for the last commit ([79b89a4](https://github.com/ERC725Alliance/erc725.js/commit/79b89a4c57e8c3e106ee407c850bbf158898044f))
* Change to version 20 and 22 of node. ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Cleanup old eslint and mov msw to be properly in devDeps. Also do some upgrades and npm audit checks. ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Disable codecov badge since we don't currently have it. ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Found some more testscripts missing and unexpected schema concat (provided needs to be first.) ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Improve some coverage ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Make all test scripts pass, use real msw, test ethers and viem. ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))
* Remove jest and @types/jest from package.json (not needed) ([e1426d8](https://github.com/ERC725Alliance/erc725.js/commit/e1426d8755805723e57052607926e3d336149fd0))
* Repair test script to remove build dependency ([b21997b](https://github.com/ERC725Alliance/erc725.js/commit/b21997be2bd07714ca208bbe40cf580028078124))
* Repair vulnerabilities ([e2b7415](https://github.com/ERC725Alliance/erc725.js/commit/e2b74153603cc9d01f94b27ed358590f088b86a1))

## [0.27.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.27.1...v0.27.2) (2024-10-23)


### Bug Fixes

* allow `number` in types for `dynamicKeyParts` ([225a0b4](https://github.com/ERC725Alliance/erc725.js/commit/225a0b47035d301098dc24d510d599216257593c))
* Compile temporary patch ([f5402b8](https://github.com/ERC725Alliance/erc725.js/commit/f5402b854f0b23de2867a172f1e21e56bba44070))
* Make explicitely sure that method === 0x0000000 is also ignored in isDataAuthentic ([a39b965](https://github.com/ERC725Alliance/erc725.js/commit/a39b965bea3bfb402cad0be7cdab2accc2ce521c))
* Repair patchIPFSUtlsIfApplication to only replace if the URL starts with ipfs:// ([27da039](https://github.com/ERC725Alliance/erc725.js/commit/27da039ca7055875e7bea5b129987f1da5b90376))

## [0.27.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.27.0...v0.27.1) (2024-07-12)


### Bug Fixes

* Normalize tests and add name as a constant in the schema. Add nonDynamicName to capture resolved schema names. ([95dabb2](https://github.com/ERC725Alliance/erc725.js/commit/95dabb22c3958b94014eed2b460a5e2dcce4684d))
* Repair and use dynamicName and dynamicKeyParts. ([2874516](https://github.com/ERC725Alliance/erc725.js/commit/2874516343fee7259367f84f19f071081be5f61f))
* Repair limitation ([b0ffa5b](https://github.com/ERC725Alliance/erc725.js/commit/b0ffa5b1051015268c552b53b4334e0795295e1d))
* Repair tests and 0x prefix for dynamic fields in some places. ([cef4e15](https://github.com/ERC725Alliance/erc725.js/commit/cef4e15587cb9dbc993606098851698fc77cd6b8))
* Some cleanup, remove global-agent, some new minor upgrades ([239c98c](https://github.com/ERC725Alliance/erc725.js/commit/239c98c35233ad1188b74e971d9b5f993273b092))

## [0.27.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.26.0...v0.27.0) (2024-05-29)


### Features

* allow to pass `number` directly in array when encoding tuples ([f6b4a9d](https://github.com/ERC725Alliance/erc725.js/commit/f6b4a9df803f1c63d53067ca3b67604219502cda))
* export `mapPermission` function and don't make it throw an error ([08e72d6](https://github.com/ERC725Alliance/erc725.js/commit/08e72d61f37d8e3d8b70b5b0bf7cb355687f3546))
* export function to get verification method ([f426a31](https://github.com/ERC725Alliance/erc725.js/commit/f426a31239f708775e5ab2829ccd0e206da43988))
* export method `isDataAuthentic` as static, single method or member of class ([0c7ba98](https://github.com/ERC725Alliance/erc725.js/commit/0c7ba987540e0684e803ca8d722aa4b0b5d04fde))
* return `dynamicKeyName` and `dynamicKeyPart` for `getSchema` with Array ([8b86092](https://github.com/ERC725Alliance/erc725.js/commit/8b860926f6a8e5a733c3d01321bf888a19b79f12))


### Bug Fixes

* allow to decode `0x` as `0` for keyType `Array` ([fde9f5d](https://github.com/ERC725Alliance/erc725.js/commit/fde9f5da07dfe87f1459266515b58bca58eacbcd))

## [0.26.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.25.0...v0.26.0) (2024-05-14)

### Features

- add `dynamicPart` in schema returned by `getSchema` ([12d34d2](https://github.com/ERC725Alliance/erc725.js/commit/12d34d2d8a80656ae9b4efeb1ec72bcf2426b6e5))
- add support for `bytesN` valueType from 1 to 32 ([1db6f2f](https://github.com/ERC725Alliance/erc725.js/commit/1db6f2faebaccdcc39455b4a3dbae05c6416271a))
- allow to use `decodeData` to decode Array length only ([5ddb12d](https://github.com/ERC725Alliance/erc725.js/commit/5ddb12d43ce399e166e159be9faf364f9647c705))
- export `getSchema` as a standalone function outside of class instance ([8558c71](https://github.com/ERC725Alliance/erc725.js/commit/8558c71b0cc077636db64506fc8407a8bc179c13))
- include also `dynamicKeyPart` in the schema return by `getSchema` ([30dda33](https://github.com/ERC725Alliance/erc725.js/commit/30dda3398d35a019b97790524834f12489607f2b))

### Bug Fixes

- encode `uintN` with correct padding and bytes length ([f8dc5ae](https://github.com/ERC725Alliance/erc725.js/commit/f8dc5ae9651ce953b2ff9808dfb3671126adace0))
- Ignore formatting in package.json inside of biome ([33a80dd](https://github.com/ERC725Alliance/erc725.js/commit/33a80dd5368028cb55ab68ea940c176790595806))
- valueContent from `bytes32` -&gt; `Bytes32` for `LSP8ReferenceContract` ([dffc421](https://github.com/ERC725Alliance/erc725.js/commit/dffc421bea06c659d30f47ecead0be1385072248))

## [0.25.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.24.2...v0.25.0) (2024-04-18)

### Features

- export methods for encoding/decoding dataSourceWithHash and valueContent ([b1e0ed9](https://github.com/ERC725Alliance/erc725.js/commit/b1e0ed98718acce90f1db6917728394ab8aeb4fa))

## [0.24.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.24.1...v0.24.2) (2024-04-11)

### Bug Fixes

- Apply suggestions. ([e9c3d81](https://github.com/ERC725Alliance/erc725.js/commit/e9c3d81875ef2861791753c1285defc096ddbdac))
- Minimize changes ([cc31b5f](https://github.com/ERC725Alliance/erc725.js/commit/cc31b5f8b185743a5e783a04a7a8b4b158268fda))
- Repair data: urls from not triggering the baseURI test. ([c26ab3e](https://github.com/ERC725Alliance/erc725.js/commit/c26ab3e51b1f027044df467ab4e2f0c6a00dff5d))

## [0.24.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.24.0...v0.24.1) (2024-04-03)

### Bug Fixes

- Add missing exports due to merge conflict. ([2e14cd5](https://github.com/ERC725Alliance/erc725.js/commit/2e14cd5b4a5a1f51222c1056bd4220be2a09a02d))

## [0.24.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.23.1...v0.24.0) (2024-04-02)

### Features

- add dynamic array encoding ([f0f495c](https://github.com/ERC725Alliance/erc725.js/commit/f0f495c69e8b4768468437cad24f1b77d53a379f))
- replace dynamic part with hex value when parsing schemas for `Mapping` keys ([a9fdb4d](https://github.com/ERC725Alliance/erc725.js/commit/a9fdb4daa69e2aac38aca2393f94e8fe83113656))

### Bug Fixes

- Patch full pretty printed with LF and TAB. ([315fa54](https://github.com/ERC725Alliance/erc725.js/commit/315fa547ab8f2d25db4f771d818afeec0d324bdf))

## [0.23.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.23.0...v0.23.1) (2024-02-23)

### Bug Fixes

- Add check for pretty printed and non-pretty printed versions of JSON ([aa68bf1](https://github.com/ERC725Alliance/erc725.js/commit/aa68bf132d2e4793b4da784c30ae8f306560da8c))
- Missing line ([d13be00](https://github.com/ERC725Alliance/erc725.js/commit/d13be00ba77be924f914cba1283e9c37250ec9bd))
- Re-do PR with minimal changes ([17458d6](https://github.com/ERC725Alliance/erc725.js/commit/17458d623f214f026307184357bcf7ff75fad7ed))
- Repair package-lock to be just as on main ([e793246](https://github.com/ERC725Alliance/erc725.js/commit/e793246e7e09bd80628f19499a5218ce70df8401))

## [0.23.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.22.0...v0.23.0) (2024-01-22)

### Features

- add permission related to 4337 ([e7fd19b](https://github.com/ERC725Alliance/erc725.js/commit/e7fd19bc27aa89fae410b9633ef5ccdf13f33f0e))
- allow to load typed schemas from `schemas/` folder ([c54a370](https://github.com/ERC725Alliance/erc725.js/commit/c54a370c1e4f8d71ba6bb7e62122b89069f521e6))

### Bug Fixes

- Add workaround to read (bytes4,URI), repair none vs unknown signature. ([204409d](https://github.com/ERC725Alliance/erc725.js/commit/204409df544825041a586865cfb6bb124288e48f))
- Additional PR repair ([2a18f2b](https://github.com/ERC725Alliance/erc725.js/commit/2a18f2bf1a24547e71cad6953f5144761aa2cc9a))
- BodyInit should be just string or buffer and not already Uint8Array ([08e0177](https://github.com/ERC725Alliance/erc725.js/commit/08e017778fa42ade5386b8d9e85255225a7f3195))
- Cleanup ([038d975](https://github.com/ERC725Alliance/erc725.js/commit/038d97584075c89f93f51227666074cf11973a29))
- Cleanup a bit with comments. ([3d6a5a6](https://github.com/ERC725Alliance/erc725.js/commit/3d6a5a65db5049b678d0d54149e9b11ea2479999))
- Cleanup and handle situation where one of many keys fails. Return null. ([cdf4583](https://github.com/ERC725Alliance/erc725.js/commit/cdf4583c159d8c8e52a832bfe5af6b650d8945fa))
- Cleanup error handler inside of getDataFromExternalSources ([fde2e0f](https://github.com/ERC725Alliance/erc725.js/commit/fde2e0f41df3ecee90a4dfd8248dd9c2a7a72965))
- Debug and repair test scripts. Implement detecting of JSON inside of Uint8Array ([74c0526](https://github.com/ERC725Alliance/erc725.js/commit/74c0526e3f544400ced78f02ff4fed64bd048bfa))
- Missing commit ([a3dd604](https://github.com/ERC725Alliance/erc725.js/commit/a3dd604964c9c9221ff421fe668faa8fd363101a))
- More fixes ([620b606](https://github.com/ERC725Alliance/erc725.js/commit/620b60632e50ca59abedae9935f8b75d188278e0))
- Remove .only call for testing. ([d5ef3c9](https://github.com/ERC725Alliance/erc725.js/commit/d5ef3c9965e2c5ad343f88a9c30a6281e9fa169b))
- Remove console debugging. ([e349d57](https://github.com/ERC725Alliance/erc725.js/commit/e349d5715c7779c1eeb8d6e08c3ae3bf17eedd9e))
- Remove unnecessary special case for 0x00000000 ([cd6152a](https://github.com/ERC725Alliance/erc725.js/commit/cd6152a88ca7a1c98184799b6fdc6982ff8a1cd6))
- Repair and enhance test scripts ([224eb9e](https://github.com/ERC725Alliance/erc725.js/commit/224eb9ecb1b16f373f2ad17ee9d3efab08dda53b))
- Repair as per PR review ([0a52452](https://github.com/ERC725Alliance/erc725.js/commit/0a5245230455324e9911e4e14992c50e6f645ba2))
- Repair console.log and expand types of URLs (ar://, ipfs://, https\?://, data:) ([5c8f228](https://github.com/ERC725Alliance/erc725.js/commit/5c8f2285d2d23c59ef9707a54e419b55d25e4136))
- Repair problems with IPFS, fetch and VerifiableURI ([44834b8](https://github.com/ERC725Alliance/erc725.js/commit/44834b8ed517e869ad99920b2853e30213a8d7b5))
- Repair to not throw errors when data is not authentica or not accessible withing getDataFromExternalSources. ([25756d0](https://github.com/ERC725Alliance/erc725.js/commit/25756d09cecfec5d13d6e4fb6ed842c4e3d77734))
- Repair tuples containing numeric types uintX/intX, add Number to output data type. ([01cceea](https://github.com/ERC725Alliance/erc725.js/commit/01cceeac03f719df6eb8be8c238aca4483e7a3e8))
- Simplify buffer to string conversion. ([0bd1349](https://github.com/ERC725Alliance/erc725.js/commit/0bd1349f863283cf16cc6808bef48990ec118361))
- Simplify creation of key to detect JSON. ([df2580d](https://github.com/ERC725Alliance/erc725.js/commit/df2580d9434dc386480f7eec2cd6e94a5b4ca7c1))
- Use a single keccak function since ethereumjs converts it to a Buffer no matter what. ([cdc6c0a](https://github.com/ERC725Alliance/erc725.js/commit/cdc6c0a0f749209352d620db6d60865a276e072c))

## [0.22.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.21.3...v0.22.0) (2023-12-15)

### ⚠ BREAKING CHANGES

- update new LSP7/8 interface IDs ([#367](https://github.com/ERC725Alliance/erc725.js/issues/367))
- `JSONURL` and `AssetURL` are now deprecated and have been replaced by `VerifiableURI`. The decoding is backward compatible but if you try to encode `JSONURL` and `AssetURL` value, they will be encoded as [`VerifiableURI`](https://github.com/lukso-network/LIPs/blob/main/LSPs/LSP-2-ERC725YJSONSchema.md#verifiableuri). ([9aa87e5](https://github.com/ERC725Alliance/erc725.js/commit/9aa87e5ccc0fb1caac1f3291387370b3a980324b))

### Bug Fixes

- Rename JSONURLDataToEncode ([808f1b3](https://github.com/ERC725Alliance/erc725.js/commit/808f1b362bd2275424cf93ac6333049cde90216e))

## [0.21.3](https://github.com/ERC725Alliance/erc725.js/compare/v0.21.2...v0.21.3) (2023-11-29)

### Features

- add `encode/decodeValueType` as public callable methods ([#325](https://github.com/ERC725Alliance/erc725.js/issues/325)) ([a6fe7c8](https://github.com/ERC725Alliance/erc725.js/commit/a6fe7c8470688f573426b59fc2023a08da0cbd36))
- add more schemas available to parse via `getSchema` ([#351](https://github.com/ERC725Alliance/erc725.js/issues/351)) ([b882379](https://github.com/ERC725Alliance/erc725.js/commit/b8823796c5f99d89d56954c894dfb6964adc552a))
- add support for multi types in mappings ([#357](https://github.com/ERC725Alliance/erc725.js/issues/357)) ([ba92903](https://github.com/ERC725Alliance/erc725.js/commit/ba9290326efad0aab3855ad3f0ed2722180980ed))
- add support to encode / decode any `uint8` to `uint256` types ([#355](https://github.com/ERC725Alliance/erc725.js/issues/355)) ([417a4e8](https://github.com/ERC725Alliance/erc725.js/commit/417a4e8ff2c74f3f9e35d0018a4973c97c6ac997))
- allow to encode LSP2 Array length only ([#326](https://github.com/ERC725Alliance/erc725.js/issues/326)) ([3a6be55](https://github.com/ERC725Alliance/erc725.js/commit/3a6be551d889904b7d95e2630ab637f2a31feb50))

### Bug Fixes

- update lsp6 schema ([75c4044](https://github.com/ERC725Alliance/erc725.js/commit/75c40444e407d93076cc1e49ad706cc0055f383b))

## [0.21.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.21.1...v0.21.2) (2023-11-07)

### Bug Fixes

- Add for unknown verification method to allow for null verification data in LSP2 ([f205818](https://github.com/ERC725Alliance/erc725.js/commit/f205818af348471bde8f88af2008497b8c13e258))
- Add more fixes per PR comments ([e7302e4](https://github.com/ERC725Alliance/erc725.js/commit/e7302e4504408e2f4f6304badd2024bfe05fcf47))
- Change to verification object ([ddd2ab2](https://github.com/ERC725Alliance/erc725.js/commit/ddd2ab23d1c5181745827f338d9abaea48c772f7))
- More renames \_FUNCTIONS to \_METHODS ([1a96be1](https://github.com/ERC725Alliance/erc725.js/commit/1a96be1dd15942d2a844bc26b9ab73e053e3b766))
- Move @types/jest and jest ([852918c](https://github.com/ERC725Alliance/erc725.js/commit/852918c72228b3839ba60730dadef66837008f5a))

## [0.21.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.21.0...v0.21.1) (2023-11-06)

### Bug Fixes

- incorrect hex for `LSP8MetadataTokenURI` ([0500a75](https://github.com/ERC725Alliance/erc725.js/commit/0500a752e3117c5c7e9df8cfed22cb5d6fee20c5))

## [0.21.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.20.1...v0.21.0) (2023-11-02)

### ⚠ BREAKING CHANGES

- update lsp3/lsp4 verificationData

### Features

- new gas parameter ([82e3833](https://github.com/ERC725Alliance/erc725.js/commit/82e383345a712619b5c6a1030b124d2625115fc1))

### Code Refactoring

- update lsp3/lsp4 verificationData ([9640d9f](https://github.com/ERC725Alliance/erc725.js/commit/9640d9fbf88c7cf694b9e82cc3a711350334b097))

## [0.20.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.20.0...v0.20.1) (2023-10-30)

### Bug Fixes

- incorrect permission value for `EXECUTE_RELAY_CALL` ([55b8f5e](https://github.com/ERC725Alliance/erc725.js/commit/55b8f5e64c29c5a85d872f605667c88c1546f6b3))

## [0.20.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.19.0...v0.20.0) (2023-10-18)

### Features

- add permission `EXECUTE_RELAY_CALL` ([6db8835](https://github.com/ERC725Alliance/erc725.js/commit/6db8835ccd9d1082d9e8184bb2f14972760bea69))

## [0.19.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.18.0...v0.19.0) (2023-10-05)

### ⚠ BREAKING CHANGES

- change LSP3 to SupportedStandards:LSP3Profile ([#307](https://github.com/ERC725Alliance/erc725.js/issues/307))
- new encoding for static value types (not arrays `[]`) ([#288](https://github.com/ERC725Alliance/erc725.js/issues/288))
- change `ArrayLength` value from `uint256` to `uint128` ([#287](https://github.com/ERC725Alliance/erc725.js/issues/287))

### Features

- add checkPermissions function ([17d2258](https://github.com/ERC725Alliance/erc725.js/commit/17d225843c236951ef1515a0ff91095b5ef27cd3))
- add schemas for LSP8 + LSP17 ([#311](https://github.com/ERC725Alliance/erc725.js/issues/311)) ([1e8dbf7](https://github.com/ERC725Alliance/erc725.js/commit/1e8dbf765c6c5e250539b402e9bd5a395966a8c2))

### Bug Fixes

- decode any uint256 as number not string ([#289](https://github.com/ERC725Alliance/erc725.js/issues/289)) ([37203f1](https://github.com/ERC725Alliance/erc725.js/commit/37203f14d313a0caff75724dc74175c741c1b540))
- dependencies & example ([#302](https://github.com/ERC725Alliance/erc725.js/issues/302)) ([9979e89](https://github.com/ERC725Alliance/erc725.js/commit/9979e89e438cd9f7cc586d7dc271de969f13b125))
- incorrect value in schema for array length in `...Map` ([#310](https://github.com/ERC725Alliance/erc725.js/issues/310)) ([0d28b13](https://github.com/ERC725Alliance/erc725.js/commit/0d28b1317dc085078090a8babacf4db517d91a87))
- Remove hardcoded require ([5279278](https://github.com/ERC725Alliance/erc725.js/commit/527927812b1a05b13f8dc6b14aecaa6d24e98d61))
- variable naming ([44b4785](https://github.com/ERC725Alliance/erc725.js/commit/44b47851ed63b817edc21c63655d67bac13a7e7f))

### Code Refactoring

- change `ArrayLength` value from `uint256` to `uint128` ([#287](https://github.com/ERC725Alliance/erc725.js/issues/287)) ([c95ee8a](https://github.com/ERC725Alliance/erc725.js/commit/c95ee8a53bf25bcf47777054af27cae1fbad8b2f))
- change LSP3 to SupportedStandards:LSP3Profile ([#307](https://github.com/ERC725Alliance/erc725.js/issues/307)) ([73f3481](https://github.com/ERC725Alliance/erc725.js/commit/73f34818fe152c3ab5299177adc0eddfed6886c5))
- new encoding for static value types (not arrays `[]`) ([#288](https://github.com/ERC725Alliance/erc725.js/issues/288)) ([f0b04da](https://github.com/ERC725Alliance/erc725.js/commit/f0b04daa57a281c537a8f28594439573188f0dce))

## [0.18.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.17.2...v0.18.0) (2023-08-03)

### ⚠ BREAKING CHANGES

- new encoding for static value types (not arrays `[]`) (#288)
- change `ArrayLength` value from `uint256` to `uint128` (#287)

### Features

- add checkPermissions function ([17d2258](https://github.com/ERC725Alliance/erc725.js/commit/17d225843c236951ef1515a0ff91095b5ef27cd3))
- Add new feature "Decode Mapping Key" ([8c1f1fc](https://github.com/ERC725Alliance/erc725.js/commit/8c1f1fcfb15fa43d1d3934b0b15f09d47902bb41))

### Bug Fixes

- decode any uint256 as number not string ([#289](https://github.com/ERC725Alliance/erc725.js/issues/289)) ([37203f1](https://github.com/ERC725Alliance/erc725.js/commit/37203f14d313a0caff75724dc74175c741c1b540))
- variable naming ([44b4785](https://github.com/ERC725Alliance/erc725.js/commit/44b47851ed63b817edc21c63655d67bac13a7e7f))

### improvement

- change `ArrayLength` value from `uint256` to `uint128` ([#287](https://github.com/ERC725Alliance/erc725.js/issues/287)) ([c95ee8a](https://github.com/ERC725Alliance/erc725.js/commit/c95ee8a53bf25bcf47777054af27cae1fbad8b2f))
- new encoding for static value types (not arrays `[]`) ([#288](https://github.com/ERC725Alliance/erc725.js/issues/288)) ([f0b04da](https://github.com/ERC725Alliance/erc725.js/commit/f0b04daa57a281c537a8f28594439573188f0dce))

### [0.17.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.17.1...v0.17.2) (2023-03-14)

- removed ERC725JSONSchemaKeyType duplicate value ([060ee6c](https://github.com/ERC725Alliance/erc725.js/commit/060ee6ce23bda328f727140419de7590f48fc394))
- wrong web3 import ([337269e](https://github.com/ERC725Alliance/erc725.js/commit/337269eb22f82e6f44f9b8c9be4840fa6cd676ed))

### [0.17.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.17.0...v0.17.1) (2023-02-08)

### ⚠ BREAKING CHANGES

- update schemas (#274)

## [0.17.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.16.0...v0.17.0) (2023-02-07)

### ⚠ BREAKING CHANGES

- refactor: change permission `ADDPERMISSIONS` -> `ADDCONTROLLER` ([122efa9](https://github.com/ERC725Alliance/erc725.js/commit/122efa99b4858a97cd3b1d6f5c07d85983e03653))

### Features

- add encoding / decoding for `bytes[CompactBytesArray]` ([#261](https://github.com/ERC725Alliance/erc725.js/issues/261)) ([8d3e4e9](https://github.com/ERC725Alliance/erc725.js/commit/8d3e4e994957dbf1f54eef4572b072bc308c61bc))
- add decoding/encoding support for tuples of `CompactBytesArray` ([#264](https://github.com/ERC725Alliance/erc725.js/issues/264)) ([d9ce0f0](https://github.com/ERC725Alliance/erc725.js/commit/d9ce0f08b61a4a04ebc98c6b996513fb432768f6))
- add encoding/decoding for other types of `compactBytesArray` ([#262](https://github.com/ERC725Alliance/erc725.js/issues/262)) ([9268a32](https://github.com/ERC725Alliance/erc725.js/commit/9268a3205b54f81069e6217c827dff69d4166848))
- Add support for `bool` (valueType) and `Boolean` (valueContent) ([#266](https://github.com/ERC725Alliance/erc725.js/issues/266)) ([86d606e](https://github.com/ERC725Alliance/erc725.js/commit/86d606e677a69eebaaaeb9467c37e5f6303efb4a))

### Bug Fixes

- Encode key name should parse any number (hex or decimal) for uint type ([eb7385e](https://github.com/ERC725Alliance/erc725.js/commit/eb7385e6e97f6f069c4be5331f0c4547b79faab5))

## [0.16.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.15.0...v0.16.0) (2022-10-27)

### ⚠ BREAKING CHANGES

- It is now recommended to initialise the library with an RPC URL over the Web3 or Ethers provider, you can check the [erc725.js documentation](https://docs.lukso.tech/tools/erc725js/providers#rpc-url) to get more information.

### Features

- add [supportsInterface](https://docs.lukso.tech/tools/erc725js/classes/ERC725#supportsinterface) ([#243](https://github.com/ERC725Alliance/erc725.js/issues/243)) ([a2b0828](https://github.com/ERC725Alliance/erc725.js/commit/a2b08288e9aaede8a1a3307c1371672eb7b50969))
- make library compatible with RPC urls ([263de19](https://github.com/ERC725Alliance/erc725.js/commit/263de1983f08c9f31f0cc931e581fe8af52bd541))

### Bug Fixes

- change lsp7 interface id from `0xe33f65c3` to `0x5fcaac27` ([6aa6eb3](https://github.com/ERC725Alliance/erc725.js/commit/6aa6eb30d427609c89ebc1920fc9ecf03c0dd68b))
- update return type for `fetchData` ([#247](https://github.com/ERC725Alliance/erc725.js/issues/247)) ([7ffcd64](https://github.com/ERC725Alliance/erc725.js/commit/7ffcd64b2c0ee841b71472d0d6d869e4149db37d))

## [0.15.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.14.4...v0.15.0) (2022-09-14)

### ⚠ BREAKING CHANGES

- add LSP6 `ENCRYPT` permission in for encrypt/decrypt permissions methods. (#223)

### [0.14.4](https://github.com/ERC725Alliance/erc725.js/compare/v0.14.3...v0.14.4) (2022-07-25)

### Features

- expose dynamic parts to public encodeKeyName ([#213](https://github.com/ERC725Alliance/erc725.js/issues/213)) ([73f1265](https://github.com/ERC725Alliance/erc725.js/commit/73f126570eaf5f118c48859ee878608afc48a0aa))

### [0.14.3](https://github.com/ERC725Alliance/erc725.js/compare/v0.14.2...v0.14.3) (2022-07-07)

### Features

- add `BitArray` in valueContent encoding map ([3498502](https://github.com/ERC725Alliance/erc725.js/commit/3498502da0b531559e557fc4a9e6c2851b480807))

### Bug Fixes

- LSP4Creators[] valueType ([6ddbf47](https://github.com/ERC725Alliance/erc725.js/commit/6ddbf473039b17af562d56f1f12be5194a060477))

### [0.14.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.14.1...v0.14.2) (2022-06-24)

### Bug Fixes

- Update JsonRpc eth_call parameters ([470e846](https://github.com/ERC725Alliance/erc725.js/commit/470e8461e581f0763fe3fddc8f604cc55002f7a1))

### [0.14.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.14.0...v0.14.1) (2022-06-15)

Minor update to update the LSP-2 schemas.

## [0.14.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.13.0...v0.14.0) (2022-06-14)

### ⚠ BREAKING CHANGES

- fetchData as same output as decodeData
- getData as same output as decodeData
- add dynamic keys for getData
- use array for decodeData
- use array for encodeData

### Features

- add dynamic keys for getData ([7a46786](https://github.com/ERC725Alliance/erc725.js/commit/7a46786105d35ca0b33ce5158be98866f3fbfd71))
- add dynamicKeys for decodeData ([f386e15](https://github.com/ERC725Alliance/erc725.js/commit/f386e15396cbf6c2b842302f1c85b41a0798b684))
- add non array input on decodeData ([0774a86](https://github.com/ERC725Alliance/erc725.js/commit/0774a86d652e205814863d07319adef2266f634c))
- add support for hashed key for encodeData ([23323a0](https://github.com/ERC725Alliance/erc725.js/commit/23323a02a6bfb81be1eba24207fe353942367837))
- add BytesN value content ([#184](https://github.com/ERC725Alliance/erc725.js/issues/184)) ([7e073e4](https://github.com/ERC725Alliance/erc725.js/commit/7e073e4dfc7094aac55935fffc18ef14d16a24c8))
- add tuples support ([7f3d1a0](https://github.com/ERC725Alliance/erc725.js/commit/7f3d1a09c3e6058b76a5b3ceca8bc1f454e634ce))

### Bug Fixes

- encodeKeyName returns lowercase keys ([80566eb](https://github.com/ERC725Alliance/erc725.js/commit/80566eb2358db0ff90e42028ee5b1b5bca206b46))

### improvement

- fetchData as same output as decodeData ([59c3a87](https://github.com/ERC725Alliance/erc725.js/commit/59c3a879fefb2b9bfe46b9bea91ff6bd2a528df1))
- getData as same output as decodeData ([0f3b149](https://github.com/ERC725Alliance/erc725.js/commit/0f3b149f2280e6025a05e8e9ed306facfa63601a))
- use array for decodeData ([261d100](https://github.com/ERC725Alliance/erc725.js/commit/261d1007f4ff63abd9d794f4e64e5b408ce7c1a3))
- use array for encodeData ([a2e6cdd](https://github.com/ERC725Alliance/erc725.js/commit/a2e6cdd5cca778f9015c71a624cc3953e2e0fd29))

## [0.13.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.12.0...v0.13.0) (2022-06-02)

### ⚠ BREAKING CHANGES

- remove old LSP2 Key Types (Bytes20..)

### Features

- add dynamic keys for encodeKeyName ([#168](https://github.com/ERC725Alliance/erc725.js/issues/168)) ([fc614b0](https://github.com/ERC725Alliance/erc725.js/commit/fc614b0b92d3b5c7b86586f4be7e3200ea9680cf))

### improvement

- change fetchData output to non object ([1d4d570](https://github.com/ERC725Alliance/erc725.js/commit/1d4d57077a7766b3490477efb20f194fc4e00da4))
- remove old LSP2 Key Types (Bytes20..) ([1e1cd43](https://github.com/ERC725Alliance/erc725.js/commit/1e1cd43e7693db5f12200aef6e282fa14e655ec3))

## [0.12.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.11.1...v0.12.0) (2022-05-19)

### ⚠ BREAKING CHANGES

- change encodeData result structure

### improvement

- change encodeData result structure ([10da619](https://github.com/ERC725Alliance/erc725.js/commit/10da619bf3eee18f6a764e0c8af8c36d9caf8d59))

### [0.11.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.11.0...v0.11.1) (2022-04-06)

This version fix the npm pack error.

### Bug Fixes

- do not load wrong schemas ([66dc3e6](https://github.com/ERC725Alliance/erc725.js/commit/66dc3e648ad1a9aeabe66e5ae2aeb15cf3f74775))

## [0.11.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.10.0...v0.11.0) (2022-04-05)

### ⚠ BREAKING CHANGES

- the output of getData is not an object anymore, but the value directly if the input is a string.
- if fetchData is called with a string, the output will be the value itself, not an object anymore.

### Features

- add schemas at the root and improve docs ([#121](https://github.com/ERC725Alliance/erc725.js/issues/121)) ([e37fb39](https://github.com/ERC725Alliance/erc725.js/commit/e37fb3926bcb682df00c632feb3b3a8b1700d2c0))
- change the output of getData for string input ([3592c1b](https://github.com/ERC725Alliance/erc725.js/commit/3592c1bb335e9a1bce824bc3ef8667e98ae9e87e))

## [0.10.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.9.2...v0.10.0) (2022-03-11)

### Features

- add isValidSignature ([6490751](https://github.com/ERC725Alliance/erc725.js/commit/6490751c009e435ac23eb98e6bfe64d271b85ba4))

## [0.9.2](https://github.com/ERC725Alliance/erc725.js/compare/v0.9.1...v0.9.2) (2022-02-21)

### Features

- add LSP1 schema ([4f849da](https://github.com/ERC725Alliance/erc725.js/commit/4f849dac01116e6f019e04fea950b42d2271910b))

### Bug Fixes

- update ERC725Y JSON Schemas to latest LSPs specs ([#92](https://github.com/ERC725Alliance/erc725.js/issues/92)) ([3485baa](https://github.com/ERC725Alliance/erc725.js/commit/3485baa347cf9a194bd0c4ea2a1e8c61922b63b9))
- wait until a promise is resolved when using ethereum provider ([5efe641](https://github.com/ERC725Alliance/erc725.js/commit/5efe6414b6e4a4250d8c402baa887a269e6f83ef))

## [0.9.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.9.0...v0.9.1) (2022-02-01)

### Bug Fixes

- getSchema array ([#95](https://github.com/ERC725Alliance/erc725.js/issues/95)) ([8ce5ff1](https://github.com/ERC725Alliance/erc725.js/commit/8ce5ff1c81ece3534fd557d978bda4107dfd3809))

## [0.9.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.8.0...v0.9.0) (2022-01-06)

### ⚠ BREAKING CHANGES

- GraphQL / Apollo has been removed

### Features

- add encodeKeyName method ([#86](https://github.com/ERC725Alliance/erc725.js/issues/86)) ([7cf43ba](https://github.com/ERC725Alliance/erc725.js/commit/7cf43babbf461a05636d31941237adf94a3d364d))
- add getSchema ([#85](https://github.com/ERC725Alliance/erc725.js/issues/85)) ([7f677d0](https://github.com/ERC725Alliance/erc725.js/commit/7f677d0b6b08061773a151d2e91a21156ca59f3a))
- LSP6 Permissions encoding methods ([#84](https://github.com/ERC725Alliance/erc725.js/issues/84)) ([2e1031a](https://github.com/ERC725Alliance/erc725.js/commit/2e1031a047f19b2fc98104b7df58eecb1424b67f))

### Bug Fixes

- empty JSON url return null instead of crash ([#61](https://github.com/ERC725Alliance/erc725.js/issues/61)) ([2d1e417](https://github.com/ERC725Alliance/erc725.js/commit/2d1e417facbc9b2c5b1f4fae62d46b498f3f7603))

- remove GraphQL support ([#83](https://github.com/ERC725Alliance/erc725.js/issues/83)) ([a0a5e93](https://github.com/ERC725Alliance/erc725.js/commit/a0a5e93bff3e4a5cc759c7b8662f7df523fa484f))

## [0.8.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.6.2-beta.4...v0.8.0) (2021-11-22)

### ⚠ BREAKING CHANGES

- remove deprecated elementValueType / elementValueContent keys (#45)

### Features

- add support for new getData([]) ([#48](https://github.com/ERC725Alliance/erc725.js/issues/48)) ([6cbb1e7](https://github.com/ERC725Alliance/erc725.js/commit/6cbb1e76e3df8b862ee35e436aaddea24f86e2ea))
- remove deprecated elementValueType / elementValueContent keys ([#45](https://github.com/ERC725Alliance/erc725.js/issues/45)) ([a326cd6](https://github.com/ERC725Alliance/erc725.js/commit/a326cd6560a8a9de6c68db61c919c07f4f71e3d5))

### Bug Fixes

- handling of missing keys ([#58](https://github.com/ERC725Alliance/erc725.js/issues/58)) ([9431f85](https://github.com/ERC725Alliance/erc725.js/commit/9431f85dd62785305f5b32ca6c4a4e9e3c9b788d))
- wrong return type for fetchData ([#54](https://github.com/ERC725Alliance/erc725.js/issues/54)) ([0ce147a](https://github.com/ERC725Alliance/erc725.js/commit/0ce147ac0774a3ec0b404896da02b923bbfbd09c))

## [0.7.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.6.2-beta.4...v0.7.0) (2021-11-02)

### ⚠ BREAKING CHANGES

- remove deprecated elementValueType / elementValueContent keys (#45)

### Features

- add support for new getData([]) ([#48](https://github.com/ERC725Alliance/erc725.js/issues/48)) ([6cbb1e7](https://github.com/ERC725Alliance/erc725.js/commit/6cbb1e76e3df8b862ee35e436aaddea24f86e2ea))
- remove deprecated elementValueType / elementValueContent keys ([#45](https://github.com/ERC725Alliance/erc725.js/issues/45)) ([a326cd6](https://github.com/ERC725Alliance/erc725.js/commit/a326cd6560a8a9de6c68db61c919c07f4f71e3d5))

### [0.6.1](https://github.com/ERC725Alliance/erc725.js/compare/v0.6.0...v0.6.1) (2021-08-13)

### Docs

- **docs:** Update missed occurrences of "erc725.js"

### [0.6.0](https://github.com/ERC725Alliance/erc725.js/compare/v0.5.7...v0.6.0) (2021-08-13)

### Feature

- **API:** Adjusted API to be more consistent
  - https://github.com/ERC725Alliance/erc725.js/issues/30
  - https://github.com/ERC725Alliance/erc725.js/pull/31

### Bug Fixes

- **mocha:** increase timeout time ([b7ce1a0](https://github.com/ERC725Alliance/erc725.js/commit/b7ce1a07711b8251f4447d613c4c5a522b5e263f))

### [0.5.7](https://github.com/ERC725Alliance/erc725.js/compare/v0.2.0...v0.5.7) (2021-07-30)

### Bug Fixes

- **publish:** ensure clean build folder ([973e09b](https://github.com/ERC725Alliance/erc725.js/commit/973e09b936277c254fdc9c15d4d5d89fc4dc05ed))
