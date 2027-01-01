# Changelog

## [0.1.8](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.7...v0.1.8) (2027-01-01)


### Bug Fixes

* **ci:** merge Dependabot pull requests with RELEASE_TOKEN ([#83](https://github.com/alrayyes/scaffold-nix-package/issues/83)) ([c1fa626](https://github.com/alrayyes/scaffold-nix-package/commit/c1fa62648bfac44a34ceb8ce10d5dffa57c5efe6))

## [0.1.7](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.6...v0.1.7) (2026-12-04)


### Bug Fixes

* **ci:** keep tool image pins outside .github/ ([#60](https://github.com/alrayyes/scaffold-nix-package/issues/60)) ([b887c2d](https://github.com/alrayyes/scaffold-nix-package/commit/b887c2dd84e7dfba83722c51b0372cbded5f8895))

## [0.1.6](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.5...v0.1.6) (2026-11-30)


### Bug Fixes

* **ci:** check main after a Dependabot merge ([#51](https://github.com/alrayyes/scaffold-nix-package/issues/51)) ([89d1d28](https://github.com/alrayyes/scaffold-nix-package/commit/89d1d2897504065044f2a7d6fecfb7b8cabf023e)), closes [#50](https://github.com/alrayyes/scaffold-nix-package/issues/50)

## [0.1.5](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.4...v0.1.5) (2026-10-28)


### Bug Fixes

* **ci:** stop release-auto-merge cancelling its own labeled run ([#38](https://github.com/alrayyes/scaffold-nix-package/issues/38)) ([464eef4](https://github.com/alrayyes/scaffold-nix-package/commit/464eef4e21ae7b5ebd43b18dc700976b35afa814))

## [0.1.4](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.3...v0.1.4) (2026-10-09)


### Bug Fixes

* **hooks:** run statix and deadnix only at pre-push ([45e7235](https://github.com/alrayyes/scaffold-nix-package/commit/45e7235044c11ab1ef55e6cf219f3fc85f2e2cf2))
* **hooks:** run statix and deadnix only at pre-push ([2de838c](https://github.com/alrayyes/scaffold-nix-package/commit/2de838c37bdf40e076c440380a5cb5a5b2b56f6b))

## [0.1.3](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.2...v0.1.3) (2026-09-10)


### Bug Fixes

* **ci:** trigger release-auto-merge on labeled, not just opened ([#16](https://github.com/alrayyes/scaffold-nix-package/issues/16)) ([57adc54](https://github.com/alrayyes/scaffold-nix-package/commit/57adc54bb202d4b9875428d8b6d93c53ede81efd)), closes [#15](https://github.com/alrayyes/scaffold-nix-package/issues/15)

## [0.1.2](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.1...v0.1.2) (2026-09-09)


### Bug Fixes

* **deps:** downgrade bun.lock to lockfileVersion 1 for Dependabot ([#12](https://github.com/alrayyes/scaffold-nix-package/issues/12)) ([64868b5](https://github.com/alrayyes/scaffold-nix-package/commit/64868b5e36e3e7b5545f86a4503597e536a02a8b))

## [0.1.1](https://github.com/alrayyes/scaffold-nix-package/compare/v0.1.0...v0.1.1) (2026-09-02)


### Bug Fixes

* **ci:** require actual status checks on main, plus the hook fix that unblocked pushing it ([#6](https://github.com/alrayyes/scaffold-nix-package/issues/6)) ([baf5c6d](https://github.com/alrayyes/scaffold-nix-package/commit/baf5c6d7ac3d5ce8b547b705bc41bfaaaedbb697)), closes [#5](https://github.com/alrayyes/scaffold-nix-package/issues/5)

## 0.1.0 (2026-08-29)


### Features

* bootstrap the nix packaging scaffold ([2696a4d](https://github.com/alrayyes/scaffold-nix-package/commit/2696a4dd8d1cd711aa69871a486df5a66026d499))


### Bug Fixes

* **ci:** install Nix on the runner instead of a container ([799c4c0](https://github.com/alrayyes/scaffold-nix-package/commit/799c4c062e61209b4cdb1f51a18715d0769951f8))
* **release:** pin the first release to 0.1.0 ([1295e85](https://github.com/alrayyes/scaffold-nix-package/commit/1295e85dd1c27c52422353220976b560b622b0e7))
