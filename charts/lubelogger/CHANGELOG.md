# Changelog

## [2.0.0](https://github.com/anza-labs/charts/compare/lubelogger-v1.4.11...lubelogger-v2.0.0) (2026-11-29)


### ⚠ BREAKING CHANGES

* migrate to singe volume

### Features

* add pyoci chart ([4facd07](https://github.com/anza-labs/charts/commit/4facd07faee26a3de1378cf2028d60952d2126cc))
* **glauth:** add glauth chart ([#196](https://github.com/anza-labs/charts/issues/196)) ([55ea41c](https://github.com/anza-labs/charts/commit/55ea41ce4c79aa93734b67b9c3e4594cc9f23866))
* **lubelogger:** set only selector labels on volumes ([#258](https://github.com/anza-labs/charts/issues/258)) ([2ad8a8c](https://github.com/anza-labs/charts/commit/2ad8a8c8d9484ac2f191779c1a27707b58883797))
* migrate to singe volume ([5dd2671](https://github.com/anza-labs/charts/commit/5dd26719354e45770eba469460b980c336487426))
* **templates:** add more probe configurations ([#189](https://github.com/anza-labs/charts/issues/189)) ([17da6ca](https://github.com/anza-labs/charts/commit/17da6ca71c1a754fdb15d3db40da5a856a5ca93e))


### Bug Fixes

* icons formatting ([f6d11b2](https://github.com/anza-labs/charts/commit/f6d11b2f5c4258f8f5d5fb458bfb2a79f7b15e39))
* **lubelogger:** add tests scaffolding ([#125](https://github.com/anza-labs/charts/issues/125)) ([ca4f924](https://github.com/anza-labs/charts/commit/ca4f924bf2f58f0c0625972707864ba9be655400))
* **lubelogger:** downgrade image to v1.4.9 ([f0eeb0b](https://github.com/anza-labs/charts/commit/f0eeb0b7005db8e6e65a060378369783150ec54a))
* **lubelogger:** manually upgrade image to 1.5.0 ([ccd2b94](https://github.com/anza-labs/charts/commit/ccd2b94613d971fb1fbc3132b93f90f20cd1bf3f))
* **lubelogger:** remove trailing spaces ([290cf62](https://github.com/anza-labs/charts/commit/290cf62f0f8cbc95be85d95bd14cc654dae13185))


### Miscellaneous Chores

* add logo to charts ([b6225a5](https://github.com/anza-labs/charts/commit/b6225a5bad1be9f597fe5cd22553505af9ad0b18))
* add metadata ([#113](https://github.com/anza-labs/charts/issues/113)) ([2146f51](https://github.com/anza-labs/charts/commit/2146f512988e61e7e06863fcea6cb98ec2e125e2))
* **deps:** update docker.io/curlimages/curl docker tag to v8.14.1 ([#150](https://github.com/anza-labs/charts/issues/150)) ([b49dc1f](https://github.com/anza-labs/charts/commit/b49dc1f4093a8dd70f27c8ceec78a5af8ff6dee0))
* **deps:** update docker.io/curlimages/curl docker tag to v8.15.0 ([#183](https://github.com/anza-labs/charts/issues/183)) ([dd24331](https://github.com/anza-labs/charts/commit/dd2433197dce864c827b91f708f3b69add485798))
* **deps:** update docker.io/curlimages/curl docker tag to v8.16.0 ([#235](https://github.com/anza-labs/charts/issues/235)) ([7352d6d](https://github.com/anza-labs/charts/commit/7352d6d3ee80377be5f5521a8031197bfb981a46))
* **deps:** update docker.io/curlimages/curl docker tag to v8.17.0 ([#270](https://github.com/anza-labs/charts/issues/270)) ([5acd128](https://github.com/anza-labs/charts/commit/5acd1280cce57cf6a1b21d39395fdd17e909f404))
* **deps:** update docker.io/curlimages/curl docker tag to v8.18.0 ([#314](https://github.com/anza-labs/charts/issues/314)) ([6a018b1](https://github.com/anza-labs/charts/commit/6a018b18a379964815a8ffc228670e920fbfc0e3))
* **deps:** update docker.io/curlimages/curl docker tag to v8.19.0 ([#377](https://github.com/anza-labs/charts/issues/377)) ([ae3cbd2](https://github.com/anza-labs/charts/commit/ae3cbd292f452e49ed868ce56170db600ee560cf))
* **deps:** update docker.io/curlimages/curl docker tag to v8.20.0 ([#401](https://github.com/anza-labs/charts/issues/401)) ([adf8389](https://github.com/anza-labs/charts/commit/adf838947c40919b40e3655bbf9da2a07998e47f))
* **deps:** update docker.io/curlimages/curl docker tag to v8.21.0 ([#433](https://github.com/anza-labs/charts/issues/433)) ([0e45127](https://github.com/anza-labs/charts/commit/0e45127b48da9d58d767e27a59beaa8da4357df8))
* **deps:** update docker.io/curlimages/curl docker tag to v8.22.0 ([#467](https://github.com/anza-labs/charts/issues/467)) ([b40d329](https://github.com/anza-labs/charts/commit/b40d32958bf13b0f470cbc6ed3b26e0ef2e0cf27))
* **deps:** update docker.io/curlimages/curl docker tag to v8.23.0 ([#483](https://github.com/anza-labs/charts/issues/483)) ([aff63d7](https://github.com/anza-labs/charts/commit/aff63d7059b321b2dbacef86c0a5755ac031d4aa))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.4.8 ([#167](https://github.com/anza-labs/charts/issues/167)) ([f388251](https://github.com/anza-labs/charts/commit/f388251ff80ce93c09669951d47e8faccb55e32e))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.4.9 ([#172](https://github.com/anza-labs/charts/issues/172)) ([85efabe](https://github.com/anza-labs/charts/commit/85efabec6be8d8e2d0022025953b2a26d280decd))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.1 ([#230](https://github.com/anza-labs/charts/issues/230)) ([bcec9f1](https://github.com/anza-labs/charts/commit/bcec9f1a088cf60c79d80385d5f0f32d79df3372))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.2 ([#240](https://github.com/anza-labs/charts/issues/240)) ([23f32e7](https://github.com/anza-labs/charts/commit/23f32e75907fc2c1e6c40c91e9918e64a39dc77e))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.3 ([#253](https://github.com/anza-labs/charts/issues/253)) ([988071e](https://github.com/anza-labs/charts/commit/988071e2ebcaf63839676f42a2d7cec07a59b8d7))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.4 ([#273](https://github.com/anza-labs/charts/issues/273)) ([85a8a22](https://github.com/anza-labs/charts/commit/85a8a223d74d76aed76ab9be91d6d1a5b3e4b511))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.7 ([#317](https://github.com/anza-labs/charts/issues/317)) ([acf2b11](https://github.com/anza-labs/charts/commit/acf2b11fabdbab0f619438bf87f2d0cce07d8336))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.1 ([#341](https://github.com/anza-labs/charts/issues/341)) ([f7d40ea](https://github.com/anza-labs/charts/commit/f7d40eac9019d3d1cfb9100ff6ffdfb27f5dfcba))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.2 ([#349](https://github.com/anza-labs/charts/issues/349)) ([05d2946](https://github.com/anza-labs/charts/commit/05d2946a6d832de65c8f0ab8aca970d354a7b074))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.3 ([#364](https://github.com/anza-labs/charts/issues/364)) ([8b00f6f](https://github.com/anza-labs/charts/commit/8b00f6f9530a716b147068d4c3f65bd5eb220f00))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.4 ([#388](https://github.com/anza-labs/charts/issues/388)) ([d3906e8](https://github.com/anza-labs/charts/commit/d3906e89cbfcb26e346ebb45821ea76b75f2fc32))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.7 ([#410](https://github.com/anza-labs/charts/issues/410)) ([2ba8946](https://github.com/anza-labs/charts/commit/2ba89468b39a85351c20893a938dc9f3f9539213))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.8 ([#435](https://github.com/anza-labs/charts/issues/435)) ([f769e5f](https://github.com/anza-labs/charts/commit/f769e5ff56d5a2b16fecf596a534bb999e6c1823))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.0 ([#440](https://github.com/anza-labs/charts/issues/440)) ([559a352](https://github.com/anza-labs/charts/commit/559a3521a4ecbab31abd1c79997554ec77ca637a))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.3 ([#457](https://github.com/anza-labs/charts/issues/457)) ([8e6d687](https://github.com/anza-labs/charts/commit/8e6d68700eb126ebed2f14dac837df789a9b308e))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.4 ([#484](https://github.com/anza-labs/charts/issues/484)) ([dffab70](https://github.com/anza-labs/charts/commit/dffab70c8823a4f759096dd94e9ffbdc72596268))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.5 ([#503](https://github.com/anza-labs/charts/issues/503)) ([bb4c157](https://github.com/anza-labs/charts/commit/bb4c157de1a454b9918b92db29ac52f95b21f9bd))
* **deps:** update ghcr.io/pocket-id/pocket-id docker tag to v0.53.0 ([#97](https://github.com/anza-labs/charts/issues/97)) ([c7e1a53](https://github.com/anza-labs/charts/commit/c7e1a533500971baea26ba5cafd63eabc6ee8fd7))
* **main:** release lubelogger 1.0.0 ([#109](https://github.com/anza-labs/charts/issues/109)) ([06de45e](https://github.com/anza-labs/charts/commit/06de45ed768b76644bf768d1e29e12bba2cabddb))
* **main:** release lubelogger 1.0.1 ([#148](https://github.com/anza-labs/charts/issues/148)) ([c8657c0](https://github.com/anza-labs/charts/commit/c8657c0db268e5e86f3b737125a3be4326384d69))
* **main:** release lubelogger 1.0.2 ([#154](https://github.com/anza-labs/charts/issues/154)) ([e46b2dc](https://github.com/anza-labs/charts/commit/e46b2dc3782b2a5a6fd25b9a4ac8fd16fd316b8b))
* **main:** release lubelogger 1.0.3 ([#175](https://github.com/anza-labs/charts/issues/175)) ([c5ccda8](https://github.com/anza-labs/charts/commit/c5ccda852a6b97bdac230c6c9da01faa59bb80d5))
* **main:** release lubelogger 1.0.4 ([#176](https://github.com/anza-labs/charts/issues/176)) ([a9ef879](https://github.com/anza-labs/charts/commit/a9ef879844d278782df62f1410bcfda07ac5af05))
* **main:** release lubelogger 1.1.0 ([#190](https://github.com/anza-labs/charts/issues/190)) ([8b30ac5](https://github.com/anza-labs/charts/commit/8b30ac5d90fec9f6819a14e8e831e700694cf8c7))
* **main:** release lubelogger 1.1.1 ([#191](https://github.com/anza-labs/charts/issues/191)) ([3e72dcc](https://github.com/anza-labs/charts/commit/3e72dccb23a4b1da9011d5c6eed5909f582834f6))
* **main:** release lubelogger 1.2.0 ([#194](https://github.com/anza-labs/charts/issues/194)) ([da3308f](https://github.com/anza-labs/charts/commit/da3308fd51336231a8d3155902d4183bb972d736))
* **main:** release lubelogger 1.2.1 ([#198](https://github.com/anza-labs/charts/issues/198)) ([4fd0984](https://github.com/anza-labs/charts/commit/4fd09845449397ef5447fb3950abbc674b6b5190))
* **main:** release lubelogger 1.2.2 ([#232](https://github.com/anza-labs/charts/issues/232)) ([7b3fdda](https://github.com/anza-labs/charts/commit/7b3fddaee65970bfb9c22015136c22080fa9bc86))
* **main:** release lubelogger 1.3.0 ([#236](https://github.com/anza-labs/charts/issues/236)) ([331f4a2](https://github.com/anza-labs/charts/commit/331f4a23d3d5f1078d859974aae228483d96b862))
* **main:** release lubelogger 1.3.1 ([#244](https://github.com/anza-labs/charts/issues/244)) ([3cd3110](https://github.com/anza-labs/charts/commit/3cd3110668bb4a624bbd27602fca68b18a785160))
* **main:** release lubelogger 1.3.2 ([#245](https://github.com/anza-labs/charts/issues/245)) ([4033925](https://github.com/anza-labs/charts/commit/4033925b0ddc12e017def5c825f3982015fdbbd4))
* **main:** release lubelogger 1.4.0 ([#260](https://github.com/anza-labs/charts/issues/260)) ([ad8563c](https://github.com/anza-labs/charts/commit/ad8563c724a4baf93ee1566e36ae37507c4203f7))
* **main:** release lubelogger 1.4.1 ([#271](https://github.com/anza-labs/charts/issues/271)) ([ac268fc](https://github.com/anza-labs/charts/commit/ac268fc872dd57c04696d1c54fb8e9e9ebe00d5b))
* **main:** release lubelogger 1.4.10 ([#477](https://github.com/anza-labs/charts/issues/477)) ([c30efd7](https://github.com/anza-labs/charts/commit/c30efd7fde27761cdb9fc13a59c054625ee3fbbc))
* **main:** release lubelogger 1.4.11 ([#508](https://github.com/anza-labs/charts/issues/508)) ([3b41c71](https://github.com/anza-labs/charts/commit/3b41c719b06450085057a108963d1bf6823b1961))
* **main:** release lubelogger 1.4.2 ([#322](https://github.com/anza-labs/charts/issues/322)) ([dfc5a51](https://github.com/anza-labs/charts/commit/dfc5a5134799e09779041cab7c16a89105f93bd9))
* **main:** release lubelogger 1.4.3 ([#346](https://github.com/anza-labs/charts/issues/346)) ([1bc54b9](https://github.com/anza-labs/charts/commit/1bc54b9d7394cd08726b332692cd2e6cd79d2bcb))
* **main:** release lubelogger 1.4.4 ([#351](https://github.com/anza-labs/charts/issues/351)) ([977bd17](https://github.com/anza-labs/charts/commit/977bd17d2f88e49f8714e0d6178db56bb0a19b0d))
* **main:** release lubelogger 1.4.5 ([#381](https://github.com/anza-labs/charts/issues/381)) ([2bb7428](https://github.com/anza-labs/charts/commit/2bb742816d4ca2a6729bf96df5db6cfeae8cb001))
* **main:** release lubelogger 1.4.6 ([#400](https://github.com/anza-labs/charts/issues/400)) ([a0556db](https://github.com/anza-labs/charts/commit/a0556dbe86a0adc6ca28d217607a68f96c2fa14f))
* **main:** release lubelogger 1.4.7 ([#417](https://github.com/anza-labs/charts/issues/417)) ([ecbd1d7](https://github.com/anza-labs/charts/commit/ecbd1d71ab4207ae0fa04c2406f81d454578abc5))
* **main:** release lubelogger 1.4.8 ([#437](https://github.com/anza-labs/charts/issues/437)) ([1038736](https://github.com/anza-labs/charts/commit/10387366315c8ff68175c6cdac9d4be6f49c5844))
* **main:** release lubelogger 1.4.9 ([#450](https://github.com/anza-labs/charts/issues/450)) ([4dc1307](https://github.com/anza-labs/charts/commit/4dc13073784943c5a102ebe18b99e6dc57e5d1e7))
* **multi:** generated new value schemas ([5f4642a](https://github.com/anza-labs/charts/commit/5f4642a315a0785f5ce34d72f9680fb02a387204))


### Documentation

* **install:** improve install docs ([#399](https://github.com/anza-labs/charts/issues/399)) ([e8fdc56](https://github.com/anza-labs/charts/commit/e8fdc5680642d4c2e304999da3f35ca1b0f52f78))
* **lubelogger:** update documentation ([21512fd](https://github.com/anza-labs/charts/commit/21512fd8cb693985dbb4652356fcb60c45a1cf85)), closes [#98](https://github.com/anza-labs/charts/issues/98)
* **lubelogger:** update readme and descriptions ([7c36752](https://github.com/anza-labs/charts/commit/7c3675285cdbd0b2656b23bd4cc53751e838a7e5))


### Continuous Integration

* move to manual change detection ([788d8d2](https://github.com/anza-labs/charts/commit/788d8d231cb1d069d68f829259bebe9693c47c3d))

## [1.4.11](https://github.com/anza-labs/charts/compare/lubelogger-1.4.10...lubelogger-v1.4.11) (2026-11-29)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.5 ([#503](https://github.com/anza-labs/charts/issues/503)) ([bb4c157](https://github.com/anza-labs/charts/commit/bb4c157de1a454b9918b92db29ac52f95b21f9bd))

## [1.4.10](https://github.com/anza-labs/charts/compare/lubelogger-1.4.9...lubelogger-v1.4.10) (2026-11-11)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.23.0 ([#483](https://github.com/anza-labs/charts/issues/483)) ([aff63d7](https://github.com/anza-labs/charts/commit/aff63d7059b321b2dbacef86c0a5755ac031d4aa))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.4 ([#484](https://github.com/anza-labs/charts/issues/484)) ([dffab70](https://github.com/anza-labs/charts/commit/dffab70c8823a4f759096dd94e9ffbdc72596268))

## [1.4.9](https://github.com/anza-labs/charts/compare/lubelogger-1.4.8...lubelogger-v1.4.9) (2026-09-26)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.22.0 ([#467](https://github.com/anza-labs/charts/issues/467)) ([b40d329](https://github.com/anza-labs/charts/commit/b40d32958bf13b0f470cbc6ed3b26e0ef2e0cf27))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.3 ([#457](https://github.com/anza-labs/charts/issues/457)) ([8e6d687](https://github.com/anza-labs/charts/commit/8e6d68700eb126ebed2f14dac837df789a9b308e))

## [1.4.8](https://github.com/anza-labs/charts/compare/lubelogger-1.4.7...lubelogger-v1.4.8) (2026-07-29)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.21.0 ([#433](https://github.com/anza-labs/charts/issues/433)) ([0e45127](https://github.com/anza-labs/charts/commit/0e45127b48da9d58d767e27a59beaa8da4357df8))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.8 ([#435](https://github.com/anza-labs/charts/issues/435)) ([f769e5f](https://github.com/anza-labs/charts/commit/f769e5ff56d5a2b16fecf596a534bb999e6c1823))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.7.0 ([#440](https://github.com/anza-labs/charts/issues/440)) ([559a352](https://github.com/anza-labs/charts/commit/559a3521a4ecbab31abd1c79997554ec77ca637a))

## [1.4.7](https://github.com/anza-labs/charts/compare/lubelogger-1.4.6...lubelogger-v1.4.7) (2026-06-03)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.7 ([#410](https://github.com/anza-labs/charts/issues/410)) ([2ba8946](https://github.com/anza-labs/charts/commit/2ba89468b39a85351c20893a938dc9f3f9539213))

## [1.4.6](https://github.com/anza-labs/charts/compare/lubelogger-1.4.5...lubelogger-v1.4.6) (2026-04-29)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.20.0 ([#401](https://github.com/anza-labs/charts/issues/401)) ([adf8389](https://github.com/anza-labs/charts/commit/adf838947c40919b40e3655bbf9da2a07998e47f))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.4 ([#388](https://github.com/anza-labs/charts/issues/388)) ([d3906e8](https://github.com/anza-labs/charts/commit/d3906e89cbfcb26e346ebb45821ea76b75f2fc32))


### Documentation

* **install:** improve install docs ([#399](https://github.com/anza-labs/charts/issues/399)) ([e8fdc56](https://github.com/anza-labs/charts/commit/e8fdc5680642d4c2e304999da3f35ca1b0f52f78))

## [1.4.5](https://github.com/anza-labs/charts/compare/lubelogger-1.4.4...lubelogger-v1.4.5) (2026-04-10)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.19.0 ([#377](https://github.com/anza-labs/charts/issues/377)) ([ae3cbd2](https://github.com/anza-labs/charts/commit/ae3cbd292f452e49ed868ce56170db600ee560cf))

## [1.4.4](https://github.com/anza-labs/charts/compare/lubelogger-1.4.3...lubelogger-v1.4.4) (2026-04-03)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.3 ([#364](https://github.com/anza-labs/charts/issues/364)) ([8b00f6f](https://github.com/anza-labs/charts/commit/8b00f6f9530a716b147068d4c3f65bd5eb220f00))

## [1.4.3](https://github.com/anza-labs/charts/compare/lubelogger-1.4.2...lubelogger-v1.4.3) (2026-03-17)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.1 ([#341](https://github.com/anza-labs/charts/issues/341)) ([f7d40ea](https://github.com/anza-labs/charts/commit/f7d40eac9019d3d1cfb9100ff6ffdfb27f5dfcba))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.6.2 ([#349](https://github.com/anza-labs/charts/issues/349)) ([05d2946](https://github.com/anza-labs/charts/commit/05d2946a6d832de65c8f0ab8aca970d354a7b074))

## [1.4.2](https://github.com/anza-labs/charts/compare/lubelogger-1.4.1...lubelogger-v1.4.2) (2026-01-25)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.18.0 ([#314](https://github.com/anza-labs/charts/issues/314)) ([6a018b1](https://github.com/anza-labs/charts/commit/6a018b18a379964815a8ffc228670e920fbfc0e3))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.7 ([#317](https://github.com/anza-labs/charts/issues/317)) ([acf2b11](https://github.com/anza-labs/charts/commit/acf2b11fabdbab0f619438bf87f2d0cce07d8336))

## [1.4.1](https://github.com/anza-labs/charts/compare/lubelogger-1.4.0...lubelogger-v1.4.1) (2025-11-12)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.17.0 ([#270](https://github.com/anza-labs/charts/issues/270)) ([5acd128](https://github.com/anza-labs/charts/commit/5acd1280cce57cf6a1b21d39395fdd17e909f404))
* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.4 ([#273](https://github.com/anza-labs/charts/issues/273)) ([85a8a22](https://github.com/anza-labs/charts/commit/85a8a223d74d76aed76ab9be91d6d1a5b3e4b511))

## [1.4.0](https://github.com/anza-labs/charts/compare/lubelogger-1.3.2...lubelogger-v1.4.0) (2025-10-22)


### Features

* **lubelogger:** set only selector labels on volumes ([#258](https://github.com/anza-labs/charts/issues/258)) ([2ad8a8c](https://github.com/anza-labs/charts/commit/2ad8a8c8d9484ac2f191779c1a27707b58883797))

## [1.3.2](https://github.com/anza-labs/charts/compare/lubelogger-1.3.1...lubelogger-v1.3.2) (2025-10-22)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.3 ([#253](https://github.com/anza-labs/charts/issues/253)) ([988071e](https://github.com/anza-labs/charts/commit/988071e2ebcaf63839676f42a2d7cec07a59b8d7))

## [1.3.1](https://github.com/anza-labs/charts/compare/lubelogger-1.3.0...lubelogger-v1.3.1) (2025-09-29)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.2 ([#240](https://github.com/anza-labs/charts/issues/240)) ([23f32e7](https://github.com/anza-labs/charts/commit/23f32e75907fc2c1e6c40c91e9918e64a39dc77e))

## [1.3.0](https://github.com/anza-labs/charts/compare/lubelogger-1.2.2...lubelogger-v1.3.0) (2025-09-14)


### Features

* add pyoci chart ([4facd07](https://github.com/anza-labs/charts/commit/4facd07faee26a3de1378cf2028d60952d2126cc))


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.16.0 ([#235](https://github.com/anza-labs/charts/issues/235)) ([7352d6d](https://github.com/anza-labs/charts/commit/7352d6d3ee80377be5f5521a8031197bfb981a46))

## [1.2.2](https://github.com/anza-labs/charts/compare/lubelogger-1.2.1...lubelogger-v1.2.2) (2025-09-13)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.5.1 ([#230](https://github.com/anza-labs/charts/issues/230)) ([bcec9f1](https://github.com/anza-labs/charts/commit/bcec9f1a088cf60c79d80385d5f0f32d79df3372))

## [1.2.1](https://github.com/anza-labs/charts/compare/lubelogger-1.2.0...lubelogger-v1.2.1) (2025-08-25)


### Bug Fixes

* **lubelogger:** downgrade image to v1.4.9 ([f0eeb0b](https://github.com/anza-labs/charts/commit/f0eeb0b7005db8e6e65a060378369783150ec54a))
* **lubelogger:** manually upgrade image to 1.5.0 ([ccd2b94](https://github.com/anza-labs/charts/commit/ccd2b94613d971fb1fbc3132b93f90f20cd1bf3f))

## [1.2.0](https://github.com/anza-labs/charts/compare/lubelogger-1.1.1...lubelogger-v1.2.0) (2025-08-04)


### Features

* **glauth:** add glauth chart ([#196](https://github.com/anza-labs/charts/issues/196)) ([55ea41c](https://github.com/anza-labs/charts/commit/55ea41ce4c79aa93734b67b9c3e4594cc9f23866))

## [1.1.1](https://github.com/anza-labs/charts/compare/lubelogger-1.1.0...lubelogger-v1.1.1) (2025-08-04)


### Bug Fixes

* icons formatting ([f6d11b2](https://github.com/anza-labs/charts/commit/f6d11b2f5c4258f8f5d5fb458bfb2a79f7b15e39))


### Miscellaneous Chores

* add logo to charts ([b6225a5](https://github.com/anza-labs/charts/commit/b6225a5bad1be9f597fe5cd22553505af9ad0b18))

## [1.1.0](https://github.com/anza-labs/charts/compare/lubelogger-1.0.4...lubelogger-v1.1.0) (2025-07-28)


### Features

* **templates:** add more probe configurations ([#189](https://github.com/anza-labs/charts/issues/189)) ([17da6ca](https://github.com/anza-labs/charts/commit/17da6ca71c1a754fdb15d3db40da5a856a5ca93e))

## [1.0.4](https://github.com/anza-labs/charts/compare/lubelogger-1.0.3...lubelogger-v1.0.4) (2025-07-18)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.15.0 ([#183](https://github.com/anza-labs/charts/issues/183)) ([dd24331](https://github.com/anza-labs/charts/commit/dd2433197dce864c827b91f708f3b69add485798))

## [1.0.3](https://github.com/anza-labs/charts/compare/lubelogger-1.0.2...lubelogger-v1.0.3) (2025-07-09)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.4.9 ([#172](https://github.com/anza-labs/charts/issues/172)) ([85efabe](https://github.com/anza-labs/charts/commit/85efabec6be8d8e2d0022025953b2a26d280decd))

## [1.0.2](https://github.com/anza-labs/charts/compare/lubelogger-1.0.1...lubelogger-v1.0.2) (2025-07-08)


### Miscellaneous Chores

* **deps:** update ghcr.io/hargata/lubelogger docker tag to v1.4.8 ([#167](https://github.com/anza-labs/charts/issues/167)) ([f388251](https://github.com/anza-labs/charts/commit/f388251ff80ce93c09669951d47e8faccb55e32e))

## [1.0.1](https://github.com/anza-labs/charts/compare/lubelogger-1.0.0...lubelogger-v1.0.1) (2025-06-16)


### Miscellaneous Chores

* **deps:** update docker.io/curlimages/curl docker tag to v8.14.1 ([#150](https://github.com/anza-labs/charts/issues/150)) ([b49dc1f](https://github.com/anza-labs/charts/commit/b49dc1f4093a8dd70f27c8ceec78a5af8ff6dee0))

## 1.0.0 (2025-06-11)


### ⚠ BREAKING CHANGES

* migrate to singe volume

### Features

* migrate to singe volume ([5dd2671](https://github.com/anza-labs/charts/commit/5dd26719354e45770eba469460b980c336487426))


### Bug Fixes

* **lubelogger:** add tests scaffolding ([#125](https://github.com/anza-labs/charts/issues/125)) ([ca4f924](https://github.com/anza-labs/charts/commit/ca4f924bf2f58f0c0625972707864ba9be655400))
* **lubelogger:** remove trailing spaces ([290cf62](https://github.com/anza-labs/charts/commit/290cf62f0f8cbc95be85d95bd14cc654dae13185))


### Miscellaneous Chores

* add metadata ([#113](https://github.com/anza-labs/charts/issues/113)) ([2146f51](https://github.com/anza-labs/charts/commit/2146f512988e61e7e06863fcea6cb98ec2e125e2))
* **deps:** update ghcr.io/pocket-id/pocket-id docker tag to v0.53.0 ([#97](https://github.com/anza-labs/charts/issues/97)) ([c7e1a53](https://github.com/anza-labs/charts/commit/c7e1a533500971baea26ba5cafd63eabc6ee8fd7))
* **multi:** generated new value schemas ([5f4642a](https://github.com/anza-labs/charts/commit/5f4642a315a0785f5ce34d72f9680fb02a387204))


### Documentation

* **lubelogger:** update documentation ([21512fd](https://github.com/anza-labs/charts/commit/21512fd8cb693985dbb4652356fcb60c45a1cf85)), closes [#98](https://github.com/anza-labs/charts/issues/98)
* **lubelogger:** update readme and descriptions ([7c36752](https://github.com/anza-labs/charts/commit/7c3675285cdbd0b2656b23bd4cc53751e838a7e5))


### Continuous Integration

* move to manual change detection ([788d8d2](https://github.com/anza-labs/charts/commit/788d8d231cb1d069d68f829259bebe9693c47c3d))
