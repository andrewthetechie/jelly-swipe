# Changelog

## [0.7.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.6.0...v0.7.0) (2026-12-09)


### Features

* Add Like/Nope buttons and keyboard swiping ([#344](https://github.com/andrewthetechie/jelly-swipe/issues/344)) ([#384](https://github.com/andrewthetechie/jelly-swipe/issues/384)) ([e7cb7ba](https://github.com/andrewthetechie/jelly-swipe/commit/e7cb7bab1adcb62acbeb826107823ba4ffdb1dfb))
* **deck:** add Deck domain module at the repository seam ([#294](https://github.com/andrewthetechie/jelly-swipe/issues/294)) ([#315](https://github.com/andrewthetechie/jelly-swipe/issues/315)) ([28887dc](https://github.com/andrewthetechie/jelly-swipe/commit/28887dcf26e5dfd3db98ddd31f99b92636a6542f))
* eliminate local SSE echo race via mutation event id correlation (issue [#273](https://github.com/andrewthetechie/jelly-swipe/issues/273)) ([#330](https://github.com/andrewthetechie/jelly-swipe/issues/330)) ([cf0f53c](https://github.com/andrewthetechie/jelly-swipe/commit/cf0f53c5404c820e910a4807d4d0951962e52853))
* Extend the jelly design language past the intro screen and ([#347](https://github.com/andrewthetechie/jelly-swipe/issues/347)) ([#381](https://github.com/andrewthetechie/jelly-swipe/issues/381)) ([0d2e4d0](https://github.com/andrewthetechie/jelly-swipe/commit/0d2e4d0a629433b27dd67c7e6e45464cdd25244c))
* **frontend:** flick-to-commit swipe physics and on-card verdict stamps ([#363](https://github.com/andrewthetechie/jelly-swipe/issues/363)) ([d10fa71](https://github.com/andrewthetechie/jelly-swipe/commit/d10fa713605ad215ba14f1e4fac64a3ceb2942e2))
* **frontend:** modernizaztion Vite + React TS app, test foundation, and FastAPI dist serving ([#253](https://github.com/andrewthetechie/jelly-swipe/issues/253)) ([4707eef](https://github.com/andrewthetechie/jelly-swipe/commit/4707eefce348625702913c2dd96db4d36960d949))
* **frontend:** show deck stack with offset back cards ([#361](https://github.com/andrewthetechie/jelly-swipe/issues/361)) ([ec466e9](https://github.com/andrewthetechie/jelly-swipe/commit/ec466e9ac5b10a863a3de7716b04de7b6aff7538))
* Poster loading: reserve space, preload the next cards, ([#350](https://github.com/andrewthetechie/jelly-swipe/issues/350)) ([#389](https://github.com/andrewthetechie/jelly-swipe/issues/389)) ([b3b1f73](https://github.com/andrewthetechie/jelly-swipe/commit/b3b1f73a838eb4059c92d4107cbd5854dc7df8e7))


### Bug Fixes

* All failures are silent — lastError is set but never ([#340](https://github.com/andrewthetechie/jelly-swipe/issues/340)) ([#383](https://github.com/andrewthetechie/jelly-swipe/issues/383)) ([b5f17e8](https://github.com/andrewthetechie/jelly-swipe/commit/b5f17e8e3289974e329ac1dd1642baa73ad10a4d))
* Committed card's fly-off animation is cut (unmounts same ([#360](https://github.com/andrewthetechie/jelly-swipe/issues/360)) ([#387](https://github.com/andrewthetechie/jelly-swipe/issues/387)) ([400eb8d](https://github.com/andrewthetechie/jelly-swipe/commit/400eb8da6b71210a7952aad50708b03fb90aad30))
* **deps:** patch @vitest/mocker security alerts ([#472](https://github.com/andrewthetechie/jelly-swipe/issues/472)) ([ed691e1](https://github.com/andrewthetechie/jelly-swipe/commit/ed691e1e2a8984697c7b9d4748b42b4459c175a6))
* **deps:** patch certifi security alerts in uv.lock ([#470](https://github.com/andrewthetechie/jelly-swipe/issues/470)) ([4021c81](https://github.com/andrewthetechie/jelly-swipe/commit/4021c81443198a9ad2c328aab6f42db14be8f3ad))
* **deps:** patch fast-uri security alerts in package-lock.json ([#475](https://github.com/andrewthetechie/jelly-swipe/issues/475)) ([28a8ab9](https://github.com/andrewthetechie/jelly-swipe/commit/28a8ab916e2b99e35e6c50f056d85da244748d24))
* **deps:** patch glob security alerts in package-lock.json ([#517](https://github.com/andrewthetechie/jelly-swipe/issues/517)) ([51c1085](https://github.com/andrewthetechie/jelly-swipe/commit/51c1085584e9738a74391bfb6c5e5171b26a79b9))
* **deps:** patch minimatch security alerts in package-lock.json ([#484](https://github.com/andrewthetechie/jelly-swipe/issues/484)) ([#485](https://github.com/andrewthetechie/jelly-swipe/issues/485)) ([2f3993c](https://github.com/andrewthetechie/jelly-swipe/commit/2f3993c7c5a7aa979d0aa2a9c552dcf3a8173057))
* **deps:** patch opentelemetry-api security alerts in uv.lock ([#496](https://github.com/andrewthetechie/jelly-swipe/issues/496)) ([503374a](https://github.com/andrewthetechie/jelly-swipe/commit/503374a9ef1312879bf4089a0d8419dad01c1634))
* **deps:** patch source-map-js security alerts in ([#448](https://github.com/andrewthetechie/jelly-swipe/issues/448)) ([94cd4fa](https://github.com/andrewthetechie/jelly-swipe/commit/94cd4fa4d142341a8adb5bdfcbd9bef771c4b572))
* **deps:** patch urllib3 security alerts in uv.lock ([#444](https://github.com/andrewthetechie/jelly-swipe/issues/444)) ([66b0169](https://github.com/andrewthetechie/jelly-swipe/commit/66b0169421417667adb26bf486ce14933c0658e6))
* drop session_id from swipes unique constraint and add null-session test ([6fd7aa8](https://github.com/andrewthetechie/jelly-swipe/commit/6fd7aa800123efcfb781d1dc1952b4e7e91136ea))
* fix config usage instead of os.getenv ([#276](https://github.com/andrewthetechie/jelly-swipe/issues/276)) ([bcc7d79](https://github.com/andrewthetechie/jelly-swipe/commit/bcc7d791de04e4b7fcd2c5bb82c3f53a6c278ba2))
* Fixed-pixel deck heights and 100vh clip content on short ([#351](https://github.com/andrewthetechie/jelly-swipe/issues/351)) ([6f53619](https://github.com/andrewthetechie/jelly-swipe/commit/6f53619d7b67459bc314110b9ff61584f7866387))
* **frontend:** button "Open in Jellyfin" opens a blank new tab when the match has no deepLink ([#375](https://github.com/andrewthetechie/jelly-swipe/issues/375)) ([#376](https://github.com/andrewthetechie/jelly-swipe/issues/376)) ([1c2a95c](https://github.com/andrewthetechie/jelly-swipe/commit/1c2a95c1edc2fd5fd65bc39bb9be54546f6f707f))
* **frontend:** checkboxes no longer uncontrolled ([#290](https://github.com/andrewthetechie/jelly-swipe/issues/290)) ([68b266e](https://github.com/andrewthetechie/jelly-swipe/commit/68b266ebb8681b8908535f2f547afe25e330a2eb))
* **frontend:** CSP img-src no longer lacks data ([#305](https://github.com/andrewthetechie/jelly-swipe/issues/305)) ([eebc38f](https://github.com/andrewthetechie/jelly-swipe/commit/eebc38f45e7b1cf0de297f1f59c3e732c0dec297))
* **frontend:** genre names centered in buttons ([#306](https://github.com/andrewthetechie/jelly-swipe/issues/306)) ([ee0406f](https://github.com/andrewthetechie/jelly-swipe/commit/ee0406faa6b7c55f1e30a8244c31e5bdd8c219d8))
* **frontend:** host/join buttons allow double-submit ([#291](https://github.com/andrewthetechie/jelly-swipe/issues/291)) ([ecc7fde](https://github.com/andrewthetechie/jelly-swipe/commit/ecc7fdecf5e16c0e585bc6c918694a53ed29a99a))
* **frontend:** missing alt attributes ([#289](https://github.com/andrewthetechie/jelly-swipe/issues/289)) ([735fbec](https://github.com/andrewthetechie/jelly-swipe/commit/735fbec54b9692f04a1182f10c519caa4be9d024))
* **frontend:** no longer ships ~4.3 MB of images on first load- [#281](https://github.com/andrewthetechie/jelly-swipe/issues/281) ([192fd61](https://github.com/andrewthetechie/jelly-swipe/commit/192fd61d3e7525a3339985d0429353c91ce2903e))
* **frontend:** remove debug console.log calls ([#288](https://github.com/andrewthetechie/jelly-swipe/issues/288)) ([be60113](https://github.com/andrewthetechie/jelly-swipe/commit/be60113fe5bf9b765fd53ee0acc2da2a73f55267))
* **frontend:** use import type and cleanup unused imports ([#293](https://github.com/andrewthetechie/jelly-swipe/issues/293)) ([cf1e57d](https://github.com/andrewthetechie/jelly-swipe/commit/cf1e57d08fcb51c2c00a424a4746120eba09d34f))
* **frontend:** vite.config.js no longer duplicates proxy map ([#292](https://github.com/andrewthetechie/jelly-swipe/issues/292)) ([a8de5c6](https://github.com/andrewthetechie/jelly-swipe/commit/a8de5c67ad543af604f253cc35037998602f34f8))
* genre picker "Cancel" applies the selection ([#341](https://github.com/andrewthetechie/jelly-swipe/issues/341)) ([#374](https://github.com/andrewthetechie/jelly-swipe/issues/374)) ([799c62d](https://github.com/andrewthetechie/jelly-swipe/commit/799c62d2f6b284457c1cd43cfaa859e9c38664bd))
* Missing focus-visible styles and no prefers-reduced-motion ([#353](https://github.com/andrewthetechie/jelly-swipe/issues/353)) ([#388](https://github.com/andrewthetechie/jelly-swipe/issues/388)) ([05bec83](https://github.com/andrewthetechie/jelly-swipe/commit/05bec83567df03de209ed23dd2335a94b501b687))
* **mobile:** layout not fully functional on smaller mobile devices ([#277](https://github.com/andrewthetechie/jelly-swipe/issues/277)) ([f6837b1](https://github.com/andrewthetechie/jelly-swipe/commit/f6837b12140201f4423fe16511ab627eb04e5e17))
* Modals are not dialogs: no Escape, no focus management, no ([#352](https://github.com/andrewthetechie/jelly-swipe/issues/352)) ([#382](https://github.com/andrewthetechie/jelly-swipe/issues/382)) ([53bdfff](https://github.com/andrewthetechie/jelly-swipe/commit/53bdfff8896044e73538dd3741254b42180a63c8))
* One feature, three names: Shortlist / Match List / Match ([#349](https://github.com/andrewthetechie/jelly-swipe/issues/349)) ([#385](https://github.com/andrewthetechie/jelly-swipe/issues/385)) ([842df8a](https://github.com/andrewthetechie/jelly-swipe/commit/842df8a38ed939bc92000c51aa15eb67347cc2c1))
* remove commented TODO and unused code ([#279](https://github.com/andrewthetechie/jelly-swipe/issues/279)) ([d4c1cf5](https://github.com/andrewthetechie/jelly-swipe/commit/d4c1cf5fe829a130bfb0a23efb140e9f21b9c577))
* restore session_id in swipes unique constraint ([6fd7aa8](https://github.com/andrewthetechie/jelly-swipe/commit/6fd7aa800123efcfb781d1dc1952b4e7e91136ea))
* revert alembic baseline reformat and exclude from ruff ([2d3b333](https://github.com/andrewthetechie/jelly-swipe/commit/2d3b3331054c1e9d6cd32a2c26d0e3a1e75484f1))
* revert baseline migration reformat and exclude from ruff format ([0c0fe92](https://github.com/andrewthetechie/jelly-swipe/commit/0c0fe927e8494eb4c8b7ba28648f743d17a625fd))
* Room code input has no label, and its placeholder ([#356](https://github.com/andrewthetechie/jelly-swipe/issues/356)) ([#386](https://github.com/andrewthetechie/jelly-swipe/issues/386)) ([6956b20](https://github.com/andrewthetechie/jelly-swipe/commit/6956b20a7a124d509fd13e76000e7e1ebf763c8d))
* **schema:** align MatchItem.rating with CardItem.rating as float ([#307](https://github.com/andrewthetechie/jelly-swipe/issues/307)) ([40a29a3](https://github.com/andrewthetechie/jelly-swipe/commit/40a29a3f106224ca580d96d71aa4c858b1393312)), closes [#199](https://github.com/andrewthetechie/jelly-swipe/issues/199)
* scout: fix and enforce eslint rule eqeqeq (3 findings in 2 ([#466](https://github.com/andrewthetechie/jelly-swipe/issues/466)) ([f4e0b81](https://github.com/andrewthetechie/jelly-swipe/commit/f4e0b8177a13a6f2aeb89efa9f339c68e2b1820f))
* **static:** contain file serving path within frontend_dist ([#333](https://github.com/andrewthetechie/jelly-swipe/issues/333)) ([d682e22](https://github.com/andrewthetechie/jelly-swipe/commit/d682e22af82dd6d3fc75949020a4d7a8081cd06a))
* Watch Trailer button does nothing ([#339](https://github.com/andrewthetechie/jelly-swipe/issues/339)) ([#380](https://github.com/andrewthetechie/jelly-swipe/issues/380)) ([d34162b](https://github.com/andrewthetechie/jelly-swipe/commit/d34162b5680a15b56e0db20d2115e98eaff2e31d))


### Reverts

* restore alembic baseline migration to original formatting ([2d3b333](https://github.com/andrewthetechie/jelly-swipe/commit/2d3b3331054c1e9d6cd32a2c26d0e3a1e75484f1))


### Documentation

* **architecture:** remove the dangling REVIEW.md references ([#454](https://github.com/andrewthetechie/jelly-swipe/issues/454)) ([4b83735](https://github.com/andrewthetechie/jelly-swipe/commit/4b83735268e1b7464b1de5d77a2ed49d97e8f109))
* **developer:** the Vite config is frontend/vite.config.ts, not ([#455](https://github.com/andrewthetechie/jelly-swipe/issues/455)) ([b6da961](https://github.com/andrewthetechie/jelly-swipe/commit/b6da961ed11821707e6507a643e7334a3be6ca18))
* update .all-contributorsrc [skip ci] ([#271](https://github.com/andrewthetechie/jelly-swipe/issues/271)) ([c91f48e](https://github.com/andrewthetechie/jelly-swipe/commit/c91f48e326a949f01605851a409a53818ac18794))
* update CONTEXT ([a3b90f8](https://github.com/andrewthetechie/jelly-swipe/commit/a3b90f8c69c6890da008496498b8332531609503))

## [0.6.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.5.1...v0.6.0) (2026-05-22)


### Features

* cors ([#175](https://github.com/andrewthetechie/jelly-swipe/issues/175)) ([8a09d1a](https://github.com/andrewthetechie/jelly-swipe/commit/8a09d1ae517a4f368b26ae5805ac2ee144db5656))


### Bug Fixes

* CORS origins as JSON encoded string ([#176](https://github.com/andrewthetechie/jelly-swipe/issues/176)) ([2e7c0b1](https://github.com/andrewthetechie/jelly-swipe/commit/2e7c0b15b11ca58fbceffc4559c55c3b6b635554))


### Documentation

* prd 011 ([#159](https://github.com/andrewthetechie/jelly-swipe/issues/159)) ([31641c0](https://github.com/andrewthetechie/jelly-swipe/commit/31641c070688f0ca9568733d8dcc827802996201))

## [0.5.1](https://github.com/andrewthetechie/jelly-swipe/compare/v0.5.0...v0.5.1) (2026-05-16)


### Bug Fixes

* github codescanning alerts ([#142](https://github.com/andrewthetechie/jelly-swipe/issues/142)) ([59d3900](https://github.com/andrewthetechie/jelly-swipe/commit/59d3900695677aa1233d83e1e90e1f113136f049))


### Documentation

* add issue templates ([#144](https://github.com/andrewthetechie/jelly-swipe/issues/144)) ([689f87a](https://github.com/andrewthetechie/jelly-swipe/commit/689f87af4fa297ae6a1d859f86819f6b5dcbf382))
* add next PRD ([#136](https://github.com/andrewthetechie/jelly-swipe/issues/136)) ([d8b580f](https://github.com/andrewthetechie/jelly-swipe/commit/d8b580f36754acd0676138bb7f740450c320d2dc))
* add PRD, guide, and docs for Frontend work ([#133](https://github.com/andrewthetechie/jelly-swipe/issues/133)) ([196b88d](https://github.com/andrewthetechie/jelly-swipe/commit/196b88dac93883fac033c32465092e1992b5dceb))
* cleanup old cursor docs ([#135](https://github.com/andrewthetechie/jelly-swipe/issues/135)) ([656b04e](https://github.com/andrewthetechie/jelly-swipe/commit/656b04e8b830377de01ed6f4b326e7f182c2ff4d))

## [0.5.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.4.0...v0.5.0) (2026-05-14)


### Features

* add schemas for documentation via openapi ([#132](https://github.com/andrewthetechie/jelly-swipe/issues/132)) ([878a442](https://github.com/andrewthetechie/jelly-swipe/commit/878a4421f735670aebb84aff01f3c4e0054862b7))


### Documentation

* add new PRD ([#115](https://github.com/andrewthetechie/jelly-swipe/issues/115)) ([fcb8e8c](https://github.com/andrewthetechie/jelly-swipe/commit/fcb8e8cf2a96b6721603e05b49c46df71443753b))
* update AGENTS.md ([#131](https://github.com/andrewthetechie/jelly-swipe/issues/131)) ([d88ee33](https://github.com/andrewthetechie/jelly-swipe/commit/d88ee3345ca3c840f648affb736861377e7abffa))

## [0.4.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.3.2...v0.4.0) (2026-05-13)


### ⚠ BREAKING CHANGES

* update Readme to include SESSION_SECRET ([#113](https://github.com/andrewthetechie/jelly-swipe/issues/113))

### Features

* update Readme to include SESSION_SECRET ([#113](https://github.com/andrewthetechie/jelly-swipe/issues/113)) ([250313f](https://github.com/andrewthetechie/jelly-swipe/commit/250313f378990a0b9e10fd736a8c3fea4c1d6110))


### Miscellaneous Chores

* release 0.4.0 ([71e0a5b](https://github.com/andrewthetechie/jelly-swipe/commit/71e0a5bfb2f164d740ed7822fe4debfe13f7d06f))

## [0.3.2](https://github.com/andrewthetechie/jelly-swipe/compare/v0.3.1...v0.3.2) (2026-05-12)


### Bug Fixes

* bumping release to test ci ([d99d853](https://github.com/andrewthetechie/jelly-swipe/commit/d99d85380869285a30ecf75e444ad137883cc274))

## [0.3.1](https://github.com/andrewthetechie/jelly-swipe/compare/v0.3.0...v0.3.1) (2026-05-12)


### Bug Fixes

* release ci fixes ([#96](https://github.com/andrewthetechie/jelly-swipe/issues/96)) ([ef93d89](https://github.com/andrewthetechie/jelly-swipe/commit/ef93d894ec1fcf06b3fca9115fc676c7dc7d01c6))

## [0.3.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.2.0...v0.3.0) (2026-05-12)


### Features

* **ORCH-020:** extract TMDB pure lookup module and refactor route handlers ([#83](https://github.com/andrewthetechie/jelly-swipe/issues/83)) ([d868178](https://github.com/andrewthetechie/jelly-swipe/commit/d868178c6c2ec46f0508eb116a62f894d2ee95b4))


### Bug Fixes

* Module Extraction and Responsibility Consolidation ([#93](https://github.com/andrewthetechie/jelly-swipe/issues/93)) ([00db2b1](https://github.com/andrewthetechie/jelly-swipe/commit/00db2b1cc8b018a8d391b0c0892ccc9688783fcf))

## [0.2.0](https://github.com/andrewthetechie/jelly-swipe/compare/v0.1.0...v0.2.0) (2026-05-11)


### Features

* **10-01:** establish uv lockfile and Python 3.13 pin ([b8d01ce](https://github.com/andrewthetechie/jelly-swipe/commit/b8d01cefba5fea12bbcde57e345f05332ffe3444))
* **10-02:** uv sync smoke, py_compile, deprecate pip-first requirements ([da084c9](https://github.com/andrewthetechie/jelly-swipe/commit/da084c99b2eaede93d4e5a8a6d37d0e261bf60b6))
* **11-01:** create jellyswipe package directory and __init__.py skeleton ([a95caa6](https://github.com/andrewthetechie/jelly-swipe/commit/a95caa622c3bf3fd6e692b0f9ddc6b6593126671))
* **11-01:** flatten media_provider modules into jellyswipe/ root ([fdffd7e](https://github.com/andrewthetechie/jelly-swipe/commit/fdffd7e7168c6b45933694b64b00ca1470373efa))
* **11-02:** create Flask app in jellyswipe/__init__.py ([182ae8e](https://github.com/andrewthetechie/jelly-swipe/commit/182ae8e90efff1b3bb992785cf46daf352b5441e))
* **11-02:** create jellyswipe/db.py with database functions ([c366c00](https://github.com/andrewthetechie/jelly-swipe/commit/c366c004ea81ffe83eaec9fb73de767300b50288))
* **11-02:** update app.py to import from jellyswipe ([f640591](https://github.com/andrewthetechie/jelly-swipe/commit/f6405916315f86d01c2c53266944fb9de90f62c6))
* **11-03:** configure Flask to find templates and static from jellyswipe package ([f03ed91](https://github.com/andrewthetechie/jelly-swipe/commit/f03ed9100fc72902b39b7f123ec9b8f3e0d1c667))
* **11-03:** configure pyproject.toml to include templates and static in package data ([80dfebd](https://github.com/andrewthetechie/jelly-swipe/commit/80dfebda63fd0a18cead305d43550e6f3c66588d))
* **11-04:** remove broken static volume mount from docker-compose.yml ([39ad516](https://github.com/andrewthetechie/jelly-swipe/commit/39ad5169e3307a67b958501553f08ab8854d51da))
* **11-04:** update Dockerfile Gunicorn entry point to jellyswipe:app ([574f429](https://github.com/andrewthetechie/jelly-swipe/commit/574f42925c46edcc3c15bdd7ac5d51551d51d4f0))
* **11-05:** add gevent dependency to pyproject.toml and update lockfile ([aa48bb2](https://github.com/andrewthetechie/jelly-swipe/commit/aa48bb2dffdb82ce80d06a99738c79dc77879036))
* **11-05:** configure Gunicorn to use gevent workers in Dockerfile ([872515a](https://github.com/andrewthetechie/jelly-swipe/commit/872515ab158ce70cb0083e3b12eac966c5d3737f))
* **12-01:** convert Dockerfile to multi-stage build with uv ([86d4153](https://github.com/andrewthetechie/jelly-swipe/commit/86d4153aed712cfd071657fc7ddb268452bf3cbd))
* **12-02:** add Development section to README with uv documentation ([b0c9090](https://github.com/andrewthetechie/jelly-swipe/commit/b0c9090c9069d47716f1dda2b107ecb45598a611))
* **13-01:** delete Plex implementation files ([aa15204](https://github.com/andrewthetechie/jelly-swipe/commit/aa152044c0b22892d1660fcd914c29c197c20b0b))
* **13-01:** remove Plex code and implement Jellyfin-only provider ([694de5d](https://github.com/andrewthetechie/jelly-swipe/commit/694de5d411956e1fe0674605cf86795518d1865d))
* **13-01:** remove Plex references from base.py docstrings ([f22bd5b](https://github.com/andrewthetechie/jelly-swipe/commit/f22bd5b518b474e2bfb2eaf04cbe3fd1d8d3f0a4))
* **13-02:** remove plexapi from dependencies ([2940c25](https://github.com/andrewthetechie/jelly-swipe/commit/2940c2538bc6bb065f2508034a0f182537eaebe3))
* **13-02:** update database schema to use user_id ([7445776](https://github.com/andrewthetechie/jelly-swipe/commit/7445776c8818261c3afe773491cf8ed154e208cc))
* **13-02:** update docker-compose.yml to Jellyfin-only ([8b3420f](https://github.com/andrewthetechie/jelly-swipe/commit/8b3420fba8ae779ccaa1141d270cdd473efe8356))
* **13-02:** update PROJECT.md to reflect Jellyfin-only support ([f47c345](https://github.com/andrewthetechie/jelly-swipe/commit/f47c34512fb71125fcb7892d9ba6435f743e5e84))
* **13-02:** update README to Jellyfin-only documentation ([17dcffd](https://github.com/andrewthetechie/jelly-swipe/commit/17dcffdf7fdf0c41db4bb01da67f68f198a92894))
* **18-01-01:** harden identity resolution sources ([6257114](https://github.com/andrewthetechie/jelly-swipe/commit/6257114949769da39e94343bb6b5da21b6805718))
* **30-01:** update Dockerfile CMD to Uvicorn; add Flask import guards for framework-agnostic imports ([1623725](https://github.com/andrewthetechie/jelly-swipe/commit/1623725b0762dc40a750b8800456316b19f29ec8))
* **31-01:** rewrite Flask factory to FastAPI with full middleware stack ([dd10393](https://github.com/andrewthetechie/jelly-swipe/commit/dd103933595595ec821b900051c8a2c495cc6568))
* **32-01:** implement dependencies.py DI callables ([3f356a9](https://github.com/andrewthetechie/jelly-swipe/commit/3f356a9ad15962d746281823884749651feb275f))
* **32-01:** rewrite test_auth.py with FastAPI TestClient ([dcee6cd](https://github.com/andrewthetechie/jelly-swipe/commit/dcee6cd0b8d8ef11f2e9fb449eb95975285e8f79))
* **33-01:** create config.py and routers/__init__.py ([73f786b](https://github.com/andrewthetechie/jelly-swipe/commit/73f786bb0476d5cf0271df9f505611c1b7047e9c))
* **33-01:** extract auth, static, media, and proxy routers ([4b54b07](https://github.com/andrewthetechie/jelly-swipe/commit/4b54b07ebcc3eca881e14f6cc4bae690fb19a406))
* **33-02:** create rooms router with swipe transaction integrity ([cda056d](https://github.com/andrewthetechie/jelly-swipe/commit/cda056daf6059de5baea172bdcf9a8e9a3a279c1))
* **34-01:** add sse-starlette&gt;=3.4.1 to dependencies ([631f455](https://github.com/andrewthetechie/jelly-swipe/commit/631f4551d96d4a401273d8a5bd3d49b4a2022563))
* **34-02:** add async SSE route to rooms.py ([8a14b24](https://github.com/andrewthetechie/jelly-swipe/commit/8a14b24ec85bbbdd6af2732379d847bfdb9ec18d))
* **34-02:** remove inline SSE block from __init__.py ([158e572](https://github.com/andrewthetechie/jelly-swipe/commit/158e57243d5f782899152b083d8b789a9209c69c))
* **35-01:** rewrite conftest.py with FastAPI TestClient infrastructure ([10bb937](https://github.com/andrewthetechie/jelly-swipe/commit/10bb93787e0d34aa11fd79f0c67ee0c905248364))
* **35-01:** wire SECRET_KEY into create_app() SessionMiddleware ([ee3bc96](https://github.com/andrewthetechie/jelly-swipe/commit/ee3bc96381b135d9bf0eee2b8bb774ef29b670b5))
* **35-02:** migrate test_routes_room.py to FastAPI TestClient ([c97e46e](https://github.com/andrewthetechie/jelly-swipe/commit/c97e46ec38296562eb4a0bb5df616fce8a7cd21e))
* **35-02:** migrate test_routes_xss.py to FastAPI TestClient ([c71af23](https://github.com/andrewthetechie/jelly-swipe/commit/c71af23b3b2b27ecdc04674c674ecd4edc7091e0))
* **35-03:** migrate test_route_authorization.py to use client_real_auth ([60797ef](https://github.com/andrewthetechie/jelly-swipe/commit/60797efb659afde854e8cf68e7c99d73b281bd83))
* **35-03:** migrate test_routes_auth.py to use client_real_auth ([9356587](https://github.com/andrewthetechie/jelly-swipe/commit/93565877ea64c95024a0dd8def522369139c3e4f))
* **35-04:** migrate test_routes_sse.py to FastAPI TestClient patterns ([d75289f](https://github.com/andrewthetechie/jelly-swipe/commit/d75289f49e0723321203cc68d600622ab380800f))
* add a favicon and serve it ([0d09962](https://github.com/andrewthetechie/jelly-swipe/commit/0d0996275550b0c7b00bdac576520513702b7304))
* alembic ([#38](https://github.com/andrewthetechie/jelly-swipe/issues/38)) ([505aa64](https://github.com/andrewthetechie/jelly-swipe/commit/505aa64cf5027e1978fc107bc9b60d7cca5a8957))
* commit some of phase 35 ([d0cfbf2](https://github.com/andrewthetechie/jelly-swipe/commit/d0cfbf24214d0e839fe77af8065ccbbaf5490078))
* **EPIC-04:** Harden outbound HTTP — TMDB auth, rate limiting, SSRF protection ([#31](https://github.com/andrewthetechie/jelly-swipe/issues/31)) ([37cd089](https://github.com/andrewthetechie/jelly-swipe/commit/37cd0898eb5029eb6f62afec316c75715b957099))
* Jelly Swipe rebrand (defaults, Docker, manifests, LICENSE) ([9d964d4](https://github.com/andrewthetechie/jelly-swipe/commit/9d964d4ab8405dd9f59e137002fa5faae5bd7bd5))
* **ORCH-001:** add include_movies and include_tv_shows columns to Room model ([#39](https://github.com/andrewthetechie/jelly-swipe/issues/39)) ([3c1f4d1](https://github.com/andrewthetechie/jelly-swipe/commit/3c1f4d155fc86d3c1b9c35b6177f5fc1ca7b1d8a))
* **ORCH-002:** add hide_watched column to rooms table ([#52](https://github.com/andrewthetechie/jelly-swipe/issues/52)) ([b0fbc77](https://github.com/andrewthetechie/jelly-swipe/commit/b0fbc7701f4d99819fd2d3d3da81a99045758eea))
* **ORCH-003:** rename movie_id to media_id in public API ([#41](https://github.com/andrewthetechie/jelly-swipe/issues/41)) ([8af3cdd](https://github.com/andrewthetechie/jelly-swipe/commit/8af3cdd76375ba0e58408d15c6a030d37cf49a15))
* **ORCH-004:** add hide_watched parameter to provider interface ([#56](https://github.com/andrewthetechie/jelly-swipe/issues/56)) ([1be7fc4](https://github.com/andrewthetechie/jelly-swipe/commit/1be7fc4b70ff83f68eef6fdea00a8bf6fd8844bf))
* **ORCH-005:** propagate hide_watched state through SSE stream ([#58](https://github.com/andrewthetechie/jelly-swipe/issues/58)) ([655c05c](https://github.com/andrewthetechie/jelly-swipe/commit/655c05c439ba4ed905bf744037767c346deb36de))
* **ORCH-006:** add session setup panel with media type toggles ([#46](https://github.com/andrewthetechie/jelly-swipe/issues/46)) ([a2c4a2a](https://github.com/andrewthetechie/jelly-swipe/commit/a2c4a2afc61c510f8ca4dd7ac1fa2ce81467d74a))
* **ORCH-007:** add media-type badge to swipe cards ([#47](https://github.com/andrewthetechie/jelly-swipe/issues/47)) ([75b0e23](https://github.com/andrewthetechie/jelly-swipe/commit/75b0e2344b1966f8aba352f33b51d711e1d275f1))
* **ORCH-008:** add Hide Watched toggle pill with SSE sync ([#60](https://github.com/andrewthetechie/jelly-swipe/issues/60)) ([77dcf9e](https://github.com/andrewthetechie/jelly-swipe/commit/77dcf9e7fe1d3ff65588221c87d2afd09a91e7a3))
* **ORCH-008:** carry media_type through matches, history, and deep-links ([#48](https://github.com/andrewthetechie/jelly-swipe/issues/48)) ([e2e5f1d](https://github.com/andrewthetechie/jelly-swipe/commit/e2e5f1dcd709b09450f77b853488922754d3203a))
* **ORCH-014:** replace release-ghcr.yml with multi-arch build and add docker-main workflow ([#77](https://github.com/andrewthetechie/jelly-swipe/issues/77)) ([25e404d](https://github.com/andrewthetechie/jelly-swipe/commit/25e404db99024c91f2a37bafee9dc0f617fa9883))
* **phase-01:** provider env validation, lazy plexapi, operator docs ([ddc5345](https://github.com/andrewthetechie/jelly-swipe/commit/ddc53455146aae588be1002d0ea1c468e4e48e9a))
* **phase-02:** media provider abstraction with executable plans ([3621e65](https://github.com/andrewthetechie/jelly-swipe/commit/3621e65e9cb56b53fe304418ec9d3b33b559e072))
* **phase-03:** Jellyfin auth client and factory wiring ([56ec757](https://github.com/andrewthetechie/jelly-swipe/commit/56ec757d36ac06c6b9e2f53f752b66a27bdc4961))
* **phase-04:** Jellyfin library deck, proxy images, and TMDB parity ([aee809c](https://github.com/andrewthetechie/jelly-swipe/commit/aee809ced1ea61ecf5b9bcb1d45db6b45ea2f2df))
* **phase-05:** add Jellyfin user parity and packaging plan artifacts ([fc6068e](https://github.com/andrewthetechie/jelly-swipe/commit/fc6068e8ab33ecb7725e8150058506ca08e3e5ba))
* **phase-09:** Jellyfin delegate browser session and poster contain ([d349ea5](https://github.com/andrewthetechie/jelly-swipe/commit/d349ea598243899d84dea7d75075f50baec41e05))
* Remove residual username/password auth code paths ([#73](https://github.com/andrewthetechie/jelly-swipe/issues/73)) ([c525f84](https://github.com/andrewthetechie/jelly-swipe/commit/c525f84f6f73a26eb79c58743b85e64786de7b85))
* rewrite with FastAPI ([#37](https://github.com/andrewthetechie/jelly-swipe/issues/37)) ([6ebd9c3](https://github.com/andrewthetechie/jelly-swipe/commit/6ebd9c38a7a2af00e66f71a8efae93b636f201c3))
* SSE stream improvements ([#68](https://github.com/andrewthetechie/jelly-swipe/issues/68)) ([deb8855](https://github.com/andrewthetechie/jelly-swipe/commit/deb885548cd9e1824039ec3aa047a96aed5f3d2d))
* update docker building ([b6c3f60](https://github.com/andrewthetechie/jelly-swipe/commit/b6c3f605dab63e6a5463bb1ffa871cbf1285e622))
* v1.6 Plex Reference Cleanup + XSS Security (EPIC-08) ([#28](https://github.com/andrewthetechie/jelly-swipe/issues/28)) ([e089544](https://github.com/andrewthetechie/jelly-swipe/commit/e08954452db0f27aea28ebb41bfa8e11032a56d5))


### Bug Fixes

* **04:** close jellyfin trailer/cast 500 gap ([cfbfae1](https://github.com/andrewthetechie/jelly-swipe/commit/cfbfae168c782526d59508822cd139818e40ed89))
* 10x the ratelimits ([5e2a455](https://github.com/andrewthetechie/jelly-swipe/commit/5e2a4555696a749098f27e1dc48d4bd6ffa84654))
* **13-01:** add Optional import for type hint ([bb58577](https://github.com/andrewthetechie/jelly-swipe/commit/bb58577913df1beecb897ab8579e6f7c79196342))
* **13-03:** update SQL statements to use user_id instead of plex_id ([82d5d39](https://github.com/andrewthetechie/jelly-swipe/commit/82d5d39b37c957f1febc9d9e7ddf06de25e9604f))
* **31:** CR-01 fix database connection leak by using get_db_closing() ([07b66e5](https://github.com/andrewthetechie/jelly-swipe/commit/07b66e58f8c31d7904a63b4f4a4eb5515eb8f9c3))
* **31:** CR-02 extend vault TTL to 14 days to match cookie max_age ([36daeaa](https://github.com/andrewthetechie/jelly-swipe/commit/36daeaadeec27f486ef0c301a8b04ae9bc86acbc))
* **31:** CR-03 validate movie_id is present before using it ([fa996d1](https://github.com/andrewthetechie/jelly-swipe/commit/fa996d1d424c6726d90ee9347b9c0e914ebf76a6))
* **31:** CR-04 fix path traversal by using StaticFiles mount instead of FileResponse ([32ee473](https://github.com/andrewthetechie/jelly-swipe/commit/32ee47356e6eec87df72fa39d9499d932794ef00))
* **31:** CR-05 fix broken manual transaction by using single BEGIN IMMEDIATE block ([19785ab](https://github.com/andrewthetechie/jelly-swipe/commit/19785abdcf71748c96d24f500ae8022fcbce6f70))
* **31:** WR-01 use XSSSafeJSONResponse instead of JSONResponse for XSS protection ([01b2197](https://github.com/andrewthetechie/jelly-swipe/commit/01b21971f41c775bec31c694c8bef1480c574a9a))
* **31:** WR-02 URL-encode user data in TMDB URLs to prevent malformed requests ([b7d8f74](https://github.com/andrewthetechie/jelly-swipe/commit/b7d8f7458122ae6d3d523708a40cb4ff1c71b2c5))
* **31:** WR-03 handle ValueError on page parameter with proper error response ([c21a3c4](https://github.com/andrewthetechie/jelly-swipe/commit/c21a3c47306a69b3df5c7d94dfbf3806dd4c692f))
* **31:** WR-04 add authentication to room status and stream endpoints ([278d477](https://github.com/andrewthetechie/jelly-swipe/commit/278d4778f8c510bdc4da6068742c619624db1eb0))
* **31:** WR-05 use secrets for pairing code with collision detection ([2480a6d](https://github.com/andrewthetechie/jelly-swipe/commit/2480a6dabc0319919993bdd00b3b4f8dba9dbf21))
* **31:** WR-06 capture validated JELLYFIN_URL at module level to prevent SSRF bypass ([18c4723](https://github.com/andrewthetechie/jelly-swipe/commit/18c4723c4d83ff69c0e61ca6076c7a7ede776a36))
* **33-02:** update boot validation test to check config.py after Phase 33 extraction ([963d31a](https://github.com/andrewthetechie/jelly-swipe/commit/963d31a94b1c4ff876d28e5b1826486dfcdba2ac))
* **35-05:** apply three surgical fixes to test_routes_proxy.py ([55a919d](https://github.com/andrewthetechie/jelly-swipe/commit/55a919de427f51d053a58a38d9c962baf98d65ab))
* **35-05:** migrate test_error_handling.py to FastAPI TestClient ([0055399](https://github.com/andrewthetechie/jelly-swipe/commit/00553990d6d1b26ec3a5c44f63ce6190e5597fb2))
* **auth:** enforce verified identity across protected routes ([33b785b](https://github.com/andrewthetechie/jelly-swipe/commit/33b785b43af18159226503db841eb3532e40d3f5))
* default SQLite path to project data/ for local dev ([fd0e11b](https://github.com/andrewthetechie/jelly-swipe/commit/fd0e11b8dccc13103f81b04cb25f43f13ed36d0e))
* **EPIC-09:** route test coverage + CSP compliance (v1.5) ([#26](https://github.com/andrewthetechie/jelly-swipe/issues/26)) ([f5c193d](https://github.com/andrewthetechie/jelly-swipe/commit/f5c193d8ce86a8f927048815de6ee2f4e75496b4))
* **EPIC-10:** cleanup data bind mount usage ([#22](https://github.com/andrewthetechie/jelly-swipe/issues/22)) ([5a2924b](https://github.com/andrewthetechie/jelly-swipe/commit/5a2924b45f01d526ecd93545d83fe868253188c1))
* issue 33 and 32 ([#34](https://github.com/andrewthetechie/jelly-swipe/issues/34)) ([08be1ec](https://github.com/andrewthetechie/jelly-swipe/commit/08be1ec5594ea6036b1666685b90c1498926a39a))
* **jellyfin:** support API-key mode user-id fallback ([10b3b6e](https://github.com/andrewthetechie/jelly-swipe/commit/10b3b6efbab6a64c62df01c4ebff52b8f988f8e1))
* resolve ruff E402/F401 errors; add pre-commit config ([b2bb87b](https://github.com/andrewthetechie/jelly-swipe/commit/b2bb87b543434a3b274d241c9ffd2c800c504a50))


### Documentation

* **01:** capture phase context ([4f6ecec](https://github.com/andrewthetechie/jelly-swipe/commit/4f6ececa9aa80634a10fb8210fbeb18674407d0d))
* **01:** execute phase 1 — add plan summaries (CFG-01..03 verified) ([76d333c](https://github.com/andrewthetechie/jelly-swipe/commit/76d333ca58e70680fcab7aec579587405928c6eb))
* **02:** capture phase context ([6eef476](https://github.com/andrewthetechie/jelly-swipe/commit/6eef476cb70cf9f9d17be8e1e766ab23cb8f9cf6))
* **03:** capture phase 3 discuss context ([a266a2a](https://github.com/andrewthetechie/jelly-swipe/commit/a266a2aea363cd8552b22499a1fcd9c0c53a3ada))
* **03:** execute phase — summaries + README recovery step + JAUTH traceability ([a184772](https://github.com/andrewthetechie/jelly-swipe/commit/a184772e4d540d00e7df280a478bb4422b7f4bd0))
* **03:** plan phase — RESEARCH + PLAN-01/02 (Jellyfin auth) ([cd76fb0](https://github.com/andrewthetechie/jelly-swipe/commit/cd76fb0a8734eceda19f0d6afd778124f69df2b0))
* **03:** remove superseded 03-PLAN-*.md filenames from git index ([a81bae2](https://github.com/andrewthetechie/jelly-swipe/commit/a81bae242280ac4d51708ba949fc10f0ef9df523))
* **03:** rename plans to 03-NN-PLAN.md for GSD phase-plan-index ([42bf3b2](https://github.com/andrewthetechie/jelly-swipe/commit/42bf3b2362ab8c083883143512295a093c17aedc))
* **04:** add remaining plan + sync state and roadmap ([d7cff21](https://github.com/andrewthetechie/jelly-swipe/commit/d7cff2196618ee2feaa0f7a70229e421a98926ca))
* **04:** capture phase 4 discuss context ([9d817ee](https://github.com/andrewthetechie/jelly-swipe/commit/9d817eec03ad4abdb2944a5000832f56fd92b0e5))
* **04:** execute phase — summaries + context alignment + JLIB traceability ([f3ee30b](https://github.com/andrewthetechie/jelly-swipe/commit/f3ee30b3684d41b332d59808c77393e516e9558a))
* **05:** add root causes from diagnosis ([1a4c258](https://github.com/andrewthetechie/jelly-swipe/commit/1a4c258de86b929bb667d201045219860965755c))
* **05:** capture phase 5 discuss context ([5a113c4](https://github.com/andrewthetechie/jelly-swipe/commit/5a113c4100757bb24dda2dd6fafdf936d04f703f))
* **06:** add phase research validation and plans ([193dba6](https://github.com/andrewthetechie/jelly-swipe/commit/193dba6250e2d13a4bc80ad382c374923eaf22eb))
* **06:** capture phase context ([5ac6a4a](https://github.com/andrewthetechie/jelly-swipe/commit/5ac6a4a4e235f3ef1d9da7775505c485814f6420))
* **07:** capture phase context ([aaa7218](https://github.com/andrewthetechie/jelly-swipe/commit/aaa72185363ed89f015f75c54c6f54c0a8799a77))
* **08-01:** add Jellyfin-forward operator E2E narrative (08-E2E.md) ([10c7809](https://github.com/andrewthetechie/jelly-swipe/commit/10c780959d8680647b77b58a96375d56f6a33952))
* **08-01:** add plan summary ([48b6a97](https://github.com/andrewthetechie/jelly-swipe/commit/48b6a9708877a6f51e7b80a74904598e6e98a88c))
* **08-02:** add 03-VALIDATION and complete 01-VALIDATION (task 08-02-01) ([4ca0543](https://github.com/andrewthetechie/jelly-swipe/commit/4ca0543cd6c76eaa0e4137a8ff6b23f9c71fa100))
* **08-02:** add 04-VALIDATION; complete 02 and 05 validation (task 08-02-02) ([c96f06e](https://github.com/andrewthetechie/jelly-swipe/commit/c96f06efbefe980cec003c1c74504e6893d8c922))
* **08-02:** add plan summary ([46069d1](https://github.com/andrewthetechie/jelly-swipe/commit/46069d137dcbeca81674274f4bb5509177842cb8))
* **08-03:** add plan summary ([0f72c87](https://github.com/andrewthetechie/jelly-swipe/commit/0f72c87d7c56a005595267125a08bb4b3e304135))
* **08-03:** refresh milestone audit, complete 08-VALIDATION, trace Phase 8 in REQUIREMENTS ([44f798c](https://github.com/andrewthetechie/jelly-swipe/commit/44f798c5feabf76b93a953eb29f6bb334f2951fa))
* **08:** add code review skip and phase verification ([bf2c1f0](https://github.com/andrewthetechie/jelly-swipe/commit/bf2c1f0153cbc9a3b6e78eecf1a924afaa510496))
* **08:** capture phase context ([dfd5a4e](https://github.com/andrewthetechie/jelly-swipe/commit/dfd5a4e1db842c7833d80b714b3cb3b0f65b96e0))
* **09:** plan phase — context, UI-SPEC, research, validation, patterns, plans ([d122136](https://github.com/andrewthetechie/jelly-swipe/commit/d122136be9ae61f14751389bee3f0dc185030d02))
* **10-01:** add plan summary ([59f18a1](https://github.com/andrewthetechie/jelly-swipe/commit/59f18a10c0fd98d5816eaed033cf23ae0dc25209))
* **10-02:** add plan summary ([aabe67d](https://github.com/andrewthetechie/jelly-swipe/commit/aabe67dc663e344a8e089ad2998b9f0bd1593a2e))
* **10:** add phase plans (uv lockfile) ([0f0a4bc](https://github.com/andrewthetechie/jelly-swipe/commit/0f0a4bcf8f01d1a5cfb678886d2dd966342a36b8))
* **10:** align py_compile action with acceptance ([f8502bc](https://github.com/andrewthetechie/jelly-swipe/commit/f8502bcd4f9cef1865ebd9f01f71feb1d491c356))
* **10:** capture phase context ([e016ba3](https://github.com/andrewthetechie/jelly-swipe/commit/e016ba3f1d5d4c9547d5db333e3db583f224fc83))
* **10:** clarify py_compile includes __init__ ([ec58124](https://github.com/andrewthetechie/jelly-swipe/commit/ec5812468c0c40dd646cc55a25110aa90472ba26))
* **11-01:** complete package structure plan ([05487c8](https://github.com/andrewthetechie/jelly-swipe/commit/05487c8386acbec13df3a56406d4a9357fc04b62))
* **11-02:** complete database module and Flask app migration plan ([f21227d](https://github.com/andrewthetechie/jelly-swipe/commit/f21227df69d710885eaf7fd9c7edf377c6599700))
* **11-03:** complete templates and static assets package data plan ([1d11051](https://github.com/andrewthetechie/jelly-swipe/commit/1d11051fd1caf6227f060f11bf279160b9a5790f))
* **11-04:** complete package layout migration plan ([a130aaf](https://github.com/andrewthetechie/jelly-swipe/commit/a130aafaefaae86bae97d0503fc7a387bfec0178))
* **11:** complete phase 11 - jellyswipe package layout ([f61cf1b](https://github.com/andrewthetechie/jelly-swipe/commit/f61cf1b6d506e95722b20971bcf5f6fabe5b44a0))
* **11:** create gap closure plan for SSE stream gevent workers ([3f735c3](https://github.com/andrewthetechie/jelly-swipe/commit/3f735c3e32e143dad1f586011e5eda18518ad5b3))
* **11:** create phase plan - jellyswipe package layout ([7ee2588](https://github.com/andrewthetechie/jelly-swipe/commit/7ee25881f829dd3b300ea29104f68be6d11bead8))
* **12:** capture phase context ([080c0aa](https://github.com/andrewthetechie/jelly-swipe/commit/080c0aab09f8cb8027474b9d68e7fd3ffd6361c6))
* **12:** complete docker-maintainer-docs phase ([a571488](https://github.com/andrewthetechie/jelly-swipe/commit/a571488fc66dea819f16fdbf0f4edbb19170e93b))
* **12:** create phase plan - Docker & maintainer docs ([a23fd85](https://github.com/andrewthetechie/jelly-swipe/commit/a23fd85cdee94d2944a4b54ecdc36d5b9e382e4c))
* **12:** research phase domain and validation plan ([02b0753](https://github.com/andrewthetechie/jelly-swipe/commit/02b075341dde871eeb5abf59addb309cb3f9817c))
* **13-03:** complete plan 13-03 verification ([f3a71ea](https://github.com/andrewthetechie/jelly-swipe/commit/f3a71ea453f9bb812276061e9742a04e1b73d47d))
* **13-03:** record plan 13-01 and 13-02 completion ([4cee56b](https://github.com/andrewthetechie/jelly-swipe/commit/4cee56bea083aac4a0a7a2361aa64170678ed2e0))
* **13:** create phase plans to remove Plex support ([21337f0](https://github.com/andrewthetechie/jelly-swipe/commit/21337f0de8148682502a75908cda8ad61ef7e97c))
* **18-01:** record execution summary ([9dcf711](https://github.com/andrewthetechie/jelly-swipe/commit/9dcf7110551c768d6fee67c14aa35c4db085ed2f))
* **18:** add phase research and validation strategy ([62dc8ab](https://github.com/andrewthetechie/jelly-swipe/commit/62dc8abeaecb84a45e18e6da686ce69e702faff0))
* **18:** capture phase context ([92ca410](https://github.com/andrewthetechie/jelly-swipe/commit/92ca410776289faf1d41b0a3020a86cd247b4505))
* **18:** create execution plan ([c0d56ed](https://github.com/andrewthetechie/jelly-swipe/commit/c0d56ed5dfd85f6434c9228480492017a3cb5218))
* **19:** add research and executable plan ([d9e1d61](https://github.com/andrewthetechie/jelly-swipe/commit/d9e1d61256e8ab16f33f836dd856ebefc0159c79))
* **19:** capture phase context ([c283acb](https://github.com/andrewthetechie/jelly-swipe/commit/c283acb0e7de855148fcd7872b00d1ee40761081))
* **19:** record execution summary and phase completion ([2a18f40](https://github.com/andrewthetechie/jelly-swipe/commit/2a18f4010cea83f0eb47d1d9f9893b801f9fd027))
* **20:** add research and executable plan ([74590d1](https://github.com/andrewthetechie/jelly-swipe/commit/74590d18aa98580f64656e8376fc61513c092859))
* **20:** capture phase context ([9864361](https://github.com/andrewthetechie/jelly-swipe/commit/98643617ac867c38bf75c54101aea7d89175b456))
* **20:** mark security regression phase complete ([de29992](https://github.com/andrewthetechie/jelly-swipe/commit/de29992122bd3da30398ef93d94a77248482ee6c))
* **30-01:** complete package-deployment-infrastructure plan — FastAPI/Uvicorn stack ([048f560](https://github.com/andrewthetechie/jelly-swipe/commit/048f560a574ec03a6c4ef39c8031e597f1191bd3))
* **30:** add code review report ([bb4a6cd](https://github.com/andrewthetechie/jelly-swipe/commit/bb4a6cd436f4f38e2b5b0e43b4d9bd52e63715f7))
* **30:** capture phase context ([b96e18a](https://github.com/andrewthetechie/jelly-swipe/commit/b96e18a78529bbaa5846b8062fe3d19a25db9804))
* **30:** create phase plan — package and deployment infrastructure ([fb6ea37](https://github.com/andrewthetechie/jelly-swipe/commit/fb6ea37dbad6731fc4262a651d35cd1196eb1fa6))
* **30:** create phase plan — swap Flask/Gunicorn for FastAPI/Uvicorn stack ([3d9f6b2](https://github.com/andrewthetechie/jelly-swipe/commit/3d9f6b26e16dadc122017a30570c06631aab68ae))
* **31-01:** complete FastAPI app factory and session middleware plan summary ([d487040](https://github.com/andrewthetechie/jelly-swipe/commit/d4870403e49a73f88cd57cb6d4463dd2d1fc5ff4))
* **31:** add code review report ([4ac4a83](https://github.com/andrewthetechie/jelly-swipe/commit/4ac4a83f39bfaab0738996ad9a0add4423f55973))
* **31:** add code review report ([6fe4494](https://github.com/andrewthetechie/jelly-swipe/commit/6fe4494cb0611591835d0645acbb3aebc00a7788))
* **31:** add decision coverage to plan must_haves ([6f883a1](https://github.com/andrewthetechie/jelly-swipe/commit/6f883a1a8f54f68a9e77fb11277cc3ee535ec145))
* **31:** add UI design contract for FastAPI app factory phase ([67b0593](https://github.com/andrewthetechie/jelly-swipe/commit/67b0593a12f65186bb15b10c0d248ea30b97656d))
* **31:** capture phase context ([1aa6c00](https://github.com/andrewthetechie/jelly-swipe/commit/1aa6c00986434088e255d953d4041f0661d06131))
* **31:** create phase plan ([df23236](https://github.com/andrewthetechie/jelly-swipe/commit/df23236436fe2a7f0eb59a211f925e4eacf93538))
* **32-01:** complete auth rewrite and dependency injection layer plan ([11e563c](https://github.com/andrewthetechie/jelly-swipe/commit/11e563ccb4c73a72c80e1638ab9314d7ebdfd4ba))
* **32:** add code review report ([44efadb](https://github.com/andrewthetechie/jelly-swipe/commit/44efadb2da6bf007eb472561b4f81db3aff279cc))
* **32:** add code review report ([f02dd66](https://github.com/andrewthetechie/jelly-swipe/commit/f02dd66199017fe67e16be02b70143036d5e9c27))
* **32:** capture phase context ([21a922f](https://github.com/andrewthetechie/jelly-swipe/commit/21a922f249dcf6c7896a946282c45347d181315f))
* **32:** create phase plan — auth rewrite and dependency injection layer ([b991505](https://github.com/andrewthetechie/jelly-swipe/commit/b9915055b2b66dc12cac12ae6d4061dcdc1ff080))
* **32:** research auth rewrite and DI layer ([624b8f7](https://github.com/andrewthetechie/jelly-swipe/commit/624b8f720eb74d00da25b7e68374431b21c12cb9))
* **33-01:** complete [create config.py and extract routers] plan ([ac5dd24](https://github.com/andrewthetechie/jelly-swipe/commit/ac5dd2409d1a3472070dbad8066c9c10048b1928))
* **33-02:** complete [rooms router and thin app factory] plan ([ea6d8b6](https://github.com/andrewthetechie/jelly-swipe/commit/ea6d8b6b1738189bd2c9ce0c1750050a3242b1cc))
* **33:** add code review report ([e65aa74](https://github.com/andrewthetechie/jelly-swipe/commit/e65aa7437a374a860ca3c06f89d99af5f1f152f6))
* **33:** capture phase context ([8d22a98](https://github.com/andrewthetechie/jelly-swipe/commit/8d22a98319e59dbf94ab962046861ebae939bfdd))
* **33:** create phase plan — 2 plans for router extraction ([4c64915](https://github.com/andrewthetechie/jelly-swipe/commit/4c6491585e2e65b336851fb111aced4a72353d3e))
* **34:** capture phase context ([f715525](https://github.com/andrewthetechie/jelly-swipe/commit/f71552580f6b5f80cd3515805dd843c0a8e62ea9))
* **34:** complete Phase 34 - SSE Route Migration ([651514e](https://github.com/andrewthetechie/jelly-swipe/commit/651514e3d3add83ec5ef715d08f57d3ee2007216))
* **35-01:** complete test suite foundation plan ([494c5d2](https://github.com/andrewthetechie/jelly-swipe/commit/494c5d2fa3a877f0ce0cc0492c52cc2dc29be70b))
* **35-02:** complete room and XSS test migration plan ([854f8a2](https://github.com/andrewthetechie/jelly-swipe/commit/854f8a20c6bd1dee53eac49ca2720f1312e9d389))
* **35-03:** complete Migrate Real-Auth Test Files plan ([c8c89a2](https://github.com/andrewthetechie/jelly-swipe/commit/c8c89a247eb0cd7996c20dab2f271f5d19a8fd90))
* **35-04:** complete test_routes_sse.py migration plan ([71f8392](https://github.com/andrewthetechie/jelly-swipe/commit/71f83924f9485c4b1d4268bda0ff3f9e808a1416))
* **35-05:** complete plan 05 - migrate test_routes_proxy.py and test_error_handling.py ([5ad5dbc](https://github.com/andrewthetechie/jelly-swipe/commit/5ad5dbca750afe69925ab5b1c9621753acce2879))
* **35:** capture phase context ([2f869ee](https://github.com/andrewthetechie/jelly-swipe/commit/2f869ee3b20dfdd0184f3f4eaf98973876fad216))
* **35:** create phase plan — test suite migration and full validation ([b381e3d](https://github.com/andrewthetechie/jelly-swipe/commit/b381e3d7f01dff83b9fcc4298f7353b9bd693de5))
* **35:** research phase domain ([347cddf](https://github.com/andrewthetechie/jelly-swipe/commit/347cddfbdfba029be7f79fe0c9894eb8b64b11ea))
* add ADR and PRD for next task ([2adc0d8](https://github.com/andrewthetechie/jelly-swipe/commit/2adc0d8c174597a75f91d8ddee3f251c6c23a915))
* add andrewthetechie as a contributor for code, and ideas ([#25](https://github.com/andrewthetechie/jelly-swipe/issues/25)) ([803e0de](https://github.com/andrewthetechie/jelly-swipe/commit/803e0dea015e9e2f6b351548ec1a14fd23fff159))
* add Bergasha as a contributor for code, and ideas ([#24](https://github.com/andrewthetechie/jelly-swipe/issues/24)) ([d42a7f0](https://github.com/andrewthetechie/jelly-swipe/commit/d42a7f045240e6e2ca9cf14263120937f8b08be2))
* add Jellyfin milestone research ([86924f2](https://github.com/andrewthetechie/jelly-swipe/commit/86924f2984ea84586995c72b4bc4810226e41c84))
* add roadmap, state, stack research, and GSD Cursor rules ([7d7eeac](https://github.com/andrewthetechie/jelly-swipe/commit/7d7eeaccb3dbc22ef99eff80faa1abe104c286b1))
* clarify phase 2 success criteria for Jellyfin mode ([9910d9f](https://github.com/andrewthetechie/jelly-swipe/commit/9910d9f2f29da53854f34cd1a56fb8ed6f9e6588))
* clear previous phase artifacts for v1.4 ([c4fb982](https://github.com/andrewthetechie/jelly-swipe/commit/c4fb982fe2e7a0f4fb7ce8533f05de076ac10d4c))
* **codebase:** refresh architecture map post-EPIC-05/06 ([6d97aa6](https://github.com/andrewthetechie/jelly-swipe/commit/6d97aa6017ad07bb4eb15d8bf6024cdb3a076a97))
* create milestone v1.2 roadmap (3 phases) ([b0d0c8d](https://github.com/andrewthetechie/jelly-swipe/commit/b0d0c8d1fe29d3eaa9676ce3b1d4d55226614a3f))
* create milestone v1.4 roadmap (3 phases) ([28e5153](https://github.com/andrewthetechie/jelly-swipe/commit/28e5153d1b2eed33982ed674ddbcb368ecb056ea))
* create milestone v2.0 roadmap (6 phases, 9 requirements) ([8cc1b95](https://github.com/andrewthetechie/jelly-swipe/commit/8cc1b95648afe8cef5d9e610fbe89137359d0305))
* defer incomplete Phase 1/3/4 items to backlog ([1b4b590](https://github.com/andrewthetechie/jelly-swipe/commit/1b4b590f6db1d7cb4787fc0f8926e5d227a66d9e))
* define milestone v1.2 requirements ([5a8ac15](https://github.com/andrewthetechie/jelly-swipe/commit/5a8ac158dd5a0fead4c514ef9bbba81488ed3561))
* define milestone v1.4 requirements ([339214e](https://github.com/andrewthetechie/jelly-swipe/commit/339214ef84508f68ca21ca7795e9cfdbcdce6915))
* define milestone v2.0 requirements (9 requirements, Pydantic deferred to v2.1) ([a2ee9ad](https://github.com/andrewthetechie/jelly-swipe/commit/a2ee9adca7e003635d993025a97ca5915ff3ca84))
* fix milestone audit link in archived v1.0 REQUIREMENTS ([c99940b](https://github.com/andrewthetechie/jelly-swipe/commit/c99940bf446ca02e36bf32d137d2fc11566b3667))
* fix STATE focus after phase 08; mark Phase 8 complete in ROADMAP ([6377c04](https://github.com/andrewthetechie/jelly-swipe/commit/6377c04d06b20485e644dafb591a9387501ac3fd))
* initialize GSD project for Jellyfin milestone ([6954ec8](https://github.com/andrewthetechie/jelly-swipe/commit/6954ec8260d12fb950fd5e36b2bdd025ffcbd6a5))
* map existing codebase ([bbbd0bf](https://github.com/andrewthetechie/jelly-swipe/commit/bbbd0bfdbc332e6d20a7c5e42196578a8c305eac))
* **phase-06-01:** add Phase 1 CFG verification artifact ([649fc73](https://github.com/andrewthetechie/jelly-swipe/commit/649fc73fa8e50e394cd915c9b5134bda0a71d630))
* **phase-06-02:** add Phase 2 ARC verification artifact ([01fc38a](https://github.com/andrewthetechie/jelly-swipe/commit/01fc38a636ef77cb59074b06d98f263cbef1e28c))
* **phase-06-03:** Phase 6 closure index and REQUIREMENTS sync ([f725ca9](https://github.com/andrewthetechie/jelly-swipe/commit/f725ca9051111bf664bab26181e80c2b40a194f3))
* **phase-06:** mark Phase 6 complete in ROADMAP and STATE ([fef95ee](https://github.com/andrewthetechie/jelly-swipe/commit/fef95ee62ffd75fbcfa11a7a78dec058dd56bcef))
* **phase-06:** skip code review (planning-only changes) ([04fbced](https://github.com/andrewthetechie/jelly-swipe/commit/04fbcedf57919b410baceddc524deff2d55ff7e1))
* **phase-08:** add research, Nyquist validation strategy, and three executable plans ([50e1748](https://github.com/andrewthetechie/jelly-swipe/commit/50e1748f12d7cce8a1aa08abde293641545d369c))
* **phase-08:** complete phase execution ([bc46955](https://github.com/andrewthetechie/jelly-swipe/commit/bc469551d9b266fef9e6ce424656bafca6d4a3ad))
* **phase-08:** evolve PROJECT.md after phase completion ([cb99ce0](https://github.com/andrewthetechie/jelly-swipe/commit/cb99ce07d123f0fd34f07947fc0afe9ef36f0f24))
* **phase-10:** verification, review, PROJECT/STATE after phase complete ([a7567fa](https://github.com/andrewthetechie/jelly-swipe/commit/a7567facde767a7fb88bb7cc460c8d448f7cd3e6))
* **phase-18:** complete phase execution ([fed01e5](https://github.com/andrewthetechie/jelly-swipe/commit/fed01e531486599a54dea1cd6f7678bbda2153ec))
* **phase-18:** evolve PROJECT.md after phase completion ([fe587a0](https://github.com/andrewthetechie/jelly-swipe/commit/fe587a03e685e60edd9ebc89bf123d0311183eb2))
* **phase-30:** complete phase execution ([ce58cd4](https://github.com/andrewthetechie/jelly-swipe/commit/ce58cd4d7c166dcacac951bd5aad985478bf009b))
* **phase-31:** complete phase execution ([9d1404e](https://github.com/andrewthetechie/jelly-swipe/commit/9d1404e7055b7b61b7e37df4e0436fe8a202cffb))
* **phase-31:** update tracking after wave 1 ([592477e](https://github.com/andrewthetechie/jelly-swipe/commit/592477eceee3d5b102a4a3eeff7e91a2448c905a))
* **phase-33:** complete phase execution ([4984b5d](https://github.com/andrewthetechie/jelly-swipe/commit/4984b5d12a3ba4c73e994e1def571d211db4c501))
* **phase-33:** evolve PROJECT.md after phase completion ([423fe6f](https://github.com/andrewthetechie/jelly-swipe/commit/423fe6f58e48a4a4ef5198daf11dd9362ba792a9))
* **phase-33:** update tracking after wave 2 ([280fcd5](https://github.com/andrewthetechie/jelly-swipe/commit/280fcd562442250ad322ecc18529800e45d36a15))
* **phase-34:** create SSE route migration plan (2 plans, 2 waves) ([bb36b1c](https://github.com/andrewthetechie/jelly-swipe/commit/bb36b1cbdb7f5ae4f2dc0bbae9d72b095e2013a6))
* **phase-35:** create phase plan ([31a79d4](https://github.com/andrewthetechie/jelly-swipe/commit/31a79d42f8947d93b820efd0a50f59971b343c73))
* **roadmap:** add gap closure phases 6-8 ([cf323b7](https://github.com/andrewthetechie/jelly-swipe/commit/cf323b7f53b8490f5af4d4cc128ea0f5d0dea890))
* **roadmap:** check off backlog item 999.3 planning artifact ([c223471](https://github.com/andrewthetechie/jelly-swipe/commit/c22347105f86c5fbad740259f495905100065bf2))
* **roadmap:** check off Phase 999.1 Phase 1 summary debt ([ca08abe](https://github.com/andrewthetechie/jelly-swipe/commit/ca08abed18b2c6ff5d1674ab1bc9e2d8aec7cb10))
* **roadmap:** Phase 9 goal and plan breakdown after plan-phase ([6b2765e](https://github.com/andrewthetechie/jelly-swipe/commit/6b2765e16d5da83d95c5056e990094ee4c3e8381))
* start milestone v1.2 uv and jellyswipe package layout ([edacbd9](https://github.com/andrewthetechie/jelly-swipe/commit/edacbd969ebdbcb93e97db27d8a3d427c84ba275))
* start milestone v1.4 Authorization Hardening ([190475d](https://github.com/andrewthetechie/jelly-swipe/commit/190475dfe54bef937a0b5b93b32fc2a034b8bb21))
* start milestone v2.0 Flask → FastAPI + MVC Refactor ([0ac0a67](https://github.com/andrewthetechie/jelly-swipe/commit/0ac0a67ddbb528eaf75cb06b2ff2075fc32e89ca))
* **state:** advance to phase 5 after gsd-next ([564ed6d](https://github.com/andrewthetechie/jelly-swipe/commit/564ed6d9cf56ddacc0d23c64b26291a035fd6cee))
* **state:** align focus after phase 3 discuss chain ([eb2471f](https://github.com/andrewthetechie/jelly-swipe/commit/eb2471f11d06c78c227714ac7dcc4076552ed2be))
* **state:** align resume file with phase 2 context ([91f585e](https://github.com/andrewthetechie/jelly-swipe/commit/91f585e292ee6dc13eaa2af60d3606d2d82cbc8a))
* **state:** fix frontmatter after phase 10 plan ([78617ba](https://github.com/andrewthetechie/jelly-swipe/commit/78617baea597d42068900604db07ca856be94c38))
* **state:** mark phase 18 planned ([8234d03](https://github.com/andrewthetechie/jelly-swipe/commit/8234d030d32cadf12dd6105abf9aabc7297c6e0e))
* **state:** mark phase 19 planned ([291f938](https://github.com/andrewthetechie/jelly-swipe/commit/291f938affdf9af43f8ee44b37d96d61b5e580e8))
* **state:** mark phase 20 planned ([5ec808b](https://github.com/andrewthetechie/jelly-swipe/commit/5ec808b90c57d34c721681a81e59c55a4afbf023))
* **state:** Phase 01 complete — point next step at 999.2 / plan-phase 3 ([fbb2ba9](https://github.com/andrewthetechie/jelly-swipe/commit/fbb2ba95f076e419599a3a6f6c6ef3316aec2bf6))
* **state:** Phase 03 planned — sync STATE + roadmap 999.2 ([72632c0](https://github.com/andrewthetechie/jelly-swipe/commit/72632c0091af7c3778f92ea69573c7c1b32c2f49))
* **state:** point resume to phase 07 context ([0cda91a](https://github.com/andrewthetechie/jelly-swipe/commit/0cda91a31cee3d1b7f63da63de1d4e66e1e59c79))
* **state:** record phase 07 context session ([f61a075](https://github.com/andrewthetechie/jelly-swipe/commit/f61a0750b6310f77cf872a01ae30a25297b3911f))
* **state:** record phase 08 context session ([8c2b358](https://github.com/andrewthetechie/jelly-swipe/commit/8c2b358334349bd2ac9b6f2ed9576a29d9060eb9))
* **state:** record phase 1 discuss session ([59428ec](https://github.com/andrewthetechie/jelly-swipe/commit/59428ec9dbf87fa159cc30358a393b4f226149d9))
* **state:** record phase 10 context session ([f55dac9](https://github.com/andrewthetechie/jelly-swipe/commit/f55dac930376829e774e7e85c822150932bf61f8))
* **state:** record phase 12 context session ([57b501a](https://github.com/andrewthetechie/jelly-swipe/commit/57b501ac03c66819051c551f6dc591c503d0aa5d))
* **state:** record phase 18 context session ([4cbe039](https://github.com/andrewthetechie/jelly-swipe/commit/4cbe039bfb2ce10444956a6f149311513901a78c))
* **state:** record phase 19 context session ([199e48d](https://github.com/andrewthetechie/jelly-swipe/commit/199e48dfcb97e80bb0bf0b48f1e0f10852a990ad))
* **state:** record phase 2 context session ([2a9df10](https://github.com/andrewthetechie/jelly-swipe/commit/2a9df10e8859854344e6f80e1eb7a4cd64b00ac6))
* **state:** record phase 20 context session ([18d84a3](https://github.com/andrewthetechie/jelly-swipe/commit/18d84a3444c6c72864101810e38a7d690937a8f9))
* **state:** record phase 3 context session ([b11a56f](https://github.com/andrewthetechie/jelly-swipe/commit/b11a56fddc65906f161947aa93c64f856f570605))
* **state:** record phase 30 context session ([b16651f](https://github.com/andrewthetechie/jelly-swipe/commit/b16651fefc60939462103121dbcb52e4b76a437c))
* **state:** record phase 31 context session ([c083856](https://github.com/andrewthetechie/jelly-swipe/commit/c083856a5b39a529eb8b0657c4510dabf55106f4))
* **state:** record phase 32 context session ([783b654](https://github.com/andrewthetechie/jelly-swipe/commit/783b6542b59c728bf8540f124bb581fc1739e8e5))
* **state:** record phase 33 context session ([c3293d7](https://github.com/andrewthetechie/jelly-swipe/commit/c3293d79175229fdb2614eb67d04b5cf4ba373e0))
* **state:** record phase 34 context session ([7c60991](https://github.com/andrewthetechie/jelly-swipe/commit/7c609911b67c7234ce006e127181e6c5f060bce9))
* **state:** record phase 35 context session ([ca9c327](https://github.com/andrewthetechie/jelly-swipe/commit/ca9c32793c36af987e1e0d061ba1d848b16af727))
* **state:** record phase 6 context session ([0691ac3](https://github.com/andrewthetechie/jelly-swipe/commit/0691ac3d5d646a39b8cb1a93f7448ab71160c422))
* update STATE.md session continuity for v2.0 milestone init complete ([a9982b5](https://github.com/andrewthetechie/jelly-swipe/commit/a9982b5bc6e7f3166fb19c3a3104bcebfed3a3e6))
* **v1.2:** complete milestone v1.2 - uv + jellyswipe package + Docker-only + Plex removal ([ca51b7e](https://github.com/andrewthetechie/jelly-swipe/commit/ca51b7eb18d2db8eecc1bf49da83d1e16a85c2aa))
* v2.0 Flask-&gt;FastAPI migration research complete ([8f94b4c](https://github.com/andrewthetechie/jelly-swipe/commit/8f94b4c01bbbdfafe0ba26b9915fb96bc5a59300))
