## [1.0.1-rc.2](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.1-rc.1...v1.0.1-rc.2) (2026-12-29)


### Bug Fixes

* **esphome:** port microphone ADC to adc_oneshot for ESP-IDF 6 ([5507aca](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/5507acae826ff0c7e52e96c80e171d5f1757dc6d))

## [1.0.1-rc.1](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0...v1.0.1-rc.1) (2026-12-04)


### Bug Fixes

* **elekswfd:** build against ESPHome 2026.11 API strings ([139229d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/139229d5a288943190d870a286c7794d90139f5e))

# 1.0.0 (2026-04-21)


### Bug Fixes

* Add esbuild & disable code splitting ([b8b7d87](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/b8b7d872da4dd97d6c8d53742dc85a134fb6f1b6))
* Add Inno Setup installer & release summaries ([e27b2b6](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/e27b2b6f9fce58a247965b0998ef4a8457d82e33))
* Add new-version outputs and release summaries ([349463d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/349463d15f9132f95839c3854335c5f102cdda58))
* Add Node types to tsconfig ([a1c502d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/a1c502d59f069243989763e4b25100f40dd93db3))
* correct focus of flicker & global play count ([67ffa12](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/67ffa125c5c9c2d779dafd1febe46e0f6e56fcac))
* correct positions of LEDs 4-11 in logo ([af71458](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/af71458414b980cbf7b06317944da36af70196f6))
* don't flicker highest value LED in bar graphs ([47a568e](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/47a568e89d88bbd9ecd077eb4aaab24592244045))
* fix global animation count saving ([69491a3](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/69491a39df6e6c311b565c7dfc8aa35dc277a631))
* fix letter d artifact ([28393bb](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/28393bbc5d82bf57e54730a1823f89b655a5a42e))
* Handle global GIF play count sensor & callbak ([3d8eec1](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/3d8eec1ff5272872279ce81589fc86379d6af51b))
* Include built HA card in release artifacts ([65b48e3](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/65b48e3f029e2d80f685e6e740b2e4bf5d418752))
* update border LED corners ([5d297cd](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/5d297cd51565cfa648ec3147356bbc974da0f254))
* Use HA service call, handle blank upper text ([9043c1a](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9043c1a344b3be49d8b0d368f2c9cfd9fa25be1a))


### Features

* Add --shutdown mode for sending zeros ([b4160a9](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/b4160a93c3c4c797715d8483f40c0bbca2f27246))
* Add code signing script and release steps ([9e1fb32](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9e1fb3260ea9b67ab0db492fcce9e91d80bf2efa))
* Add configurable AIDA sensors & log rotation ([0b03354](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/0b03354ae4299e924094a60df6b6f75094c43eea))
* Add EleksMaker Lovelace card ([13b5a11](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/13b5a1199c00a5cf2db67b91cb5c1025ae61419f))
* Add EleksWFD component and display logic ([7dfe906](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7dfe9065b92951366c16891ae5a41849f15954b6))
* add flicker feature to logo ([9ca3cae](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9ca3caece3ea5ff1ae2cb7f6a9d102e772fda379))
* Add GIF play-count prefix and support ([a13cf7b](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/a13cf7be3f6613322c2ae1192bb930cde45e4d1d))
* Add GIF renderer, images, and editor layout ([cb53f57](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/cb53f57403122abebc644638bb0c5e9ae76bda89))
* Add HA helpers creator and use helpers ([43d8099](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/43d80992fecae6b2cba7f790e1d315a1ee8d6b3c))
* add lower text to override the clock ([76d3314](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/76d33148fafa138c0aa17bb2af651994654850e5))
* Add preset converter; improve editor perf ([7b60f81](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7b60f81d82f59c3b46307575ba516db8aca8393e))
* add upper text sensor and OTA indication ([97b94d1](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/97b94d1de3d28db001a37b8fb89fba0414fb3691))
* better lines in HA and add CLI animate ([562c658](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/562c658f2dccd70f823379c502e280d196466880))
* Init project with base files and configs ([04c57db](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/04c57db9bf7bfeb126338038ba82c27fc2fa05b6))
* self destruct gif, presets & flicker rate ([c83dd6c](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/c83dd6cf9cf0e054f8cb87ca2c48ba2b07384d2f))
* support HA based animation strings ([61d1bb7](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/61d1bb76c5ee4880658fad179a120d983b8db193))
* support multiple present gifs for automation ([d4e526a](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/d4e526a303352d2559a1c435250f3abbe44ed928))
* update flicker setting to flicker anything ([7275d7d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7275d7d074a5ef45b8df1ead47aef121c1bd20ee))
* versioning and booting improvements ([018c1fa](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/018c1fa50d62c25fa31419d3ad35a53a4f97a1d2))

# [1.0.0-rc.22](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.21...v1.0.0-rc.22) (2026-04-21)


### Bug Fixes

* Add esbuild & disable code splitting ([b8b7d87](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/b8b7d872da4dd97d6c8d53742dc85a134fb6f1b6))
* Add Node types to tsconfig ([a1c502d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/a1c502d59f069243989763e4b25100f40dd93db3))

# [1.0.0-rc.21](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.20...v1.0.0-rc.21) (2026-04-18)


### Features

* versioning and booting improvements ([018c1fa](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/018c1fa50d62c25fa31419d3ad35a53a4f97a1d2))

# [1.0.0-rc.20](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.19...v1.0.0-rc.20) (2026-04-17)


### Bug Fixes

* don't flicker highest value LED in bar graphs ([47a568e](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/47a568e89d88bbd9ecd077eb4aaab24592244045))
* Handle global GIF play count sensor & callbak ([3d8eec1](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/3d8eec1ff5272872279ce81589fc86379d6af51b))

# [1.0.0-rc.19](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.18...v1.0.0-rc.19) (2026-04-17)


### Bug Fixes

* update border LED corners ([5d297cd](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/5d297cd51565cfa648ec3147356bbc974da0f254))

# [1.0.0-rc.18](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.17...v1.0.0-rc.18) (2026-04-17)


### Bug Fixes

* correct focus of flicker & global play count ([67ffa12](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/67ffa125c5c9c2d779dafd1febe46e0f6e56fcac))

# [1.0.0-rc.17](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.16...v1.0.0-rc.17) (2026-04-17)


### Bug Fixes

* fix global animation count saving ([69491a3](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/69491a39df6e6c311b565c7dfc8aa35dc277a631))

# [1.0.0-rc.16](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.15...v1.0.0-rc.16) (2026-04-16)


### Features

* Add preset converter; improve editor perf ([7b60f81](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7b60f81d82f59c3b46307575ba516db8aca8393e))

# [1.0.0-rc.15](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.14...v1.0.0-rc.15) (2026-04-16)


### Features

* Add GIF play-count prefix and support ([a13cf7b](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/a13cf7be3f6613322c2ae1192bb930cde45e4d1d))

# [1.0.0-rc.14](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.13...v1.0.0-rc.14) (2026-04-16)


### Features

* Add GIF renderer, images, and editor layout ([cb53f57](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/cb53f57403122abebc644638bb0c5e9ae76bda89))

# [1.0.0-rc.13](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.12...v1.0.0-rc.13) (2026-04-16)


### Features

* better lines in HA and add CLI animate ([562c658](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/562c658f2dccd70f823379c502e280d196466880))

# [1.0.0-rc.12](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.11...v1.0.0-rc.12) (2026-04-16)


### Bug Fixes

* Use HA service call, handle blank upper text ([9043c1a](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9043c1a344b3be49d8b0d368f2c9cfd9fa25be1a))

# [1.0.0-rc.11](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.10...v1.0.0-rc.11) (2026-04-16)


### Features

* self destruct gif, presets & flicker rate ([c83dd6c](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/c83dd6cf9cf0e054f8cb87ca2c48ba2b07384d2f))

# [1.0.0-rc.10](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.9...v1.0.0-rc.10) (2026-04-16)


### Features

* support multiple present gifs for automation ([d4e526a](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/d4e526a303352d2559a1c435250f3abbe44ed928))

# [1.0.0-rc.9](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.8...v1.0.0-rc.9) (2026-04-16)


### Bug Fixes

* Include built HA card in release artifacts ([65b48e3](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/65b48e3f029e2d80f685e6e740b2e4bf5d418752))

# [1.0.0-rc.8](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.7...v1.0.0-rc.8) (2026-04-16)


### Features

* Add EleksMaker Lovelace card ([13b5a11](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/13b5a1199c00a5cf2db67b91cb5c1025ae61419f))

# [1.0.0-rc.7](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.6...v1.0.0-rc.7) (2026-04-16)


### Bug Fixes

* correct positions of LEDs 4-11 in logo ([af71458](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/af71458414b980cbf7b06317944da36af70196f6))
* fix letter d artifact ([28393bb](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/28393bbc5d82bf57e54730a1823f89b655a5a42e))


### Features

* add flicker feature to logo ([9ca3cae](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9ca3caece3ea5ff1ae2cb7f6a9d102e772fda379))
* Add HA helpers creator and use helpers ([43d8099](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/43d80992fecae6b2cba7f790e1d315a1ee8d6b3c))
* add lower text to override the clock ([76d3314](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/76d33148fafa138c0aa17bb2af651994654850e5))
* add upper text sensor and OTA indication ([97b94d1](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/97b94d1de3d28db001a37b8fb89fba0414fb3691))
* support HA based animation strings ([61d1bb7](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/61d1bb76c5ee4880658fad179a120d983b8db193))
* update flicker setting to flicker anything ([7275d7d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7275d7d074a5ef45b8df1ead47aef121c1bd20ee))

# [1.0.0-rc.6](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.5...v1.0.0-rc.6) (2026-04-11)


### Features

* Add code signing script and release steps ([9e1fb32](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/9e1fb3260ea9b67ab0db492fcce9e91d80bf2efa))

# [1.0.0-rc.5](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.4...v1.0.0-rc.5) (2026-04-11)


### Features

* Add --shutdown mode for sending zeros ([b4160a9](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/b4160a93c3c4c797715d8483f40c0bbca2f27246))

# [1.0.0-rc.4](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.3...v1.0.0-rc.4) (2026-04-11)


### Features

* Add configurable AIDA sensors & log rotation ([0b03354](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/0b03354ae4299e924094a60df6b6f75094c43eea))

# [1.0.0-rc.3](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.2...v1.0.0-rc.3) (2026-04-11)


### Bug Fixes

* Add new-version outputs and release summaries ([349463d](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/349463d15f9132f95839c3854335c5f102cdda58))

# [1.0.0-rc.2](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/compare/v1.0.0-rc.1...v1.0.0-rc.2) (2026-04-11)


### Bug Fixes

* Add Inno Setup installer & release summaries ([e27b2b6](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/e27b2b6f9fce58a247965b0998ef4a8457d82e33))

# 1.0.0-rc.1 (2026-04-11)


### Features

* Add EleksWFD component and display logic ([7dfe906](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/7dfe9065b92951366c16891ae5a41849f15954b6))
* Init project with base files and configs ([04c57db](https://github.com/pcnate/home-assistant-eleksmaker-wfd1/commit/04c57db9bf7bfeb126338038ba82c27fc2fa05b6))
