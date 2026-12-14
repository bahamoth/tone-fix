# Changelog

## [1.6.0](https://github.com/bahamoth/tone-fix/compare/v1.5.0...v1.6.0) (2026-12-14)


### Features

* ban metaphorical titles (두 얼굴) and unsupported emphasis words (매우 중요하다) with detection ([4c4fe3e](https://github.com/bahamoth/tone-fix/commit/4c4fe3ef314918caa5feb7fc0d43defc4347ea6d))

## [1.5.0](https://github.com/bahamoth/tone-fix/compare/v1.4.1...v1.5.0) (2026-11-23)


### Features

* ban metaphorical '축' (두 축, 속도 축) as §8.17 with deterministic detection ([f2d812c](https://github.com/bahamoth/tone-fix/commit/f2d812cdcb7f8e4887bee637a3ade4dbce9a40f0))
* scope rules by evidence, extend §8.16 to category names, read a project glossary from .tone-fix/glossary.md ([8cddd65](https://github.com/bahamoth/tone-fix/commit/8cddd657f0230b2e7dffe3d49f164ffda9e5eb59))

## [1.4.1](https://github.com/bahamoth/tone-fix/compare/v1.4.0...v1.4.1) (2026-10-16)


### Bug Fixes

* skip anchors without content words in sentence_sheet restatement check ([1120ce5](https://github.com/bahamoth/tone-fix/commit/1120ce53ab990a975911f330ca9e71041d1ccfad))


### Documentation

* align README with implementation and apply tone-fix ([64f2103](https://github.com/bahamoth/tone-fix/commit/64f210339f2b2b94a20974e096def2fe0528f093))

## [1.4.0](https://github.com/bahamoth/tone-fix/compare/v1.3.0...v1.4.0) (2026-10-16)


### Features

* add §12 context reading stage (2c) and independent review for non-pattern AI phrasing ([0d9cd86](https://github.com/bahamoth/tone-fix/commit/0d9cd8635ad9d359b3a7fe08192092dae06aef67))

## [1.3.0](https://github.com/bahamoth/tone-fix/compare/v1.2.0...v1.3.0) (2026-09-15)


### Features

* add §8.16 loanword literal-translation rule and §10.5 list-intro count sentence detector ([49452ca](https://github.com/bahamoth/tone-fix/commit/49452cad4cd9a5356b31dcc3e06cf693cc585cd2))

## [1.2.0](https://github.com/bahamoth/tone-fix/compare/v1.1.0...v1.2.0) (2026-09-09)


### Features

* 3-stage tone-fix pipeline with check scripts; add §8.10–8.15, §10–11 rules and MD report eval ([d0c778e](https://github.com/bahamoth/tone-fix/commit/d0c778ef761947337a66cd1aa2738cbaaa3054a7))


### Documentation

* update README with new sections, usage, and SKILL.md links ([47e0a4d](https://github.com/bahamoth/tone-fix/commit/47e0a4d1a434ce8620c8bae3fdf27e79fb8af465))

## [1.1.0](https://github.com/bahamoth/tone-fix/compare/v1.0.2...v1.1.0) (2026-09-02)


### Features

* add §9.1 structural detector and orphan-fragment exception ([7d37de1](https://github.com/bahamoth/tone-fix/commit/7d37de1a3201e0d9c5b0b9997cdf0bcfc7ba1547))

## [1.0.2](https://github.com/bahamoth/tone-fix/compare/v1.0.1...v1.0.2) (2026-09-01)


### Documentation

* add 8.8–8.9 tone rules; update grep checks ([1b6a999](https://github.com/bahamoth/tone-fix/commit/1b6a9995b71ee1974458526d19a865e1a7c2f639))

## [1.0.1](https://github.com/bahamoth/tone-fix/compare/v1.0.0...v1.0.1) (2026-08-07)


### Documentation

* add 8.6–8.7 tone rules; update grep checks ([2d04cd5](https://github.com/bahamoth/tone-fix/commit/2d04cd52fde6dc4105a9154fdd3911d35170aa1d))
* update README wording, modify clone path, remove config ([98058a3](https://github.com/bahamoth/tone-fix/commit/98058a388470cad370b4448f5f05abe0d724db1b))
