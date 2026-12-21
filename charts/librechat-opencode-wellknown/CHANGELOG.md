# Changelog

## [3.0.0](https://github.com/ADORSYS-GIS/ai-helm/compare/librechat-opencode-wellknown-v2.2.1...librechat-opencode-wellknown-v3.0.0) (2026-12-21)


### ⚠ BREAKING CHANGES

* **librechat-opencode-wellknown:** remove the OpenCode v1 bridge (ADR-0142) ([#1198](https://github.com/ADORSYS-GIS/ai-helm/issues/1198))
* **librechat-opencode-wellknown:** the catalog key `reasoningEffortHigh` is removed and the `thinking` variant id disappears. A catalog still carrying `reasoningEffortHigh` fails to render; publish this chart before switching the catalog to `reasoningLevels`.
* **librechat-opencode-wellknown:** every gateway user logs in once after this is deployed. There is no migration from the old cache location, so the first start on 0.19.0 finds no credential and runs one device-code login per user. Nothing is lost beyond the session; `opencode auth login` is not needed — the normal startup flow prints the code.
* **librechat-opencode-wellknown:** cut the descriptor over to OpenCode v2 and the 0.18 plugins ([#1166](https://github.com/ADORSYS-GIS/ai-helm/issues/1166))
* **librechat-opencode-wellknown:** swap oauth2 + otel for lightbridge ([#1115](https://github.com/ADORSYS-GIS/ai-helm/issues/1115))

### Features

* **librechat-opencode-wellknown:** add pr-review-triage subagent for lightbridge-assistant reviews ([#1135](https://github.com/ADORSYS-GIS/ai-helm/issues/1135)) ([0976909](https://github.com/ADORSYS-GIS/ai-helm/commit/09769096b93f6742d4b5ea538cacc84f66720187))
* **librechat-opencode-wellknown:** bump the [@vymalo](https://github.com/vymalo) plugins to 0.19.0 ([#1171](https://github.com/ADORSYS-GIS/ai-helm/issues/1171)) ([3b9ecae](https://github.com/ADORSYS-GIS/ai-helm/commit/3b9ecae5e96e1588f4618a95b36021f1831f78b7))
* **librechat-opencode-wellknown:** bump the [@vymalo](https://github.com/vymalo) plugins to 0.20.0 ([#1174](https://github.com/ADORSYS-GIS/ai-helm/issues/1174)) ([e8f46f1](https://github.com/ADORSYS-GIS/ai-helm/commit/e8f46f1c90581e33bf4a1da80a094a6a3970ea91))
* **librechat-opencode-wellknown:** cut the descriptor over to OpenCode v2 and the 0.18 plugins ([#1166](https://github.com/ADORSYS-GIS/ai-helm/issues/1166)) ([63c6bf5](https://github.com/ADORSYS-GIS/ai-helm/commit/63c6bf577619abd39f53e7378196079b3669e9e0))
* **librechat-opencode-wellknown:** pin the toolbelt plugins to 0.20.1 ([#1176](https://github.com/ADORSYS-GIS/ai-helm/issues/1176)) ([ac75e2f](https://github.com/ADORSYS-GIS/ai-helm/commit/ac75e2ff9cb6807dea44507e42a17bbb736a0c6e))
* **librechat-opencode-wellknown:** pin the visual subagents to deepseek-v4.1-flash ([#1197](https://github.com/ADORSYS-GIS/ai-helm/issues/1197)) ([7ff2533](https://github.com/ADORSYS-GIS/ai-helm/commit/7ff25334561327d1b2961e942ef090cd9a48dcfe))
* **librechat-opencode-wellknown:** remove the OpenCode v1 bridge (ADR-0142) ([#1198](https://github.com/ADORSYS-GIS/ai-helm/issues/1198)) ([67d73b1](https://github.com/ADORSYS-GIS/ai-helm/commit/67d73b1e6a135aa7203dd5df1c5b13ff8b5bb46c))
* **librechat-opencode-wellknown:** render one OpenCode variant per catalog reasoning level ([#1179](https://github.com/ADORSYS-GIS/ai-helm/issues/1179)) ([0601ab1](https://github.com/ADORSYS-GIS/ai-helm/commit/0601ab1367520ba7904823e66cbd8f506a09deb7))
* **librechat-opencode-wellknown:** serve a temporary frozen OpenCode v1 bridge descriptor (ADR-0142) ([#1172](https://github.com/ADORSYS-GIS/ai-helm/issues/1172)) ([d18d620](https://github.com/ADORSYS-GIS/ai-helm/commit/d18d620744b17590a0eee72002c332a3c7cdc1a4))
* **librechat-opencode-wellknown:** swap oauth2 + otel for lightbridge ([#1115](https://github.com/ADORSYS-GIS/ai-helm/issues/1115)) ([fc59776](https://github.com/ADORSYS-GIS/ai-helm/commit/fc59776c922637957991b2334fdcb22b7efe1f30))


### Bug Fixes

* **librechat-opencode-wellknown:** pin the [@vymalo](https://github.com/vymalo) plugins to 0.18.1 ([#1169](https://github.com/ADORSYS-GIS/ai-helm/issues/1169)) ([f98b66b](https://github.com/ADORSYS-GIS/ai-helm/commit/f98b66b66972f521c2d718e73463b03058a1c284))


### Documentation

* **librechat-opencode-wellknown:** warn about wake_resume, list the 0.20.2 wake tools ([#1178](https://github.com/ADORSYS-GIS/ai-helm/issues/1178)) ([4006d90](https://github.com/ADORSYS-GIS/ai-helm/commit/4006d90d6ef0afcbb7d1dd4a706c1515fca3517e))

## [2.2.1](https://github.com/ADORSYS-GIS/ai-helm/compare/librechat-opencode-wellknown-v2.2.0...librechat-opencode-wellknown-v2.2.1) (2026-09-02)


### Bug Fixes

* **charts:** regenerate Chart.lock for the 41 charts pinned to common 2.31.4 ([#1088](https://github.com/ADORSYS-GIS/ai-helm/issues/1088)) ([398b9cd](https://github.com/ADORSYS-GIS/ai-helm/commit/398b9cdc526fb4d0725dfccdbcbdf89007d289a9))
* **librechat-opencode-wellknown:** per-signal otel endpoints so governance-auth's shell env cannot hijack opencode exports ([#1090](https://github.com/ADORSYS-GIS/ai-helm/issues/1090)) ([4a186c2](https://github.com/ADORSYS-GIS/ai-helm/commit/4a186c27550eab30ef7b6f123c9d99506e2421e6))

## [2.2.0](https://github.com/ADORSYS-GIS/ai-helm/compare/librechat-opencode-wellknown-v2.1.0...librechat-opencode-wellknown-v2.2.0) (2026-09-02)


### Features

* add qwen3-coder-30b-a3b-local to the picker and raise its context to 12288 ([#919](https://github.com/ADORSYS-GIS/ai-helm/issues/919)) ([36c29c8](https://github.com/ADORSYS-GIS/ai-helm/commit/36c29c89836edf81dbdebfa61e0f9696c886a2f6))
* **ai-models:** force DeepInfra service_tier=priority; retire deepseek-v4-flash/-pro for -0731 (ADR-0117) ([#894](https://github.com/ADORSYS-GIS/ai-helm/issues/894)) ([59a7ab4](https://github.com/ADORSYS-GIS/ai-helm/commit/59a7ab46f7f37d2da357ca01e8333e51c2446ca8))
* **inference:** deploy Qwen3-4B (Q6_K, llama.cpp) as the fleet coding model ([26f23e3](https://github.com/ADORSYS-GIS/ai-helm/commit/26f23e3f117930fdfbb61cc53824fc4aa6059e7b))
* **inference:** deploy Qwen3-4B (Q6_K, llama.cpp) as the fleet coding model ([c19ee2a](https://github.com/ADORSYS-GIS/ai-helm/commit/c19ee2a5c2ffcd26a37f61c756d19e925e329002))
* **librechat-opencode-wellknown:** authenticate opencode against authz-idp ([#1070](https://github.com/ADORSYS-GIS/ai-helm/issues/1070)) ([111e86a](https://github.com/ADORSYS-GIS/ai-helm/commit/111e86ac6688d5747022c4acc6330b562dff3506))
* **librechat-opencode-wellknown:** export opencode telemetry via @vymalo/opencode-otel ([#1085](https://github.com/ADORSYS-GIS/ai-helm/issues/1085)) ([85479ef](https://github.com/ADORSYS-GIS/ai-helm/commit/85479effe7b6de37fcb605f85c8c399a399b0b10))


### Bug Fixes

* **ai-models:** advertise qwen3-coder-30b-a3b input window as 12288 ([4738725](https://github.com/ADORSYS-GIS/ai-helm/commit/47387251233ecc327e0ab5acc94ba104e4b00f34))
* **ai-models:** derive opencode's reasoning caps from the catalog (ADR-0125) ([#971](https://github.com/ADORSYS-GIS/ai-helm/issues/971)) ([52a8355](https://github.com/ADORSYS-GIS/ai-helm/commit/52a8355abf96625a343add1704ad1a5bba2dd792))
* **inference:** raise qwen3-coder-30b-a3b context window to 16384 ([ffb10bb](https://github.com/ADORSYS-GIS/ai-helm/commit/ffb10bb2d3c2601264f088ef80b678d02a3c8c99))
* **inference:** raise qwen3-coder-30b-a3b context window to 16384 ([2ace27b](https://github.com/ADORSYS-GIS/ai-helm/commit/2ace27b415b32042aeda59c5ab1534ac125a697a))
* **librechat-opencode-wellknown:** bump @vymalo/opencode-oauth2 to 0.16.0 ([#1083](https://github.com/ADORSYS-GIS/ai-helm/issues/1083)) ([3b874e7](https://github.com/ADORSYS-GIS/ai-helm/commit/3b874e7d8fee26f2fe430dbce98c06ee67e526df))
* **webank-training:** require NVIDIA runtime ([#911](https://github.com/ADORSYS-GIS/ai-helm/issues/911)) ([f2861a9](https://github.com/ADORSYS-GIS/ai-helm/commit/f2861a9713f796157a29bd62324a40ce8145bfb9))

## [2.1.0](https://github.com/ADORSYS-GIS/ai-helm/compare/librechat-opencode-wellknown-v2.0.0...librechat-opencode-wellknown-v2.1.0) (2026-08-02)


### Features

* **homepage:** discovery annotations for LibreChat + opencode well-known ([#766](https://github.com/ADORSYS-GIS/ai-helm/issues/766)) ([b246d26](https://github.com/ADORSYS-GIS/ai-helm/commit/b246d26259fa1ddcc2011454a0e85d880ae05114))
* **librechart:** hide internal models from the opencode picker via modelsInfoHideTextOnly ([#800](https://github.com/ADORSYS-GIS/ai-helm/issues/800)) ([5bf9468](https://github.com/ADORSYS-GIS/ai-helm/commit/5bf9468f8e6a0f37a7f304c128553a33b596e264))
* **librechat-opencode-wellknown:** cap reasoning effort at low by default ([fcd9046](https://github.com/ADORSYS-GIS/ai-helm/commit/fcd9046909da3c3e66787078673688a4000bd185))


### Bug Fixes

* **librechat-opencode-wellknown:** bump [@vymalo](https://github.com/vymalo) plugins to 0.11.0, drop modelsInfoHideTextOnly ([#848](https://github.com/ADORSYS-GIS/ai-helm/issues/848)) ([c1eba63](https://github.com/ADORSYS-GIS/ai-helm/commit/c1eba63c7d06aee1d0b7d3bdb6ecd84df4d29858))
* **librechat-opencode-wellknown:** bump [@vymalo](https://github.com/vymalo) plugins to 0.12.0, enable modelsInfoHideUnmatched ([#850](https://github.com/ADORSYS-GIS/ai-helm/issues/850)) ([fa3df68](https://github.com/ADORSYS-GIS/ai-helm/commit/fa3df686dae31bf46706afe3d36806b6bcb94bba))
* **librechat-opencode-wellknown:** drop reasoning caps on Anthropic-via-DeepInfra models ([aa81c5c](https://github.com/ADORSYS-GIS/ai-helm/commit/aa81c5cd947268c69af983223cf09b7d908843d2))


### Documentation

* refresh arc42/architecture (CD + uncolor mermaid) and reorganize the docs tree ([#654](https://github.com/ADORSYS-GIS/ai-helm/issues/654)) ([79ee808](https://github.com/ADORSYS-GIS/ai-helm/commit/79ee808197679c48373d9ac38810856cf0f4213b))
