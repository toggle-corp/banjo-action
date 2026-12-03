# Changelog

## [v0.6.0](https://github.com/toggle-corp/banjo-action/compare/v0.5.1..v0.6.0) - 2026-12-03
### Changes:

#### 🚀  Features

- *(commit-lint)* [**breaking**] Check conventional commits with commitizen ([#8](https://github.com/toggle-corp/banjo-action/issues/8)) - ([1994f59](https://github.com/toggle-corp/banjo-action/commit/1994f596b34ad93cd1bb2a93f1f7b6597d4255bc))

#### 🐛 Bug Fixes

- *(ci)* Show helm push errors in the job log ([#7](https://github.com/toggle-corp/banjo-action/issues/7)) - ([e241218](https://github.com/toggle-corp/banjo-action/commit/e241218e57e1dcf97a9c7aa3d4771f17aab50568))
- *(ci)* [**breaking**] Run git-cliff commands when rendering release notes ([#6](https://github.com/toggle-corp/banjo-action/issues/6)) - ([cd0a7ba](https://github.com/toggle-corp/banjo-action/commit/cd0a7ba77bd6363aef7544b9871d270d03cf3aea))

### 🍻 Pull Requests (2)
- (#6) [Fix(ci): run git-cliff commands when rendering release notes](https://github.com/toggle-corp/banjo-action/pull/6)
- (#7) [Fix(ci): show helm push errors in the job log](https://github.com/toggle-corp/banjo-action/pull/7)


## [v0.5.1](https://github.com/toggle-corp/banjo-action/compare/v0.4.0..v0.5.1) - 2026-10-28
### Changes:

#### 🚀  Features

- Make the submodule checkout mode configurable - ([60dd6b2](https://github.com/toggle-corp/banjo-action/commit/60dd6b22af9b3969fe311d0c565542aac9f18894))

#### 🐛 Bug Fixes

- *(pre-commit)* Remove unwanted setup-python - ([9996c37](https://github.com/toggle-corp/banjo-action/commit/9996c3734ea1ea9b05f1acb8c6a43a026f1ee60c))


## [v0.4.0](https://github.com/toggle-corp/banjo-action/compare/v0.3.0..v0.4.0) - 2026-08-14
### Changes:

#### 🚀  Features

- Configure Helm version - ([c803b70](https://github.com/toggle-corp/banjo-action/commit/c803b7027aa96c98c5be9b30328a5de27fd0b6d4))


## [v0.3.0](https://github.com/toggle-corp/banjo-action/compare/v0.1.1..v0.3.0) - 2026-08-07
### Changes:

#### 🚀  Features

- *(docker)* Optional Codecov coverage upload - ([170ef51](https://github.com/toggle-corp/banjo-action/commit/170ef51dfd7dab6edfb4ead6ffa0f97fdfa23718))
- *(helm)* Inject build/git provenance as ingress annotations - ([38b3d65](https://github.com/toggle-corp/banjo-action/commit/38b3d65e977d7dab8216b1411b586ae58fc099e1))

#### 🐛 Bug Fixes

- *(helm)* Make PR provenance lookup work and fail visibly - ([4768226](https://github.com/toggle-corp/banjo-action/commit/4768226468a8bdbf954e196dc2950d292d720ce7))
- Throw error on makemigrations issue - ([f6e9d43](https://github.com/toggle-corp/banjo-action/commit/f6e9d433e2126634ce8c469c85e157648b035ee9))


## [v0.1.1](https://github.com/toggle-corp/banjo-action/compare/v0.1.0..v0.1.1) - 2026-05-05
### Changes:

#### 🐛 Bug Fixes

- *(pre-commit)* Use python 3.13 + pre-commit v4 to fix ruff/pyproject error ([#4](https://github.com/toggle-corp/banjo-action/issues/4)) - ([d3ca682](https://github.com/toggle-corp/banjo-action/commit/d3ca68291a05e784c73bd46f5d821151bb5fe50c))
- Release parsing issue - ([5d0d3ae](https://github.com/toggle-corp/banjo-action/commit/5d0d3ae9c0b59cd555849d75c64d6840c53ea1ba))

### 🍻 Pull Requests (1)
- (#4) [Fix(pre-commit): use Python 3.13 + pre-commit v4 to fix pre-commit error](https://github.com/toggle-corp/banjo-action/pull/4)


## [v0.1.0](https://github.com/toggle-corp/banjo-action/compare/v0.1.0-dev0..v0.1.0) - 2026-04-07
### Changes:

#### 🚀  Features

- Use toggle-corp pre-commit-action fork - ([51f4788](https://github.com/toggle-corp/banjo-action/commit/51f4788c5507b4724bf0c7ff7c0af50609f14792))
- Add github release support to pipeline - ([2ac6fd4](https://github.com/toggle-corp/banjo-action/commit/2ac6fd445a5c118298a1ee0c7aaec55017b52c90))

#### 📚 Documentation

- Update TODO - ([24e84b5](https://github.com/toggle-corp/banjo-action/commit/24e84b59370cc6c4dd9c0af1beba40beff5b0b8d))


## [v0.1.0-dev0] - 2026-03-23
### Changes:

#### 🚀  Features

- *(action)* Setup action for django projects - ([ab79be6](https://github.com/toggle-corp/banjo-action/commit/ab79be6b11414041ccbbb319d22b4c9fcc1e6418))
- *(workflow)* Add helm publish workflow - ([ecadccd](https://github.com/toggle-corp/banjo-action/commit/ecadccdee1223bd6837ddffcf5e2bded8e073b5e))
- Add git lint - ([aa3b6b3](https://github.com/toggle-corp/banjo-action/commit/aa3b6b33b2391c2e96da1b17002dd3a7c29ec70b))
- Add pre-commit checks - ([443ed15](https://github.com/toggle-corp/banjo-action/commit/443ed15bdab1f33deab5ce50557e8b148d584bdc))
- Integrate with fugit - ([463955b](https://github.com/toggle-corp/banjo-action/commit/463955b990cfe1ab3a187db08345312f25335b4a))

#### 🐛 Bug Fixes

- Cliff default branch - ([7d758bf](https://github.com/toggle-corp/banjo-action/commit/7d758bf67bec325bc78eaf1af212e0eee29c45c5))

#### Refac

- Merge workflows - ([5dd3d25](https://github.com/toggle-corp/banjo-action/commit/5dd3d25535fbbee13c937539668e468349791dd8))

### 🍻 Pull Requests (1)
- (#1) [Feat/workflow updates risk](https://github.com/toggle-corp/banjo-action/pull/1)

### :tada: New Contributors (1)

- [@thenav56](https://github.com/thenav56) made their first contribution

<!-- generated by git-cliff -->
