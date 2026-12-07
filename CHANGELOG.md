## [5.0.1](https://github.com/BioMotionLab/TUX/compare/release/5.0.0...release/5.0.1) (2026-12-07)


### Bug Fixes

* remove editor-only using lines from Session.cs ([70a4c71](https://github.com/BioMotionLab/TUX/commit/70a4c7194f4b6e4921ade334c90aef55500dfe85))

# [5.0.0](https://github.com/BioMotionLab/TUX/compare/release/4.0.6...release/5.0.0) (2024-05-22)


### Bug Fixes

* added an updater tool to help users with old settings file update it automatically. ([c794894](https://github.com/BioMotionLab/TUX/commit/c794894065bea6a033e120e6dba842a79934799a))
* deleted old installData.json ([b3a6eac](https://github.com/BioMotionLab/TUX/commit/b3a6eac765c885acc388ee216bf221e56c738af4))
* filename capitalization ([d0979b6](https://github.com/BioMotionLab/TUX/commit/d0979b6ac13eb627f2765bc5397d6d9596927aa4))
* moved logic for default file locations settings to only trigger when needed. ([53f32e9](https://github.com/BioMotionLab/TUX/commit/53f32e96a1bbf03d65da361bb2768ba6dc281d9e))


### Documentation

* added text popup for new version 5.0.0 ([90b0222](https://github.com/BioMotionLab/TUX/commit/90b02220a30552d31fe5ef8eae9dc88d91b08197))


### BREAKING CHANGES

* FileLocationSettings are now scriptable objects

Users must update their ExperimentSettings assets to link to FileLocationSettings asset. A default asset is provided in the package.

## [4.0.6](https://github.com/BioMotionLab/TUX/compare/release/4.0.5...release/4.0.6) (2024-02-24)


### Bug Fixes

* try injecting access token to git global config ([a8c7ee1](https://github.com/BioMotionLab/TUX/commit/a8c7ee1a2896314e51f57064ac8c43969bd65a87))

## [4.0.5](https://github.com/BioMotionLab/TUX/compare/release/4.0.4...release/4.0.5) (2024-02-24)


### Bug Fixes

* Update semantic_release.yml with logs and more tokens ([511af23](https://github.com/BioMotionLab/TUX/commit/511af233cfbf99e7b6683c0a2cfb0e98154c27ea))

## [4.0.4](https://github.com/BioMotionLab/TUX/compare/release/4.0.3...release/4.0.4) (2024-02-24)


### Bug Fixes

* another workflow trigger ([a05a953](https://github.com/BioMotionLab/TUX/commit/a05a953810cba77e9340d27d1e7f1ecd96924c55))

## [4.0.3](https://github.com/BioMotionLab/TUX/compare/release/4.0.2...release/4.0.3) (2024-02-24)


### Bug Fixes

* trigger another workflow run manually ([137519a](https://github.com/BioMotionLab/TUX/commit/137519a86ede3d763df850c67009ab9d3ed23785))

## [4.0.2](https://github.com/BioMotionLab/TUX/compare/release/4.0.1...release/4.0.2) (2024-02-24)


### Bug Fixes

* trigger new release manually to test workflow ([7333553](https://github.com/BioMotionLab/TUX/commit/7333553aa714122e0cca23dfe562bdae75efbcde))

## [4.0.1](https://github.com/BioMotionLab/TUX/compare/release/4.0.0...release/4.0.1) (2024-02-24)


### Bug Fixes

* catch corrupt json ([0c8be33](https://github.com/BioMotionLab/TUX/commit/0c8be334525ec9a94aede7db986e81737ae037cb))
* corrected the displayed trial and block numbers in the runner panel ([c8848ae](https://github.com/BioMotionLab/TUX/commit/c8848ae8d589988f2037c895d9d49477a8381773))
* Update semantic_release.yml ([b777906](https://github.com/BioMotionLab/TUX/commit/b777906c433cbdf26b4882154bcc95316e26ea52))

# [4.0.0](https://github.com/BioMotionLab/TUX/compare/release/3.0.0...release/4.0.0) (2022-07-13)


### Bug Fixes

* build errors due to editor namespaces ([90d82ea](https://github.com/BioMotionLab/TUX/commit/90d82eaa007a6c9c7ec69553ba6edefb1696c8bc))


* Merge branch 'master' of https://github.com/BioMotionLab/TUX ([7e1672c](https://github.com/BioMotionLab/TUX/commit/7e1672ccb5264578e324713adcf1a7001bee9db0))


### BREAKING CHANGES

* 3.0 release
  chore(release): 2.2.0 [skip ci]
  docs: added info about bmlTUX project settings, and added standlone vr page to sidebar
  docs: standalone vr
  chore: Prep for major release
  feat: added continuous data recorder
  feat: Fixed some docs and added section on continuous data
  fix: pregenerated trial tables conflict with debug mode
  docs: clarity edits and updates from older versions
  chore(release): 2.1.0 [skip ci]
  feat: can change color of debug logs in project settings
  feat: Recorder package major addition
  Fixed Custom Design File Location and Validation
  Modified OutputFolder base path to use FileLocationSettings
  Fixed Unaligned Design File Panel
  chore(deps): bump shelljs from 0.8.4 to 0.8.5 in /doc_projects/website
  chore(deps): bump prismjs from 1.23.0 to 1.25.0 in /doc_projects/website
  chore(deps): bump path-parse in /doc_projects/website
  chore(deps): bump url-parse from 1.5.1 to 1.5.3 in /doc_projects/website
  ...

# [3.0.0](https://github.com/BioMotionLab/TUX/compare/release/2.2.0...release/3.0.0) (2022-03-05)


* Merge branch 'dev' ([d05c2d5](https://github.com/BioMotionLab/TUX/commit/d05c2d58e1b603039beaf1038d31fea00f47f13e))


### BREAKING CHANGES

* 3.0 release

# [2.2.0](https://github.com/BioMotionLab/TUX/compare/release/2.1.0...release/2.2.0) (2022-03-05)


### Bug Fixes

* pregenerated trial tables conflict with debug mode ([44efa38](https://github.com/BioMotionLab/TUX/commit/44efa38f598b3cd87179e41d9798dd0104668b39))


### Features

* added continuous data recorder ([3e13233](https://github.com/BioMotionLab/TUX/commit/3e132337204ea23928aefb6e38900695a715eddb))
* can change color of debug logs in project settings ([5b4bb0e](https://github.com/BioMotionLab/TUX/commit/5b4bb0e6c31a0997894f43eb61951607ea0e6528))
* Fixed some docs and added section on continuous data ([f6c25f5](https://github.com/BioMotionLab/TUX/commit/f6c25f5d5696aac36bdca0e1bf3942bc64632d4b))
* Recorder package major addition ([eb5090b](https://github.com/BioMotionLab/TUX/commit/eb5090bbd8bd26ae0f329023fe7914b0e707654e))

# [2.1.0](https://github.com/BioMotionLab/TUX/compare/release/2.0.2...release/2.1.0) (2022-02-13)


### Bug Fixes

* adjusting UI namespaces ([ee56933](https://github.com/BioMotionLab/TUX/commit/ee56933d3e8f69a22c55c6ef1504627f4684047f))
* cleaned up tableviewer namespace ([3fd9f42](https://github.com/BioMotionLab/TUX/commit/3fd9f422f3bf6dd4b357d608141cc43d772bdd0a))
* pass on editor namespaces ([300d8c3](https://github.com/BioMotionLab/TUX/commit/300d8c3109453288490ea31042c075f2651de36e))
* pass on managers namespace ([bb99023](https://github.com/BioMotionLab/TUX/commit/bb990238f790324f0d8bcbfa36303fe57aef37c6))
* pass on settings namespaces ([9adb434](https://github.com/BioMotionLab/TUX/commit/9adb43405cec611168bd6cc6032b14dfb0fd1f50))
* pass on utilities namespaces ([ff64527](https://github.com/BioMotionLab/TUX/commit/ff64527680bdf86483d72e8f5a2bf8692fd74c81))
* renamed base bmlTUX namespaces ([b31cda2](https://github.com/BioMotionLab/TUX/commit/b31cda2a1ebf7a36574eb97dd9e9fe58ef259a38))


### Features

* added menu item for project compatibility settings and API ([aa690bb](https://github.com/BioMotionLab/TUX/commit/aa690bb9f83b90d50d4a9ff77ac38b9718df2a90))

## [2.0.2](https://github.com/BioMotionLab/TUX/compare/release/2.0.1...release/2.0.2) (2021-05-25)


### Bug Fixes

* improved settings workflow, and adjusted helper tool to match ([a26f874](https://github.com/BioMotionLab/TUX/commit/a26f874c9f1f6f0415c3c814a4e705a1c929e774))

## [2.0.1](https://github.com/BioMotionLab/TUX/compare/release/2.0.0...release/2.0.1) (2021-05-20)


### Bug Fixes

* package search now searches all packages, not just unity ones. ([de991bb](https://github.com/BioMotionLab/TUX/commit/de991bbf5f9d0d6a89093df0f84a97c9b7dd0f7a))

# [2.0.0](https://github.com/BioMotionLab/TUX/compare/release/1.0.9...release/2.0.0) (2021-05-20)


### Bug Fixes

* better error when creating block config file with no block variables defined ([e5d3516](https://github.com/BioMotionLab/TUX/commit/e5d3516c8819580e0da4eea5ca702be2be3e88cc))
* Improved warning message when no custom scripts defined ([dce89ef](https://github.com/BioMotionLab/TUX/commit/dce89ef10cb8487f9a3c3caf9991109ac08d393c))
* Manual Block order bugs ([03de3f2](https://github.com/BioMotionLab/TUX/commit/03de3f21a0491f7771f476549c1d664645b0a553))


### BREAKING CHANGES

* Unfortunately, this will break any projects currently using custom orders.

You'll need to delete the old Block order files and redo the custom order files to adopt the new version.

## [1.0.9](https://github.com/BioMotionLab/TUX/compare/release/1.0.8...release/1.0.9) (2020-11-02)


### Bug Fixes

* Possible error on variable deletion ([ae5ef25](https://github.com/BioMotionLab/TUX/commit/ae5ef2565ad1faac1e966834cb0dd1c3b12f2424))

## [1.0.8](https://github.com/BioMotionLab/TUX/compare/release/1.0.7...release/1.0.8) (2020-10-28)


### Bug Fixes

* UI camera now targets display (none) ([d9a4d4b](https://github.com/BioMotionLab/TUX/commit/d9a4d4bd10ec53db5959247afe05b15910f5dfc1))

## [1.0.7](https://github.com/BioMotionLab/TUX/compare/release/1.0.6...release/1.0.7) (2020-09-24)


### Bug Fixes

* attempted fix for irregular bug when variable deleted ([57a380a](https://github.com/BioMotionLab/TUX/commit/57a380ad43f605f28cad3b04e7b789a849cacc2a))

## [1.0.6](https://github.com/BioMotionLab/TUX/compare/release/1.0.5...release/1.0.6) (2020-09-22)


### Bug Fixes

* variable deletion errors, design file creation right click menu ([f2a6577](https://github.com/BioMotionLab/TUX/commit/f2a6577d5153ed4728c3dfe46b8255ae88216f05))

## [1.0.5](https://github.com/BioMotionLab/TUX/compare/release/1.0.4...release/1.0.5) (2020-09-22)


### Bug Fixes

* updated semver ([9d8def0](https://github.com/BioMotionLab/TUX/commit/9d8def007375837d242152021804ee226fcd9c70))
* updated workflow ([d0a58c8](https://github.com/BioMotionLab/TUX/commit/d0a58c811abe4321ce9c80af0d745039b915e13d))

## [1.0.4](https://github.com/BioMotionLab/TUX/compare/release/1.0.3...release/1.0.4) (2020-09-22)


### Bug Fixes

* readme ([70dcc01](https://github.com/BioMotionLab/TUX/commit/70dcc01c3a9be75669cd336039a050a0d90cc720))

## [1.0.3](https://github.com/BioMotionLab/TUX/compare/release/1.0.2...release/1.0.3) (2020-09-22)


### Bug Fixes

* prepare for release ([b25850b](https://github.com/BioMotionLab/TUX/commit/b25850bd77821de5bddf152191bac613419c7594))

## [1.0.2](https://github.com/BioMotionLab/TUX/compare/release/1.0.1...release/1.0.2) (2020-09-22)


### Bug Fixes

* installation instructions ([adce89c](https://github.com/BioMotionLab/TUX/commit/adce89ce7c3cc01c6b672f641050497cfc8f7d0e))

# 1.0.0 (2020-09-22)


### Features

* updated design UI ([93d3d57](https://github.com/BioMotionLab/TUX/commit/93d3d575483f3f8305d729f221b287d0a9147d97))
