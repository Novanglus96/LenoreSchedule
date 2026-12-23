# [0.1.0](https://github.com/Novanglus96/LenoreSchedule/compare/v0.0.1...v0.1.0) (2026-12-23)


### Bug Fixes

* add .dockerignore and mount logs as a named volume ([#24](https://github.com/Novanglus96/LenoreSchedule/issues/24)) ([decc51f](https://github.com/Novanglus96/LenoreSchedule/commit/decc51f861683594fc8d7dccc90c1ddd748d8749))
* admin dashboard jazzmin theme ([f08d00c](https://github.com/Novanglus96/LenoreSchedule/commit/f08d00c3865596729510c63380a9c9f4e16f0b4d))
* align single-container nginx and supervisord config with LenoreChore ([#32](https://github.com/Novanglus96/LenoreSchedule/issues/32)) ([34a892d](https://github.com/Novanglus96/LenoreSchedule/commit/34a892dc561e442de5659dc0e0d7ffb461ed3926))
* allow click-day to fire when clicking template or holiday chips in DayCell ([#44](https://github.com/Novanglus96/LenoreSchedule/issues/44)) ([5167378](https://github.com/Novanglus96/LenoreSchedule/commit/5167378ddaa4125ba610bbd81a52d9dfbc49f1c3))
* apply pending Debian security updates in the image build ([406c2d0](https://github.com/Novanglus96/LenoreSchedule/commit/406c2d037276b89ab8321c465e70a3b4591e8b9f))
* build issue ([c00975d](https://github.com/Novanglus96/LenoreSchedule/commit/c00975da091b332232f8fcf959a225c431d05b53))
* chown logs after management commands to prevent gunicorn permission error ([#33](https://github.com/Novanglus96/LenoreSchedule/issues/33)) ([3040f84](https://github.com/Novanglus96/LenoreSchedule/commit/3040f843796c010089b66a5a224771b8e955018c))
* chown logs directory in entrypoint to handle stale volume ownership ([#25](https://github.com/Novanglus96/LenoreSchedule/issues/25)) ([cf8c1f7](https://github.com/Novanglus96/LenoreSchedule/commit/cf8c1f77cc7cba6424e089fcdd35676030f9b1e1))
* chown SQLite db directory from SQL_DATABASE env var to support named volumes ([#42](https://github.com/Novanglus96/LenoreSchedule/issues/42)) ([c8f6c3d](https://github.com/Novanglus96/LenoreSchedule/commit/c8f6c3dbdda0479c8f798f088564ff5cf0a64d60))
* chown sqlite db file after migrate so app user can write to it ([#26](https://github.com/Novanglus96/LenoreSchedule/issues/26)) ([84a3255](https://github.com/Novanglus96/LenoreSchedule/commit/84a32555fa3bf6571164c90acbf28bbb76726d35))
* clear fixable HIGH/CRITICAL vulnerabilities in the shipped image ([4beb1e6](https://github.com/Novanglus96/LenoreSchedule/commit/4beb1e63218e9aa77fa61bd16a03d06b07df085c))
* clear start_time, end_time, and location when updating to full-day entry ([#16](https://github.com/Novanglus96/LenoreSchedule/issues/16)) ([35c7317](https://github.com/Novanglus96/LenoreSchedule/commit/35c731714fdbca88da1da8285f7c6e36445c558e))
* correct pay period number and add week suffix in PDF filename ([#57](https://github.com/Novanglus96/LenoreSchedule/issues/57)) ([37d51b7](https://github.com/Novanglus96/LenoreSchedule/commit/37d51b770539687f06851224d390b245832f18c3))
* correct site title, show entry type code, and prevent content truncation ([#62](https://github.com/Novanglus96/LenoreSchedule/issues/62)) ([f35a9d7](https://github.com/Novanglus96/LenoreSchedule/commit/f35a9d72468aebf60bf2eebb4cc20a733be3a6e8))
* create logs directory in Dockerfile so gunicorn app user can write to it ([#23](https://github.com/Novanglus96/LenoreSchedule/issues/23)) ([7bd5cc6](https://github.com/Novanglus96/LenoreSchedule/commit/7bd5cc6fbb38915bfe1c685f31b71da97833b30b))
* created groups api ([5a425c9](https://github.com/Novanglus96/LenoreSchedule/commit/5a425c9e2797578382de3ea9253fb3295a6a87e4))
* declare 200/401 response schemas on login endpoint ([b695b63](https://github.com/Novanglus96/LenoreSchedule/commit/b695b6398d5fd8d3b1e14f55619bc3f57f577197))
* **deps:** drop unused vite-plugin-html (domutils CVE-2026-145164/145165) ([5749ff3](https://github.com/Novanglus96/LenoreSchedule/commit/5749ff33de6d6a41725a7e62f032c91ba6e029ad))
* display entry type code inside hours parentheses as (7h SCH) ([#63](https://github.com/Novanglus96/LenoreSchedule/issues/63)) ([39691fa](https://github.com/Novanglus96/LenoreSchedule/commit/39691faef5b75de3b03e155628c04b96313b3665))
* entry type create failing from the admin GUI ([d5b6e52](https://github.com/Novanglus96/LenoreSchedule/commit/d5b6e52e07e31e396e2b6788d3afb4dba1440753))
* errors ([46d8444](https://github.com/Novanglus96/LenoreSchedule/commit/46d8444425d7f267f959ec9eb79ba987c7e8563d))
* handle missing payroll config gracefully on schedule view ([#39](https://github.com/Novanglus96/LenoreSchedule/issues/39)) ([9aeac68](https://github.com/Novanglus96/LenoreSchedule/commit/9aeac68358cb56ba6a952caa3fdc9d738d929ab5))
* hide VueQueryDevtools in production builds ([#28](https://github.com/Novanglus96/LenoreSchedule/issues/28)) ([3857701](https://github.com/Novanglus96/LenoreSchedule/commit/38577011f12d9a7b9173e1bdbbf61776ed865be0))
* include employees with no start_date and enforce calendar entry priority in schedule ([#41](https://github.com/Novanglus96/LenoreSchedule/issues/41)) ([5560bfd](https://github.com/Novanglus96/LenoreSchedule/commit/5560bfd1b1f9ce62cfb20a7b5493493269a42bf7))
* invalidate weeklySchedule cache on employee/template mutations and add multi-day template creation ([#40](https://github.com/Novanglus96/LenoreSchedule/issues/40)) ([a1e5df5](https://github.com/Novanglus96/LenoreSchedule/commit/a1e5df5a9cce9eea67eeb951fb5efa394670b21f))
* italicize unconfirmed override cells in PDF instead of c/u markers ([#68](https://github.com/Novanglus96/LenoreSchedule/issues/68)) ([e775d0d](https://github.com/Novanglus96/LenoreSchedule/commit/e775d0d90dee5e4546a51054d193f12db062da47))
* location shows only on calendar overrides at non-default location; fix chip centering ([#47](https://github.com/Novanglus96/LenoreSchedule/issues/47)) ([a69ed8a](https://github.com/Novanglus96/LenoreSchedule/commit/a69ed8af83af9fadcadcaa93fb0532fa2f1c2ec2))
* match /admin without trailing slash in nginx to prevent SPA fallback ([#29](https://github.com/Novanglus96/LenoreSchedule/issues/29)) ([af627ad](https://github.com/Novanglus96/LenoreSchedule/commit/af627ad65f8545b4b68ce4fcf8500cf78efd72b8))
* only show entry location when it differs from employee default, move to second line ([#46](https://github.com/Novanglus96/LenoreSchedule/issues/46)) ([1a53d62](https://github.com/Novanglus96/LenoreSchedule/commit/1a53d628bc24db16fa054075c93f4b95db4c0851))
* open Django Admin link in same window instead of new tab ([#58](https://github.com/Novanglus96/LenoreSchedule/issues/58)) ([dc83460](https://github.com/Novanglus96/LenoreSchedule/commit/dc834601356cc2d52469b39071170b3f0258275f))
* reddit post workflow ([4205add](https://github.com/Novanglus96/LenoreSchedule/commit/4205add6568012168a17a9ac5168b71088c857b0))
* refresh weekly schedule after division, group, location, holiday or payroll edits ([ed9a352](https://github.com/Novanglus96/LenoreSchedule/commit/ed9a35254b56155cb9d39d85abf669a1757517a1))
* remove proxy_intercept_errors from nginx to allow admin redirects through ([#30](https://github.com/Novanglus96/LenoreSchedule/issues/30)) ([b926211](https://github.com/Novanglus96/LenoreSchedule/commit/b9262114fe18c014cd8ba670261843df105c418d))
* remove redundant group label and correct pay period number ([#56](https://github.com/Novanglus96/LenoreSchedule/issues/56)) ([9d466f0](https://github.com/Novanglus96/LenoreSchedule/commit/9d466f08ec1033ae639bdeb7f69f5a896d9443c8))
* removed django_q2 ([bc08a1c](https://github.com/Novanglus96/LenoreSchedule/commit/bc08a1c629ef067a7dc08419c54802605689131a))
* removed django_q2 ([a0cc2dd](https://github.com/Novanglus96/LenoreSchedule/commit/a0cc2dd64812ddfdcbd9f7cc8234ceebbe374178))
* rename Docker image from lenoreschedule_app to lenoreschedule ([#22](https://github.com/Novanglus96/LenoreSchedule/issues/22)) ([0ffc70d](https://github.com/Novanglus96/LenoreSchedule/commit/0ffc70d517904796d07024db85e7a6a7d123ae66))
* replace deprecated django-allauth account settings ([#34](https://github.com/Novanglus96/LenoreSchedule/issues/34)) ([edbb26d](https://github.com/Novanglus96/LenoreSchedule/commit/edbb26d11c58fdbe8b032cb2617af0031d75bcd3))
* resolve auth before routing to prevent login redirect on page reload ([#20](https://github.com/Novanglus96/LenoreSchedule/issues/20)) ([b03d249](https://github.com/Novanglus96/LenoreSchedule/commit/b03d249e636c787dd0771fe04abf1b7bce2abab6))
* **security:** bump Django to 5.2.20 ([a3a6381](https://github.com/Novanglus96/LenoreSchedule/commit/a3a6381b56274f2028243861ee3e960573306790))
* setup initial colors and logos ([83e63e7](https://github.com/Novanglus96/LenoreSchedule/commit/83e63e7101d925d57b0b51d5cdcd33a4265b137a))
* setup initial frontend view ([c89c380](https://github.com/Novanglus96/LenoreSchedule/commit/c89c3802460a80aa9857644e6cdad9682a9b9b83))
* show non-default location in PDF cells for calendar overrides ([#67](https://github.com/Novanglus96/LenoreSchedule/issues/67)) ([a29285b](https://github.com/Novanglus96/LenoreSchedule/commit/a29285b9604bdd4575f7140ef85c4232af71ca95))
* typo in employee router ([9254ec2](https://github.com/Novanglus96/LenoreSchedule/commit/9254ec2c91484051eafb1d6fcdd098b039e31462))
* update readme ([162048f](https://github.com/Novanglus96/LenoreSchedule/commit/162048f314ff2203ef1f560f5394fd516329fa0c))
* update to build ([250af74](https://github.com/Novanglus96/LenoreSchedule/commit/250af74342f2c59954a507a9d9d336f9187ca61f))
* use 'c'/'u' confirmation indicators in PDF instead of symbols ([#66](https://github.com/Novanglus96/LenoreSchedule/issues/66)) ([9532cca](https://github.com/Novanglus96/LenoreSchedule/commit/9532ccaea0a716d0f593e146195f887581700bd3))


### Features

* accept an employee's default schedule for the week ([9b9bbc1](https://github.com/Novanglus96/LenoreSchedule/commit/9b9bbc1d0c8e1055b0a5527799aefacde285a732))
* add admin forms for entity management ([#38](https://github.com/Novanglus96/LenoreSchedule/issues/38)) ([458e4ad](https://github.com/Novanglus96/LenoreSchedule/commit/458e4ad8aca95793ebc60bbabeac5527eda204d7))
* add break time to schedule templates and overrides ([#60](https://github.com/Novanglus96/LenoreSchedule/issues/60)) ([0f4019f](https://github.com/Novanglus96/LenoreSchedule/commit/0f4019f22ec50f090fb301ce7f83bb30133608b2))
* add calendar entry overrides from the weekly schedule view ([#43](https://github.com/Novanglus96/LenoreSchedule/issues/43)) ([9a70b2f](https://github.com/Novanglus96/LenoreSchedule/commit/9a70b2f66e72ae4e92c0a3ea89f09f66bd274ee4))
* add frontend login with session auth and division-scoped access ([#19](https://github.com/Novanglus96/LenoreSchedule/issues/19)) ([105edef](https://github.com/Novanglus96/LenoreSchedule/commit/105edef4fc60678dd137bc30f25498e59da66272))
* add pay period title to schedule view and structured header to PDF ([#50](https://github.com/Novanglus96/LenoreSchedule/issues/50)) ([133e3e0](https://github.com/Novanglus96/LenoreSchedule/commit/133e3e09000e06ebfbc6689513489953668d5275)), closes [#1](https://github.com/Novanglus96/LenoreSchedule/issues/1)
* add PDF download for the current week's schedule ([#49](https://github.com/Novanglus96/LenoreSchedule/issues/49)) ([2bbc58a](https://github.com/Novanglus96/LenoreSchedule/commit/2bbc58ab99e433493a54e12e1c0d06e5cfd4f3b4))
* add ScheduleTemplate model and update CalendarEntry for overrides ([#15](https://github.com/Novanglus96/LenoreSchedule/issues/15)) ([6195422](https://github.com/Novanglus96/LenoreSchedule/commit/6195422e6f7a57cadd299f742724d4a70450d81e))
* add SQLite compose profile for postgres-free dev ([#17](https://github.com/Novanglus96/LenoreSchedule/issues/17)) ([d71abbf](https://github.com/Novanglus96/LenoreSchedule/commit/d71abbf09355d8277633f269cc5f5213fe23532a))
* add Today button to jump back to the current week on the schedule view ([#52](https://github.com/Novanglus96/LenoreSchedule/issues/52)) ([cc00090](https://github.com/Novanglus96/LenoreSchedule/commit/cc000907ea633ac0044ec33df565eee680e512dd))
* add UserProfile with division-scoped access control ([#18](https://github.com/Novanglus96/LenoreSchedule/issues/18)) ([eae8637](https://github.com/Novanglus96/LenoreSchedule/commit/eae8637dbba900696be3812adb02dcc920fa441d))
* add weekly division schedule endpoint with payroll week pagination ([#36](https://github.com/Novanglus96/LenoreSchedule/issues/36)) ([4c743cf](https://github.com/Novanglus96/LenoreSchedule/commit/4c743cfec8263e6238304fbec4a4c383e3cba40a))
* add weekly schedule frontend with payroll weeks endpoint ([#37](https://github.com/Novanglus96/LenoreSchedule/issues/37)) ([c527967](https://github.com/Novanglus96/LenoreSchedule/commit/c5279672f0e3d4084266a5daf056fbee3a3c27c8))
* added departments ([44cc78c](https://github.com/Novanglus96/LenoreSchedule/commit/44cc78c1b9680d7704e64b8a10c7615918c5bafd))
* added groups ([#9](https://github.com/Novanglus96/LenoreSchedule/issues/9)) ([a3a0e61](https://github.com/Novanglus96/LenoreSchedule/commit/a3a0e612b91b08a783e22bfb04c2f1e8c54d3b33))
* added location ([37bc64d](https://github.com/Novanglus96/LenoreSchedule/commit/37bc64d85731c782d27ed2efe5500668c068f565))
* added location, start date, end date to employees ([115b2d6](https://github.com/Novanglus96/LenoreSchedule/commit/115b2d62a7be6f607d9a91e2f41e4a3d2bbdb5d9))
* added service to calculate date of holiday for a year ([b550f20](https://github.com/Novanglus96/LenoreSchedule/commit/b550f20161e93eb23a7ec4ce89081762c9abee09))
* allow multiple overrides per day via hover add button ([#59](https://github.com/Novanglus96/LenoreSchedule/issues/59)) ([b12a49a](https://github.com/Novanglus96/LenoreSchedule/commit/b12a49a70dfb33e50757a9f6fa2ed51f1fab5924))
* append (observed) to observed holidays and add employee filter for schedule templates ([#54](https://github.com/Novanglus96/LenoreSchedule/issues/54)) ([7e3a755](https://github.com/Novanglus96/LenoreSchedule/commit/7e3a7551612622ab8bfa9b4cf633de8348eea0b2))
* consolidate frontend, backend, and nginx into single production container ([#21](https://github.com/Novanglus96/LenoreSchedule/issues/21)) ([d48784e](https://github.com/Novanglus96/LenoreSchedule/commit/d48784ea2b11a03074b5a5565550a386d9833cc4))
* created employees ([2f86aea](https://github.com/Novanglus96/LenoreSchedule/commit/2f86aeaf3e7ec99530775e6c74c53ebad566d9db))
* created holidays ([efd59c3](https://github.com/Novanglus96/LenoreSchedule/commit/efd59c34c6c48b2ef978cec00e1d224543207696))
* created payroll info model and services/apis ([#14](https://github.com/Novanglus96/LenoreSchedule/issues/14)) ([8ce5f35](https://github.com/Novanglus96/LenoreSchedule/commit/8ce5f35ea5df529f64af0a874f676dae566a79bb))
* default new overrides to the employee's template and location ([1cf106b](https://github.com/Novanglus96/LenoreSchedule/commit/1cf106beaf6a6535c037fbde823eaed2fb7fb5d5))
* drag and drop to reorder divisions ([9007b54](https://github.com/Novanglus96/LenoreSchedule/commit/9007b54628d357ef51a1afc787e0739c996de95a))
* editable entry types with codes, notes on schedule and PDF ([#61](https://github.com/Novanglus96/LenoreSchedule/issues/61)) ([b541c20](https://github.com/Novanglus96/LenoreSchedule/commit/b541c208794582ca9c42dcabe3bbf0eb1462824f))
* group employees by group within each division on schedule and PDF ([#55](https://github.com/Novanglus96/LenoreSchedule/issues/55)) ([2b88d49](https://github.com/Novanglus96/LenoreSchedule/commit/2b88d49d87b867439b0746f8369e889b70ad1986))
* hide ex-employees (past end date) from admin lists and dropdowns ([f43869e](https://github.com/Novanglus96/LenoreSchedule/commit/f43869e88f7d48ce6f32970390e651d6e3439a4c))
* improve day cell display with centered chips, hours, location, and confirmed state ([#45](https://github.com/Novanglus96/LenoreSchedule/issues/45)) ([dd9ada1](https://github.com/Novanglus96/LenoreSchedule/commit/dd9ada1fa159b09a3b1ab31dff81ff7952f63ccc))
* manual division sort order ([59b52a5](https://github.com/Novanglus96/LenoreSchedule/commit/59b52a58d50792eda84e24648fec7010d20bea64))
* PDF page per division with bolder division/group headers ([c158d07](https://github.com/Novanglus96/LenoreSchedule/commit/c158d0745187b5960b92cb811f32101cab2c50d7))
* promote alpha to beta for live beta testing ([dec6237](https://github.com/Novanglus96/LenoreSchedule/commit/dec623748efb5aa16d5c2eb94080370d58086ce3))
* remove duplicate entry code label and add confirm-all-overrides button per employee ([#64](https://github.com/Novanglus96/LenoreSchedule/issues/64)) ([e91d8b8](https://github.com/Novanglus96/LenoreSchedule/commit/e91d8b8b44dc3e39493551d666eba8623a1eaf4c))
* replace boilerplate dashboard with card-ready layout ([#51](https://github.com/Novanglus96/LenoreSchedule/issues/51)) ([f7c8c24](https://github.com/Novanglus96/LenoreSchedule/commit/f7c8c24bf9f3d137b109f780d71bbc160870c3b0))
* single "confirm schedule for the week" action ([c6bfcec](https://github.com/Novanglus96/LenoreSchedule/commit/c6bfcecb711ccfdaea3aa02180214084b9836ec8))
* sticky day/date header on the weekly schedule ([81b7d3a](https://github.com/Novanglus96/LenoreSchedule/commit/81b7d3a4cd0d3b2fa19711c1664d951377246df7))
* working dashboard widgets and employee birthdays ([33c8639](https://github.com/Novanglus96/LenoreSchedule/commit/33c8639b6328956adf074d7a5e6d6bd951419edc))

# [0.1.0-rc.1](https://github.com/Novanglus96/LenoreSchedule/compare/v0.0.0...v0.1.0-rc.1) (2026-12-23)


### Bug Fixes

* add .dockerignore and mount logs as a named volume ([#24](https://github.com/Novanglus96/LenoreSchedule/issues/24)) ([decc51f](https://github.com/Novanglus96/LenoreSchedule/commit/decc51f861683594fc8d7dccc90c1ddd748d8749))
* admin dashboard jazzmin theme ([f08d00c](https://github.com/Novanglus96/LenoreSchedule/commit/f08d00c3865596729510c63380a9c9f4e16f0b4d))
* align single-container nginx and supervisord config with LenoreChore ([#32](https://github.com/Novanglus96/LenoreSchedule/issues/32)) ([34a892d](https://github.com/Novanglus96/LenoreSchedule/commit/34a892dc561e442de5659dc0e0d7ffb461ed3926))
* allow click-day to fire when clicking template or holiday chips in DayCell ([#44](https://github.com/Novanglus96/LenoreSchedule/issues/44)) ([5167378](https://github.com/Novanglus96/LenoreSchedule/commit/5167378ddaa4125ba610bbd81a52d9dfbc49f1c3))
* apply pending Debian security updates in the image build ([406c2d0](https://github.com/Novanglus96/LenoreSchedule/commit/406c2d037276b89ab8321c465e70a3b4591e8b9f))
* build issue ([c00975d](https://github.com/Novanglus96/LenoreSchedule/commit/c00975da091b332232f8fcf959a225c431d05b53))
* chown logs after management commands to prevent gunicorn permission error ([#33](https://github.com/Novanglus96/LenoreSchedule/issues/33)) ([3040f84](https://github.com/Novanglus96/LenoreSchedule/commit/3040f843796c010089b66a5a224771b8e955018c))
* chown logs directory in entrypoint to handle stale volume ownership ([#25](https://github.com/Novanglus96/LenoreSchedule/issues/25)) ([cf8c1f7](https://github.com/Novanglus96/LenoreSchedule/commit/cf8c1f77cc7cba6424e089fcdd35676030f9b1e1))
* chown SQLite db directory from SQL_DATABASE env var to support named volumes ([#42](https://github.com/Novanglus96/LenoreSchedule/issues/42)) ([c8f6c3d](https://github.com/Novanglus96/LenoreSchedule/commit/c8f6c3dbdda0479c8f798f088564ff5cf0a64d60))
* chown sqlite db file after migrate so app user can write to it ([#26](https://github.com/Novanglus96/LenoreSchedule/issues/26)) ([84a3255](https://github.com/Novanglus96/LenoreSchedule/commit/84a32555fa3bf6571164c90acbf28bbb76726d35))
* clear fixable HIGH/CRITICAL vulnerabilities in the shipped image ([4beb1e6](https://github.com/Novanglus96/LenoreSchedule/commit/4beb1e63218e9aa77fa61bd16a03d06b07df085c))
* clear start_time, end_time, and location when updating to full-day entry ([#16](https://github.com/Novanglus96/LenoreSchedule/issues/16)) ([35c7317](https://github.com/Novanglus96/LenoreSchedule/commit/35c731714fdbca88da1da8285f7c6e36445c558e))
* correct pay period number and add week suffix in PDF filename ([#57](https://github.com/Novanglus96/LenoreSchedule/issues/57)) ([37d51b7](https://github.com/Novanglus96/LenoreSchedule/commit/37d51b770539687f06851224d390b245832f18c3))
* correct site title, show entry type code, and prevent content truncation ([#62](https://github.com/Novanglus96/LenoreSchedule/issues/62)) ([f35a9d7](https://github.com/Novanglus96/LenoreSchedule/commit/f35a9d72468aebf60bf2eebb4cc20a733be3a6e8))
* create logs directory in Dockerfile so gunicorn app user can write to it ([#23](https://github.com/Novanglus96/LenoreSchedule/issues/23)) ([7bd5cc6](https://github.com/Novanglus96/LenoreSchedule/commit/7bd5cc6fbb38915bfe1c685f31b71da97833b30b))
* created groups api ([5a425c9](https://github.com/Novanglus96/LenoreSchedule/commit/5a425c9e2797578382de3ea9253fb3295a6a87e4))
* declare 200/401 response schemas on login endpoint ([b695b63](https://github.com/Novanglus96/LenoreSchedule/commit/b695b6398d5fd8d3b1e14f55619bc3f57f577197))
* **deps:** drop unused vite-plugin-html (domutils CVE-2026-145164/145165) ([5749ff3](https://github.com/Novanglus96/LenoreSchedule/commit/5749ff33de6d6a41725a7e62f032c91ba6e029ad))
* display entry type code inside hours parentheses as (7h SCH) ([#63](https://github.com/Novanglus96/LenoreSchedule/issues/63)) ([39691fa](https://github.com/Novanglus96/LenoreSchedule/commit/39691faef5b75de3b03e155628c04b96313b3665))
* entry type create failing from the admin GUI ([d5b6e52](https://github.com/Novanglus96/LenoreSchedule/commit/d5b6e52e07e31e396e2b6788d3afb4dba1440753))
* errors ([46d8444](https://github.com/Novanglus96/LenoreSchedule/commit/46d8444425d7f267f959ec9eb79ba987c7e8563d))
* handle missing payroll config gracefully on schedule view ([#39](https://github.com/Novanglus96/LenoreSchedule/issues/39)) ([9aeac68](https://github.com/Novanglus96/LenoreSchedule/commit/9aeac68358cb56ba6a952caa3fdc9d738d929ab5))
* hide VueQueryDevtools in production builds ([#28](https://github.com/Novanglus96/LenoreSchedule/issues/28)) ([3857701](https://github.com/Novanglus96/LenoreSchedule/commit/38577011f12d9a7b9173e1bdbbf61776ed865be0))
* include employees with no start_date and enforce calendar entry priority in schedule ([#41](https://github.com/Novanglus96/LenoreSchedule/issues/41)) ([5560bfd](https://github.com/Novanglus96/LenoreSchedule/commit/5560bfd1b1f9ce62cfb20a7b5493493269a42bf7))
* invalidate weeklySchedule cache on employee/template mutations and add multi-day template creation ([#40](https://github.com/Novanglus96/LenoreSchedule/issues/40)) ([a1e5df5](https://github.com/Novanglus96/LenoreSchedule/commit/a1e5df5a9cce9eea67eeb951fb5efa394670b21f))
* italicize unconfirmed override cells in PDF instead of c/u markers ([#68](https://github.com/Novanglus96/LenoreSchedule/issues/68)) ([e775d0d](https://github.com/Novanglus96/LenoreSchedule/commit/e775d0d90dee5e4546a51054d193f12db062da47))
* location shows only on calendar overrides at non-default location; fix chip centering ([#47](https://github.com/Novanglus96/LenoreSchedule/issues/47)) ([a69ed8a](https://github.com/Novanglus96/LenoreSchedule/commit/a69ed8af83af9fadcadcaa93fb0532fa2f1c2ec2))
* match /admin without trailing slash in nginx to prevent SPA fallback ([#29](https://github.com/Novanglus96/LenoreSchedule/issues/29)) ([af627ad](https://github.com/Novanglus96/LenoreSchedule/commit/af627ad65f8545b4b68ce4fcf8500cf78efd72b8))
* only show entry location when it differs from employee default, move to second line ([#46](https://github.com/Novanglus96/LenoreSchedule/issues/46)) ([1a53d62](https://github.com/Novanglus96/LenoreSchedule/commit/1a53d628bc24db16fa054075c93f4b95db4c0851))
* open Django Admin link in same window instead of new tab ([#58](https://github.com/Novanglus96/LenoreSchedule/issues/58)) ([dc83460](https://github.com/Novanglus96/LenoreSchedule/commit/dc834601356cc2d52469b39071170b3f0258275f))
* reddit post workflow ([4205add](https://github.com/Novanglus96/LenoreSchedule/commit/4205add6568012168a17a9ac5168b71088c857b0))
* refresh weekly schedule after division, group, location, holiday or payroll edits ([ed9a352](https://github.com/Novanglus96/LenoreSchedule/commit/ed9a35254b56155cb9d39d85abf669a1757517a1))
* remove proxy_intercept_errors from nginx to allow admin redirects through ([#30](https://github.com/Novanglus96/LenoreSchedule/issues/30)) ([b926211](https://github.com/Novanglus96/LenoreSchedule/commit/b9262114fe18c014cd8ba670261843df105c418d))
* remove redundant group label and correct pay period number ([#56](https://github.com/Novanglus96/LenoreSchedule/issues/56)) ([9d466f0](https://github.com/Novanglus96/LenoreSchedule/commit/9d466f08ec1033ae639bdeb7f69f5a896d9443c8))
* removed django_q2 ([bc08a1c](https://github.com/Novanglus96/LenoreSchedule/commit/bc08a1c629ef067a7dc08419c54802605689131a))
* removed django_q2 ([a0cc2dd](https://github.com/Novanglus96/LenoreSchedule/commit/a0cc2dd64812ddfdcbd9f7cc8234ceebbe374178))
* rename Docker image from lenoreschedule_app to lenoreschedule ([#22](https://github.com/Novanglus96/LenoreSchedule/issues/22)) ([0ffc70d](https://github.com/Novanglus96/LenoreSchedule/commit/0ffc70d517904796d07024db85e7a6a7d123ae66))
* replace deprecated django-allauth account settings ([#34](https://github.com/Novanglus96/LenoreSchedule/issues/34)) ([edbb26d](https://github.com/Novanglus96/LenoreSchedule/commit/edbb26d11c58fdbe8b032cb2617af0031d75bcd3))
* resolve auth before routing to prevent login redirect on page reload ([#20](https://github.com/Novanglus96/LenoreSchedule/issues/20)) ([b03d249](https://github.com/Novanglus96/LenoreSchedule/commit/b03d249e636c787dd0771fe04abf1b7bce2abab6))
* **security:** bump Django to 5.2.20 ([a3a6381](https://github.com/Novanglus96/LenoreSchedule/commit/a3a6381b56274f2028243861ee3e960573306790))
* setup initial colors and logos ([83e63e7](https://github.com/Novanglus96/LenoreSchedule/commit/83e63e7101d925d57b0b51d5cdcd33a4265b137a))
* setup initial frontend view ([c89c380](https://github.com/Novanglus96/LenoreSchedule/commit/c89c3802460a80aa9857644e6cdad9682a9b9b83))
* show non-default location in PDF cells for calendar overrides ([#67](https://github.com/Novanglus96/LenoreSchedule/issues/67)) ([a29285b](https://github.com/Novanglus96/LenoreSchedule/commit/a29285b9604bdd4575f7140ef85c4232af71ca95))
* typo in employee router ([9254ec2](https://github.com/Novanglus96/LenoreSchedule/commit/9254ec2c91484051eafb1d6fcdd098b039e31462))
* update readme ([162048f](https://github.com/Novanglus96/LenoreSchedule/commit/162048f314ff2203ef1f560f5394fd516329fa0c))
* update to build ([250af74](https://github.com/Novanglus96/LenoreSchedule/commit/250af74342f2c59954a507a9d9d336f9187ca61f))
* use 'c'/'u' confirmation indicators in PDF instead of symbols ([#66](https://github.com/Novanglus96/LenoreSchedule/issues/66)) ([9532cca](https://github.com/Novanglus96/LenoreSchedule/commit/9532ccaea0a716d0f593e146195f887581700bd3))


### Features

* accept an employee's default schedule for the week ([9b9bbc1](https://github.com/Novanglus96/LenoreSchedule/commit/9b9bbc1d0c8e1055b0a5527799aefacde285a732))
* add admin forms for entity management ([#38](https://github.com/Novanglus96/LenoreSchedule/issues/38)) ([458e4ad](https://github.com/Novanglus96/LenoreSchedule/commit/458e4ad8aca95793ebc60bbabeac5527eda204d7))
* add break time to schedule templates and overrides ([#60](https://github.com/Novanglus96/LenoreSchedule/issues/60)) ([0f4019f](https://github.com/Novanglus96/LenoreSchedule/commit/0f4019f22ec50f090fb301ce7f83bb30133608b2))
* add calendar entry overrides from the weekly schedule view ([#43](https://github.com/Novanglus96/LenoreSchedule/issues/43)) ([9a70b2f](https://github.com/Novanglus96/LenoreSchedule/commit/9a70b2f66e72ae4e92c0a3ea89f09f66bd274ee4))
* add frontend login with session auth and division-scoped access ([#19](https://github.com/Novanglus96/LenoreSchedule/issues/19)) ([105edef](https://github.com/Novanglus96/LenoreSchedule/commit/105edef4fc60678dd137bc30f25498e59da66272))
* add pay period title to schedule view and structured header to PDF ([#50](https://github.com/Novanglus96/LenoreSchedule/issues/50)) ([133e3e0](https://github.com/Novanglus96/LenoreSchedule/commit/133e3e09000e06ebfbc6689513489953668d5275)), closes [#1](https://github.com/Novanglus96/LenoreSchedule/issues/1)
* add PDF download for the current week's schedule ([#49](https://github.com/Novanglus96/LenoreSchedule/issues/49)) ([2bbc58a](https://github.com/Novanglus96/LenoreSchedule/commit/2bbc58ab99e433493a54e12e1c0d06e5cfd4f3b4))
* add ScheduleTemplate model and update CalendarEntry for overrides ([#15](https://github.com/Novanglus96/LenoreSchedule/issues/15)) ([6195422](https://github.com/Novanglus96/LenoreSchedule/commit/6195422e6f7a57cadd299f742724d4a70450d81e))
* add SQLite compose profile for postgres-free dev ([#17](https://github.com/Novanglus96/LenoreSchedule/issues/17)) ([d71abbf](https://github.com/Novanglus96/LenoreSchedule/commit/d71abbf09355d8277633f269cc5f5213fe23532a))
* add Today button to jump back to the current week on the schedule view ([#52](https://github.com/Novanglus96/LenoreSchedule/issues/52)) ([cc00090](https://github.com/Novanglus96/LenoreSchedule/commit/cc000907ea633ac0044ec33df565eee680e512dd))
* add UserProfile with division-scoped access control ([#18](https://github.com/Novanglus96/LenoreSchedule/issues/18)) ([eae8637](https://github.com/Novanglus96/LenoreSchedule/commit/eae8637dbba900696be3812adb02dcc920fa441d))
* add weekly division schedule endpoint with payroll week pagination ([#36](https://github.com/Novanglus96/LenoreSchedule/issues/36)) ([4c743cf](https://github.com/Novanglus96/LenoreSchedule/commit/4c743cfec8263e6238304fbec4a4c383e3cba40a))
* add weekly schedule frontend with payroll weeks endpoint ([#37](https://github.com/Novanglus96/LenoreSchedule/issues/37)) ([c527967](https://github.com/Novanglus96/LenoreSchedule/commit/c5279672f0e3d4084266a5daf056fbee3a3c27c8))
* added departments ([44cc78c](https://github.com/Novanglus96/LenoreSchedule/commit/44cc78c1b9680d7704e64b8a10c7615918c5bafd))
* added groups ([#9](https://github.com/Novanglus96/LenoreSchedule/issues/9)) ([a3a0e61](https://github.com/Novanglus96/LenoreSchedule/commit/a3a0e612b91b08a783e22bfb04c2f1e8c54d3b33))
* added location ([37bc64d](https://github.com/Novanglus96/LenoreSchedule/commit/37bc64d85731c782d27ed2efe5500668c068f565))
* added location, start date, end date to employees ([115b2d6](https://github.com/Novanglus96/LenoreSchedule/commit/115b2d62a7be6f607d9a91e2f41e4a3d2bbdb5d9))
* added service to calculate date of holiday for a year ([b550f20](https://github.com/Novanglus96/LenoreSchedule/commit/b550f20161e93eb23a7ec4ce89081762c9abee09))
* allow multiple overrides per day via hover add button ([#59](https://github.com/Novanglus96/LenoreSchedule/issues/59)) ([b12a49a](https://github.com/Novanglus96/LenoreSchedule/commit/b12a49a70dfb33e50757a9f6fa2ed51f1fab5924))
* append (observed) to observed holidays and add employee filter for schedule templates ([#54](https://github.com/Novanglus96/LenoreSchedule/issues/54)) ([7e3a755](https://github.com/Novanglus96/LenoreSchedule/commit/7e3a7551612622ab8bfa9b4cf633de8348eea0b2))
* consolidate frontend, backend, and nginx into single production container ([#21](https://github.com/Novanglus96/LenoreSchedule/issues/21)) ([d48784e](https://github.com/Novanglus96/LenoreSchedule/commit/d48784ea2b11a03074b5a5565550a386d9833cc4))
* created employees ([2f86aea](https://github.com/Novanglus96/LenoreSchedule/commit/2f86aeaf3e7ec99530775e6c74c53ebad566d9db))
* created holidays ([efd59c3](https://github.com/Novanglus96/LenoreSchedule/commit/efd59c34c6c48b2ef978cec00e1d224543207696))
* created payroll info model and services/apis ([#14](https://github.com/Novanglus96/LenoreSchedule/issues/14)) ([8ce5f35](https://github.com/Novanglus96/LenoreSchedule/commit/8ce5f35ea5df529f64af0a874f676dae566a79bb))
* default new overrides to the employee's template and location ([1cf106b](https://github.com/Novanglus96/LenoreSchedule/commit/1cf106beaf6a6535c037fbde823eaed2fb7fb5d5))
* drag and drop to reorder divisions ([9007b54](https://github.com/Novanglus96/LenoreSchedule/commit/9007b54628d357ef51a1afc787e0739c996de95a))
* editable entry types with codes, notes on schedule and PDF ([#61](https://github.com/Novanglus96/LenoreSchedule/issues/61)) ([b541c20](https://github.com/Novanglus96/LenoreSchedule/commit/b541c208794582ca9c42dcabe3bbf0eb1462824f))
* group employees by group within each division on schedule and PDF ([#55](https://github.com/Novanglus96/LenoreSchedule/issues/55)) ([2b88d49](https://github.com/Novanglus96/LenoreSchedule/commit/2b88d49d87b867439b0746f8369e889b70ad1986))
* hide ex-employees (past end date) from admin lists and dropdowns ([f43869e](https://github.com/Novanglus96/LenoreSchedule/commit/f43869e88f7d48ce6f32970390e651d6e3439a4c))
* improve day cell display with centered chips, hours, location, and confirmed state ([#45](https://github.com/Novanglus96/LenoreSchedule/issues/45)) ([dd9ada1](https://github.com/Novanglus96/LenoreSchedule/commit/dd9ada1fa159b09a3b1ab31dff81ff7952f63ccc))
* manual division sort order ([59b52a5](https://github.com/Novanglus96/LenoreSchedule/commit/59b52a58d50792eda84e24648fec7010d20bea64))
* PDF page per division with bolder division/group headers ([c158d07](https://github.com/Novanglus96/LenoreSchedule/commit/c158d0745187b5960b92cb811f32101cab2c50d7))
* promote alpha to beta for live beta testing ([dec6237](https://github.com/Novanglus96/LenoreSchedule/commit/dec623748efb5aa16d5c2eb94080370d58086ce3))
* remove duplicate entry code label and add confirm-all-overrides button per employee ([#64](https://github.com/Novanglus96/LenoreSchedule/issues/64)) ([e91d8b8](https://github.com/Novanglus96/LenoreSchedule/commit/e91d8b8b44dc3e39493551d666eba8623a1eaf4c))
* replace boilerplate dashboard with card-ready layout ([#51](https://github.com/Novanglus96/LenoreSchedule/issues/51)) ([f7c8c24](https://github.com/Novanglus96/LenoreSchedule/commit/f7c8c24bf9f3d137b109f780d71bbc160870c3b0))
* single "confirm schedule for the week" action ([c6bfcec](https://github.com/Novanglus96/LenoreSchedule/commit/c6bfcecb711ccfdaea3aa02180214084b9836ec8))
* sticky day/date header on the weekly schedule ([81b7d3a](https://github.com/Novanglus96/LenoreSchedule/commit/81b7d3a4cd0d3b2fa19711c1664d951377246df7))
* working dashboard widgets and employee birthdays ([33c8639](https://github.com/Novanglus96/LenoreSchedule/commit/33c8639b6328956adf074d7a5e6d6bd951419edc))

# [0.1.0-beta.21](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.20...v0.1.0-beta.21) (2026-11-24)


### Features

* working dashboard widgets and employee birthdays ([33c8639](https://github.com/Novanglus96/LenoreSchedule/commit/33c8639b6328956adf074d7a5e6d6bd951419edc))

# [0.1.0-beta.20](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.19...v0.1.0-beta.20) (2026-11-24)


### Features

* single "confirm schedule for the week" action ([c6bfcec](https://github.com/Novanglus96/LenoreSchedule/commit/c6bfcecb711ccfdaea3aa02180214084b9836ec8))

# [0.1.0-beta.19](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.18...v0.1.0-beta.19) (2026-11-24)


### Features

* drag and drop to reorder divisions ([9007b54](https://github.com/Novanglus96/LenoreSchedule/commit/9007b54628d357ef51a1afc787e0739c996de95a))

# [0.1.0-beta.18](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.17...v0.1.0-beta.18) (2026-11-24)


### Bug Fixes

* refresh weekly schedule after division, group, location, holiday or payroll edits ([ed9a352](https://github.com/Novanglus96/LenoreSchedule/commit/ed9a35254b56155cb9d39d85abf669a1757517a1))

# [0.1.0-beta.17](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.16...v0.1.0-beta.17) (2026-11-24)


### Bug Fixes

* declare 200/401 response schemas on login endpoint ([b695b63](https://github.com/Novanglus96/LenoreSchedule/commit/b695b6398d5fd8d3b1e14f55619bc3f57f577197))
* entry type create failing from the admin GUI ([d5b6e52](https://github.com/Novanglus96/LenoreSchedule/commit/d5b6e52e07e31e396e2b6788d3afb4dba1440753))


### Features

* accept an employee's default schedule for the week ([9b9bbc1](https://github.com/Novanglus96/LenoreSchedule/commit/9b9bbc1d0c8e1055b0a5527799aefacde285a732))
* default new overrides to the employee's template and location ([1cf106b](https://github.com/Novanglus96/LenoreSchedule/commit/1cf106beaf6a6535c037fbde823eaed2fb7fb5d5))
* hide ex-employees (past end date) from admin lists and dropdowns ([f43869e](https://github.com/Novanglus96/LenoreSchedule/commit/f43869e88f7d48ce6f32970390e651d6e3439a4c))
* manual division sort order ([59b52a5](https://github.com/Novanglus96/LenoreSchedule/commit/59b52a58d50792eda84e24648fec7010d20bea64))
* PDF page per division with bolder division/group headers ([c158d07](https://github.com/Novanglus96/LenoreSchedule/commit/c158d0745187b5960b92cb811f32101cab2c50d7))
* sticky day/date header on the weekly schedule ([81b7d3a](https://github.com/Novanglus96/LenoreSchedule/commit/81b7d3a4cd0d3b2fa19711c1664d951377246df7))

# [0.1.0-beta.16](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.15...v0.1.0-beta.16) (2026-11-24)


### Bug Fixes

* apply pending Debian security updates in the image build ([406c2d0](https://github.com/Novanglus96/LenoreSchedule/commit/406c2d037276b89ab8321c465e70a3b4591e8b9f))
* clear fixable HIGH/CRITICAL vulnerabilities in the shipped image ([4beb1e6](https://github.com/Novanglus96/LenoreSchedule/commit/4beb1e63218e9aa77fa61bd16a03d06b07df085c))

# [0.1.0-beta.15](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.14...v0.1.0-beta.15) (2026-05-04)


### Bug Fixes

* italicize unconfirmed override cells in PDF instead of c/u markers ([#68](https://github.com/Novanglus96/LenoreSchedule/issues/68)) ([e775d0d](https://github.com/Novanglus96/LenoreSchedule/commit/e775d0d90dee5e4546a51054d193f12db062da47))

# [0.1.0-beta.14](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.13...v0.1.0-beta.14) (2026-05-04)


### Bug Fixes

* show non-default location in PDF cells for calendar overrides ([#67](https://github.com/Novanglus96/LenoreSchedule/issues/67)) ([a29285b](https://github.com/Novanglus96/LenoreSchedule/commit/a29285b9604bdd4575f7140ef85c4232af71ca95))

# [0.1.0-beta.13](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.12...v0.1.0-beta.13) (2026-05-04)


### Bug Fixes

* use 'c'/'u' confirmation indicators in PDF instead of symbols ([#66](https://github.com/Novanglus96/LenoreSchedule/issues/66)) ([9532cca](https://github.com/Novanglus96/LenoreSchedule/commit/9532ccaea0a716d0f593e146195f887581700bd3))

# [0.1.0-beta.12](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.11...v0.1.0-beta.12) (2026-05-04)


### Features

* remove duplicate entry code label and add confirm-all-overrides button per employee ([#64](https://github.com/Novanglus96/LenoreSchedule/issues/64)) ([e91d8b8](https://github.com/Novanglus96/LenoreSchedule/commit/e91d8b8b44dc3e39493551d666eba8623a1eaf4c))

# [0.1.0-beta.11](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.10...v0.1.0-beta.11) (2026-05-04)


### Bug Fixes

* display entry type code inside hours parentheses as (7h SCH) ([#63](https://github.com/Novanglus96/LenoreSchedule/issues/63)) ([39691fa](https://github.com/Novanglus96/LenoreSchedule/commit/39691faef5b75de3b03e155628c04b96313b3665))

# [0.1.0-beta.10](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.9...v0.1.0-beta.10) (2026-05-04)


### Bug Fixes

* correct site title, show entry type code, and prevent content truncation ([#62](https://github.com/Novanglus96/LenoreSchedule/issues/62)) ([f35a9d7](https://github.com/Novanglus96/LenoreSchedule/commit/f35a9d72468aebf60bf2eebb4cc20a733be3a6e8))

# [0.1.0-beta.9](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.8...v0.1.0-beta.9) (2026-05-04)


### Features

* editable entry types with codes, notes on schedule and PDF ([#61](https://github.com/Novanglus96/LenoreSchedule/issues/61)) ([b541c20](https://github.com/Novanglus96/LenoreSchedule/commit/b541c208794582ca9c42dcabe3bbf0eb1462824f))

# [0.1.0-beta.8](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.7...v0.1.0-beta.8) (2026-05-04)


### Features

* add break time to schedule templates and overrides ([#60](https://github.com/Novanglus96/LenoreSchedule/issues/60)) ([0f4019f](https://github.com/Novanglus96/LenoreSchedule/commit/0f4019f22ec50f090fb301ce7f83bb30133608b2))

# [0.1.0-beta.7](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.6...v0.1.0-beta.7) (2026-05-04)


### Features

* allow multiple overrides per day via hover add button ([#59](https://github.com/Novanglus96/LenoreSchedule/issues/59)) ([b12a49a](https://github.com/Novanglus96/LenoreSchedule/commit/b12a49a70dfb33e50757a9f6fa2ed51f1fab5924))

# [0.1.0-beta.6](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.5...v0.1.0-beta.6) (2026-05-04)


### Bug Fixes

* open Django Admin link in same window instead of new tab ([#58](https://github.com/Novanglus96/LenoreSchedule/issues/58)) ([dc83460](https://github.com/Novanglus96/LenoreSchedule/commit/dc834601356cc2d52469b39071170b3f0258275f))

# [0.1.0-beta.5](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.4...v0.1.0-beta.5) (2026-05-04)


### Bug Fixes

* correct pay period number and add week suffix in PDF filename ([#57](https://github.com/Novanglus96/LenoreSchedule/issues/57)) ([37d51b7](https://github.com/Novanglus96/LenoreSchedule/commit/37d51b770539687f06851224d390b245832f18c3))

# [0.1.0-beta.4](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.3...v0.1.0-beta.4) (2026-05-04)


### Bug Fixes

* remove redundant group label and correct pay period number ([#56](https://github.com/Novanglus96/LenoreSchedule/issues/56)) ([9d466f0](https://github.com/Novanglus96/LenoreSchedule/commit/9d466f08ec1033ae639bdeb7f69f5a896d9443c8))

# [0.1.0-beta.3](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.2...v0.1.0-beta.3) (2026-05-04)


### Features

* group employees by group within each division on schedule and PDF ([#55](https://github.com/Novanglus96/LenoreSchedule/issues/55)) ([2b88d49](https://github.com/Novanglus96/LenoreSchedule/commit/2b88d49d87b867439b0746f8369e889b70ad1986))

# [0.1.0-beta.2](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-beta.1...v0.1.0-beta.2) (2026-05-04)


### Features

* append (observed) to observed holidays and add employee filter for schedule templates ([#54](https://github.com/Novanglus96/LenoreSchedule/issues/54)) ([7e3a755](https://github.com/Novanglus96/LenoreSchedule/commit/7e3a7551612622ab8bfa9b4cf633de8348eea0b2))

# [0.1.0-beta.1](https://github.com/Novanglus96/LenoreSchedule/compare/v0.0.0...v0.1.0-beta.1) (2026-05-03)


### Bug Fixes

* add .dockerignore and mount logs as a named volume ([#24](https://github.com/Novanglus96/LenoreSchedule/issues/24)) ([decc51f](https://github.com/Novanglus96/LenoreSchedule/commit/decc51f861683594fc8d7dccc90c1ddd748d8749))
* admin dashboard jazzmin theme ([f08d00c](https://github.com/Novanglus96/LenoreSchedule/commit/f08d00c3865596729510c63380a9c9f4e16f0b4d))
* align single-container nginx and supervisord config with LenoreChore ([#32](https://github.com/Novanglus96/LenoreSchedule/issues/32)) ([34a892d](https://github.com/Novanglus96/LenoreSchedule/commit/34a892dc561e442de5659dc0e0d7ffb461ed3926))
* allow click-day to fire when clicking template or holiday chips in DayCell ([#44](https://github.com/Novanglus96/LenoreSchedule/issues/44)) ([5167378](https://github.com/Novanglus96/LenoreSchedule/commit/5167378ddaa4125ba610bbd81a52d9dfbc49f1c3))
* build issue ([c00975d](https://github.com/Novanglus96/LenoreSchedule/commit/c00975da091b332232f8fcf959a225c431d05b53))
* chown logs after management commands to prevent gunicorn permission error ([#33](https://github.com/Novanglus96/LenoreSchedule/issues/33)) ([3040f84](https://github.com/Novanglus96/LenoreSchedule/commit/3040f843796c010089b66a5a224771b8e955018c))
* chown logs directory in entrypoint to handle stale volume ownership ([#25](https://github.com/Novanglus96/LenoreSchedule/issues/25)) ([cf8c1f7](https://github.com/Novanglus96/LenoreSchedule/commit/cf8c1f77cc7cba6424e089fcdd35676030f9b1e1))
* chown SQLite db directory from SQL_DATABASE env var to support named volumes ([#42](https://github.com/Novanglus96/LenoreSchedule/issues/42)) ([c8f6c3d](https://github.com/Novanglus96/LenoreSchedule/commit/c8f6c3dbdda0479c8f798f088564ff5cf0a64d60))
* chown sqlite db file after migrate so app user can write to it ([#26](https://github.com/Novanglus96/LenoreSchedule/issues/26)) ([84a3255](https://github.com/Novanglus96/LenoreSchedule/commit/84a32555fa3bf6571164c90acbf28bbb76726d35))
* clear start_time, end_time, and location when updating to full-day entry ([#16](https://github.com/Novanglus96/LenoreSchedule/issues/16)) ([35c7317](https://github.com/Novanglus96/LenoreSchedule/commit/35c731714fdbca88da1da8285f7c6e36445c558e))
* create logs directory in Dockerfile so gunicorn app user can write to it ([#23](https://github.com/Novanglus96/LenoreSchedule/issues/23)) ([7bd5cc6](https://github.com/Novanglus96/LenoreSchedule/commit/7bd5cc6fbb38915bfe1c685f31b71da97833b30b))
* created groups api ([5a425c9](https://github.com/Novanglus96/LenoreSchedule/commit/5a425c9e2797578382de3ea9253fb3295a6a87e4))
* errors ([46d8444](https://github.com/Novanglus96/LenoreSchedule/commit/46d8444425d7f267f959ec9eb79ba987c7e8563d))
* handle missing payroll config gracefully on schedule view ([#39](https://github.com/Novanglus96/LenoreSchedule/issues/39)) ([9aeac68](https://github.com/Novanglus96/LenoreSchedule/commit/9aeac68358cb56ba6a952caa3fdc9d738d929ab5))
* hide VueQueryDevtools in production builds ([#28](https://github.com/Novanglus96/LenoreSchedule/issues/28)) ([3857701](https://github.com/Novanglus96/LenoreSchedule/commit/38577011f12d9a7b9173e1bdbbf61776ed865be0))
* include employees with no start_date and enforce calendar entry priority in schedule ([#41](https://github.com/Novanglus96/LenoreSchedule/issues/41)) ([5560bfd](https://github.com/Novanglus96/LenoreSchedule/commit/5560bfd1b1f9ce62cfb20a7b5493493269a42bf7))
* invalidate weeklySchedule cache on employee/template mutations and add multi-day template creation ([#40](https://github.com/Novanglus96/LenoreSchedule/issues/40)) ([a1e5df5](https://github.com/Novanglus96/LenoreSchedule/commit/a1e5df5a9cce9eea67eeb951fb5efa394670b21f))
* location shows only on calendar overrides at non-default location; fix chip centering ([#47](https://github.com/Novanglus96/LenoreSchedule/issues/47)) ([a69ed8a](https://github.com/Novanglus96/LenoreSchedule/commit/a69ed8af83af9fadcadcaa93fb0532fa2f1c2ec2))
* match /admin without trailing slash in nginx to prevent SPA fallback ([#29](https://github.com/Novanglus96/LenoreSchedule/issues/29)) ([af627ad](https://github.com/Novanglus96/LenoreSchedule/commit/af627ad65f8545b4b68ce4fcf8500cf78efd72b8))
* only show entry location when it differs from employee default, move to second line ([#46](https://github.com/Novanglus96/LenoreSchedule/issues/46)) ([1a53d62](https://github.com/Novanglus96/LenoreSchedule/commit/1a53d628bc24db16fa054075c93f4b95db4c0851))
* reddit post workflow ([4205add](https://github.com/Novanglus96/LenoreSchedule/commit/4205add6568012168a17a9ac5168b71088c857b0))
* remove proxy_intercept_errors from nginx to allow admin redirects through ([#30](https://github.com/Novanglus96/LenoreSchedule/issues/30)) ([b926211](https://github.com/Novanglus96/LenoreSchedule/commit/b9262114fe18c014cd8ba670261843df105c418d))
* removed django_q2 ([bc08a1c](https://github.com/Novanglus96/LenoreSchedule/commit/bc08a1c629ef067a7dc08419c54802605689131a))
* removed django_q2 ([a0cc2dd](https://github.com/Novanglus96/LenoreSchedule/commit/a0cc2dd64812ddfdcbd9f7cc8234ceebbe374178))
* rename Docker image from lenoreschedule_app to lenoreschedule ([#22](https://github.com/Novanglus96/LenoreSchedule/issues/22)) ([0ffc70d](https://github.com/Novanglus96/LenoreSchedule/commit/0ffc70d517904796d07024db85e7a6a7d123ae66))
* replace deprecated django-allauth account settings ([#34](https://github.com/Novanglus96/LenoreSchedule/issues/34)) ([edbb26d](https://github.com/Novanglus96/LenoreSchedule/commit/edbb26d11c58fdbe8b032cb2617af0031d75bcd3))
* resolve auth before routing to prevent login redirect on page reload ([#20](https://github.com/Novanglus96/LenoreSchedule/issues/20)) ([b03d249](https://github.com/Novanglus96/LenoreSchedule/commit/b03d249e636c787dd0771fe04abf1b7bce2abab6))
* setup initial colors and logos ([83e63e7](https://github.com/Novanglus96/LenoreSchedule/commit/83e63e7101d925d57b0b51d5cdcd33a4265b137a))
* setup initial frontend view ([c89c380](https://github.com/Novanglus96/LenoreSchedule/commit/c89c3802460a80aa9857644e6cdad9682a9b9b83))
* typo in employee router ([9254ec2](https://github.com/Novanglus96/LenoreSchedule/commit/9254ec2c91484051eafb1d6fcdd098b039e31462))
* update readme ([162048f](https://github.com/Novanglus96/LenoreSchedule/commit/162048f314ff2203ef1f560f5394fd516329fa0c))
* update to build ([250af74](https://github.com/Novanglus96/LenoreSchedule/commit/250af74342f2c59954a507a9d9d336f9187ca61f))


### Features

* add admin forms for entity management ([#38](https://github.com/Novanglus96/LenoreSchedule/issues/38)) ([458e4ad](https://github.com/Novanglus96/LenoreSchedule/commit/458e4ad8aca95793ebc60bbabeac5527eda204d7))
* add calendar entry overrides from the weekly schedule view ([#43](https://github.com/Novanglus96/LenoreSchedule/issues/43)) ([9a70b2f](https://github.com/Novanglus96/LenoreSchedule/commit/9a70b2f66e72ae4e92c0a3ea89f09f66bd274ee4))
* add frontend login with session auth and division-scoped access ([#19](https://github.com/Novanglus96/LenoreSchedule/issues/19)) ([105edef](https://github.com/Novanglus96/LenoreSchedule/commit/105edef4fc60678dd137bc30f25498e59da66272))
* add pay period title to schedule view and structured header to PDF ([#50](https://github.com/Novanglus96/LenoreSchedule/issues/50)) ([133e3e0](https://github.com/Novanglus96/LenoreSchedule/commit/133e3e09000e06ebfbc6689513489953668d5275)), closes [#1](https://github.com/Novanglus96/LenoreSchedule/issues/1)
* add PDF download for the current week's schedule ([#49](https://github.com/Novanglus96/LenoreSchedule/issues/49)) ([2bbc58a](https://github.com/Novanglus96/LenoreSchedule/commit/2bbc58ab99e433493a54e12e1c0d06e5cfd4f3b4))
* add ScheduleTemplate model and update CalendarEntry for overrides ([#15](https://github.com/Novanglus96/LenoreSchedule/issues/15)) ([6195422](https://github.com/Novanglus96/LenoreSchedule/commit/6195422e6f7a57cadd299f742724d4a70450d81e))
* add SQLite compose profile for postgres-free dev ([#17](https://github.com/Novanglus96/LenoreSchedule/issues/17)) ([d71abbf](https://github.com/Novanglus96/LenoreSchedule/commit/d71abbf09355d8277633f269cc5f5213fe23532a))
* add Today button to jump back to the current week on the schedule view ([#52](https://github.com/Novanglus96/LenoreSchedule/issues/52)) ([cc00090](https://github.com/Novanglus96/LenoreSchedule/commit/cc000907ea633ac0044ec33df565eee680e512dd))
* add UserProfile with division-scoped access control ([#18](https://github.com/Novanglus96/LenoreSchedule/issues/18)) ([eae8637](https://github.com/Novanglus96/LenoreSchedule/commit/eae8637dbba900696be3812adb02dcc920fa441d))
* add weekly division schedule endpoint with payroll week pagination ([#36](https://github.com/Novanglus96/LenoreSchedule/issues/36)) ([4c743cf](https://github.com/Novanglus96/LenoreSchedule/commit/4c743cfec8263e6238304fbec4a4c383e3cba40a))
* add weekly schedule frontend with payroll weeks endpoint ([#37](https://github.com/Novanglus96/LenoreSchedule/issues/37)) ([c527967](https://github.com/Novanglus96/LenoreSchedule/commit/c5279672f0e3d4084266a5daf056fbee3a3c27c8))
* added departments ([44cc78c](https://github.com/Novanglus96/LenoreSchedule/commit/44cc78c1b9680d7704e64b8a10c7615918c5bafd))
* added groups ([#9](https://github.com/Novanglus96/LenoreSchedule/issues/9)) ([a3a0e61](https://github.com/Novanglus96/LenoreSchedule/commit/a3a0e612b91b08a783e22bfb04c2f1e8c54d3b33))
* added location ([37bc64d](https://github.com/Novanglus96/LenoreSchedule/commit/37bc64d85731c782d27ed2efe5500668c068f565))
* added location, start date, end date to employees ([115b2d6](https://github.com/Novanglus96/LenoreSchedule/commit/115b2d62a7be6f607d9a91e2f41e4a3d2bbdb5d9))
* added service to calculate date of holiday for a year ([b550f20](https://github.com/Novanglus96/LenoreSchedule/commit/b550f20161e93eb23a7ec4ce89081762c9abee09))
* consolidate frontend, backend, and nginx into single production container ([#21](https://github.com/Novanglus96/LenoreSchedule/issues/21)) ([d48784e](https://github.com/Novanglus96/LenoreSchedule/commit/d48784ea2b11a03074b5a5565550a386d9833cc4))
* created employees ([2f86aea](https://github.com/Novanglus96/LenoreSchedule/commit/2f86aeaf3e7ec99530775e6c74c53ebad566d9db))
* created holidays ([efd59c3](https://github.com/Novanglus96/LenoreSchedule/commit/efd59c34c6c48b2ef978cec00e1d224543207696))
* created payroll info model and services/apis ([#14](https://github.com/Novanglus96/LenoreSchedule/issues/14)) ([8ce5f35](https://github.com/Novanglus96/LenoreSchedule/commit/8ce5f35ea5df529f64af0a874f676dae566a79bb))
* improve day cell display with centered chips, hours, location, and confirmed state ([#45](https://github.com/Novanglus96/LenoreSchedule/issues/45)) ([dd9ada1](https://github.com/Novanglus96/LenoreSchedule/commit/dd9ada1fa159b09a3b1ab31dff81ff7952f63ccc))
* promote alpha to beta for live beta testing ([dec6237](https://github.com/Novanglus96/LenoreSchedule/commit/dec623748efb5aa16d5c2eb94080370d58086ce3))
* replace boilerplate dashboard with card-ready layout ([#51](https://github.com/Novanglus96/LenoreSchedule/issues/51)) ([f7c8c24](https://github.com/Novanglus96/LenoreSchedule/commit/f7c8c24bf9f3d137b109f780d71bbc160870c3b0))

# [0.1.0-alpha.39](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.38...v0.1.0-alpha.39) (2026-05-03)


### Features

* add Today button to jump back to the current week on the schedule view ([#52](https://github.com/Novanglus96/LenoreSchedule/issues/52)) ([cc00090](https://github.com/Novanglus96/LenoreSchedule/commit/cc000907ea633ac0044ec33df565eee680e512dd))

# [0.1.0-alpha.38](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.37...v0.1.0-alpha.38) (2026-05-03)


### Features

* replace boilerplate dashboard with card-ready layout ([#51](https://github.com/Novanglus96/LenoreSchedule/issues/51)) ([f7c8c24](https://github.com/Novanglus96/LenoreSchedule/commit/f7c8c24bf9f3d137b109f780d71bbc160870c3b0))

# [0.1.0-alpha.37](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.36...v0.1.0-alpha.37) (2026-05-03)


### Features

* add pay period title to schedule view and structured header to PDF ([#50](https://github.com/Novanglus96/LenoreSchedule/issues/50)) ([133e3e0](https://github.com/Novanglus96/LenoreSchedule/commit/133e3e09000e06ebfbc6689513489953668d5275)), closes [#1](https://github.com/Novanglus96/LenoreSchedule/issues/1)

# [0.1.0-alpha.36](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.35...v0.1.0-alpha.36) (2026-05-03)


### Features

* add PDF download for the current week's schedule ([#49](https://github.com/Novanglus96/LenoreSchedule/issues/49)) ([2bbc58a](https://github.com/Novanglus96/LenoreSchedule/commit/2bbc58ab99e433493a54e12e1c0d06e5cfd4f3b4))

# [0.1.0-alpha.35](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.34...v0.1.0-alpha.35) (2026-05-03)


### Bug Fixes

* location shows only on calendar overrides at non-default location; fix chip centering ([#47](https://github.com/Novanglus96/LenoreSchedule/issues/47)) ([a69ed8a](https://github.com/Novanglus96/LenoreSchedule/commit/a69ed8af83af9fadcadcaa93fb0532fa2f1c2ec2))

# [0.1.0-alpha.34](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.33...v0.1.0-alpha.34) (2026-05-03)


### Bug Fixes

* only show entry location when it differs from employee default, move to second line ([#46](https://github.com/Novanglus96/LenoreSchedule/issues/46)) ([1a53d62](https://github.com/Novanglus96/LenoreSchedule/commit/1a53d628bc24db16fa054075c93f4b95db4c0851))

# [0.1.0-alpha.33](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.32...v0.1.0-alpha.33) (2026-05-03)


### Features

* improve day cell display with centered chips, hours, location, and confirmed state ([#45](https://github.com/Novanglus96/LenoreSchedule/issues/45)) ([dd9ada1](https://github.com/Novanglus96/LenoreSchedule/commit/dd9ada1fa159b09a3b1ab31dff81ff7952f63ccc))

# [0.1.0-alpha.32](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.31...v0.1.0-alpha.32) (2026-05-03)


### Bug Fixes

* allow click-day to fire when clicking template or holiday chips in DayCell ([#44](https://github.com/Novanglus96/LenoreSchedule/issues/44)) ([5167378](https://github.com/Novanglus96/LenoreSchedule/commit/5167378ddaa4125ba610bbd81a52d9dfbc49f1c3))

# [0.1.0-alpha.31](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.30...v0.1.0-alpha.31) (2026-05-03)


### Features

* add calendar entry overrides from the weekly schedule view ([#43](https://github.com/Novanglus96/LenoreSchedule/issues/43)) ([9a70b2f](https://github.com/Novanglus96/LenoreSchedule/commit/9a70b2f66e72ae4e92c0a3ea89f09f66bd274ee4))

# [0.1.0-alpha.30](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.29...v0.1.0-alpha.30) (2026-05-03)


### Bug Fixes

* chown SQLite db directory from SQL_DATABASE env var to support named volumes ([#42](https://github.com/Novanglus96/LenoreSchedule/issues/42)) ([c8f6c3d](https://github.com/Novanglus96/LenoreSchedule/commit/c8f6c3dbdda0479c8f798f088564ff5cf0a64d60))

# [0.1.0-alpha.29](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.28...v0.1.0-alpha.29) (2026-05-03)


### Bug Fixes

* include employees with no start_date and enforce calendar entry priority in schedule ([#41](https://github.com/Novanglus96/LenoreSchedule/issues/41)) ([5560bfd](https://github.com/Novanglus96/LenoreSchedule/commit/5560bfd1b1f9ce62cfb20a7b5493493269a42bf7))

# [0.1.0-alpha.28](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.27...v0.1.0-alpha.28) (2026-05-03)


### Bug Fixes

* invalidate weeklySchedule cache on employee/template mutations and add multi-day template creation ([#40](https://github.com/Novanglus96/LenoreSchedule/issues/40)) ([a1e5df5](https://github.com/Novanglus96/LenoreSchedule/commit/a1e5df5a9cce9eea67eeb951fb5efa394670b21f))

# [0.1.0-alpha.27](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.26...v0.1.0-alpha.27) (2026-05-03)


### Bug Fixes

* handle missing payroll config gracefully on schedule view ([#39](https://github.com/Novanglus96/LenoreSchedule/issues/39)) ([9aeac68](https://github.com/Novanglus96/LenoreSchedule/commit/9aeac68358cb56ba6a952caa3fdc9d738d929ab5))

# [0.1.0-alpha.26](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.25...v0.1.0-alpha.26) (2026-05-02)


### Features

* add admin forms for entity management ([#38](https://github.com/Novanglus96/LenoreSchedule/issues/38)) ([458e4ad](https://github.com/Novanglus96/LenoreSchedule/commit/458e4ad8aca95793ebc60bbabeac5527eda204d7))

# [0.1.0-alpha.25](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.24...v0.1.0-alpha.25) (2026-05-02)


### Features

* add weekly schedule frontend with payroll weeks endpoint ([#37](https://github.com/Novanglus96/LenoreSchedule/issues/37)) ([c527967](https://github.com/Novanglus96/LenoreSchedule/commit/c5279672f0e3d4084266a5daf056fbee3a3c27c8))

# [0.1.0-alpha.24](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.23...v0.1.0-alpha.24) (2026-05-02)


### Features

* add weekly division schedule endpoint with payroll week pagination ([#36](https://github.com/Novanglus96/LenoreSchedule/issues/36)) ([4c743cf](https://github.com/Novanglus96/LenoreSchedule/commit/4c743cfec8263e6238304fbec4a4c383e3cba40a))

# [0.1.0-alpha.23](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.22...v0.1.0-alpha.23) (2026-04-17)


### Bug Fixes

* replace deprecated django-allauth account settings ([#34](https://github.com/Novanglus96/LenoreSchedule/issues/34)) ([edbb26d](https://github.com/Novanglus96/LenoreSchedule/commit/edbb26d11c58fdbe8b032cb2617af0031d75bcd3))

# [0.1.0-alpha.22](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.21...v0.1.0-alpha.22) (2026-04-17)


### Bug Fixes

* chown logs after management commands to prevent gunicorn permission error ([#33](https://github.com/Novanglus96/LenoreSchedule/issues/33)) ([3040f84](https://github.com/Novanglus96/LenoreSchedule/commit/3040f843796c010089b66a5a224771b8e955018c))

# [0.1.0-alpha.21](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.20...v0.1.0-alpha.21) (2026-04-17)


### Bug Fixes

* align single-container nginx and supervisord config with LenoreChore ([#32](https://github.com/Novanglus96/LenoreSchedule/issues/32)) ([34a892d](https://github.com/Novanglus96/LenoreSchedule/commit/34a892dc561e442de5659dc0e0d7ffb461ed3926))

# [0.1.0-alpha.20](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.19...v0.1.0-alpha.20) (2026-04-17)


### Bug Fixes

* remove proxy_intercept_errors from nginx to allow admin redirects through ([#30](https://github.com/Novanglus96/LenoreSchedule/issues/30)) ([b926211](https://github.com/Novanglus96/LenoreSchedule/commit/b9262114fe18c014cd8ba670261843df105c418d))

# [0.1.0-alpha.19](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.18...v0.1.0-alpha.19) (2026-04-17)


### Bug Fixes

* match /admin without trailing slash in nginx to prevent SPA fallback ([#29](https://github.com/Novanglus96/LenoreSchedule/issues/29)) ([af627ad](https://github.com/Novanglus96/LenoreSchedule/commit/af627ad65f8545b4b68ce4fcf8500cf78efd72b8))

# [0.1.0-alpha.18](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.17...v0.1.0-alpha.18) (2026-04-17)


### Bug Fixes

* hide VueQueryDevtools in production builds ([#28](https://github.com/Novanglus96/LenoreSchedule/issues/28)) ([3857701](https://github.com/Novanglus96/LenoreSchedule/commit/38577011f12d9a7b9173e1bdbbf61776ed865be0))

# [0.1.0-alpha.17](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.16...v0.1.0-alpha.17) (2026-04-16)


### Bug Fixes

* chown sqlite db file after migrate so app user can write to it ([#26](https://github.com/Novanglus96/LenoreSchedule/issues/26)) ([84a3255](https://github.com/Novanglus96/LenoreSchedule/commit/84a32555fa3bf6571164c90acbf28bbb76726d35))

# [0.1.0-alpha.16](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.15...v0.1.0-alpha.16) (2026-04-16)


### Bug Fixes

* chown logs directory in entrypoint to handle stale volume ownership ([#25](https://github.com/Novanglus96/LenoreSchedule/issues/25)) ([cf8c1f7](https://github.com/Novanglus96/LenoreSchedule/commit/cf8c1f77cc7cba6424e089fcdd35676030f9b1e1))

# [0.1.0-alpha.15](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.14...v0.1.0-alpha.15) (2026-04-16)


### Bug Fixes

* add .dockerignore and mount logs as a named volume ([#24](https://github.com/Novanglus96/LenoreSchedule/issues/24)) ([decc51f](https://github.com/Novanglus96/LenoreSchedule/commit/decc51f861683594fc8d7dccc90c1ddd748d8749))

# [0.1.0-alpha.14](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.13...v0.1.0-alpha.14) (2026-04-16)


### Bug Fixes

* create logs directory in Dockerfile so gunicorn app user can write to it ([#23](https://github.com/Novanglus96/LenoreSchedule/issues/23)) ([7bd5cc6](https://github.com/Novanglus96/LenoreSchedule/commit/7bd5cc6fbb38915bfe1c685f31b71da97833b30b))

# [0.1.0-alpha.13](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.12...v0.1.0-alpha.13) (2026-04-16)


### Bug Fixes

* rename Docker image from lenoreschedule_app to lenoreschedule ([#22](https://github.com/Novanglus96/LenoreSchedule/issues/22)) ([0ffc70d](https://github.com/Novanglus96/LenoreSchedule/commit/0ffc70d517904796d07024db85e7a6a7d123ae66))

# [0.1.0-alpha.12](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.11...v0.1.0-alpha.12) (2026-04-16)


### Features

* consolidate frontend, backend, and nginx into single production container ([#21](https://github.com/Novanglus96/LenoreSchedule/issues/21)) ([d48784e](https://github.com/Novanglus96/LenoreSchedule/commit/d48784ea2b11a03074b5a5565550a386d9833cc4))

# [0.1.0-alpha.11](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.10...v0.1.0-alpha.11) (2026-04-16)


### Bug Fixes

* resolve auth before routing to prevent login redirect on page reload ([#20](https://github.com/Novanglus96/LenoreSchedule/issues/20)) ([b03d249](https://github.com/Novanglus96/LenoreSchedule/commit/b03d249e636c787dd0771fe04abf1b7bce2abab6))

# [0.1.0-alpha.10](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.9...v0.1.0-alpha.10) (2026-04-16)


### Features

* add frontend login with session auth and division-scoped access ([#19](https://github.com/Novanglus96/LenoreSchedule/issues/19)) ([105edef](https://github.com/Novanglus96/LenoreSchedule/commit/105edef4fc60678dd137bc30f25498e59da66272))

# [0.1.0-alpha.9](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.8...v0.1.0-alpha.9) (2026-04-16)


### Features

* add UserProfile with division-scoped access control ([#18](https://github.com/Novanglus96/LenoreSchedule/issues/18)) ([eae8637](https://github.com/Novanglus96/LenoreSchedule/commit/eae8637dbba900696be3812adb02dcc920fa441d))

# [0.1.0-alpha.8](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.7...v0.1.0-alpha.8) (2026-04-16)


### Features

* add SQLite compose profile for postgres-free dev ([#17](https://github.com/Novanglus96/LenoreSchedule/issues/17)) ([d71abbf](https://github.com/Novanglus96/LenoreSchedule/commit/d71abbf09355d8277633f269cc5f5213fe23532a))

# [0.1.0-alpha.7](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.6...v0.1.0-alpha.7) (2026-04-16)


### Bug Fixes

* clear start_time, end_time, and location when updating to full-day entry ([#16](https://github.com/Novanglus96/LenoreSchedule/issues/16)) ([35c7317](https://github.com/Novanglus96/LenoreSchedule/commit/35c731714fdbca88da1da8285f7c6e36445c558e))

# [0.1.0-alpha.6](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.5...v0.1.0-alpha.6) (2026-04-16)


### Features

* add ScheduleTemplate model and update CalendarEntry for overrides ([#15](https://github.com/Novanglus96/LenoreSchedule/issues/15)) ([6195422](https://github.com/Novanglus96/LenoreSchedule/commit/6195422e6f7a57cadd299f742724d4a70450d81e))

# [0.1.0-alpha.5](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.4...v0.1.0-alpha.5) (2026-04-16)


### Features

* created payroll info model and services/apis ([#14](https://github.com/Novanglus96/LenoreSchedule/issues/14)) ([8ce5f35](https://github.com/Novanglus96/LenoreSchedule/commit/8ce5f35ea5df529f64af0a874f676dae566a79bb))

# [0.1.0-alpha.4](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.3...v0.1.0-alpha.4) (2026-02-04)


### Bug Fixes

* errors ([46d8444](https://github.com/Novanglus96/LenoreSchedule/commit/46d8444425d7f267f959ec9eb79ba987c7e8563d))


### Features

* added service to calculate date of holiday for a year ([b550f20](https://github.com/Novanglus96/LenoreSchedule/commit/b550f20161e93eb23a7ec4ce89081762c9abee09))
* created holidays ([efd59c3](https://github.com/Novanglus96/LenoreSchedule/commit/efd59c34c6c48b2ef978cec00e1d224543207696))

# [0.1.0-alpha.3](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.2...v0.1.0-alpha.3) (2026-01-30)


### Bug Fixes

* typo in employee router ([9254ec2](https://github.com/Novanglus96/LenoreSchedule/commit/9254ec2c91484051eafb1d6fcdd098b039e31462))


### Features

* added departments ([44cc78c](https://github.com/Novanglus96/LenoreSchedule/commit/44cc78c1b9680d7704e64b8a10c7615918c5bafd))
* added location ([37bc64d](https://github.com/Novanglus96/LenoreSchedule/commit/37bc64d85731c782d27ed2efe5500668c068f565))
* added location, start date, end date to employees ([115b2d6](https://github.com/Novanglus96/LenoreSchedule/commit/115b2d62a7be6f607d9a91e2f41e4a3d2bbdb5d9))
* created employees ([2f86aea](https://github.com/Novanglus96/LenoreSchedule/commit/2f86aeaf3e7ec99530775e6c74c53ebad566d9db))

# [0.1.0-alpha.2](https://github.com/Novanglus96/LenoreSchedule/compare/v0.1.0-alpha.1...v0.1.0-alpha.2) (2026-01-29)


### Bug Fixes

* admin dashboard jazzmin theme ([f08d00c](https://github.com/Novanglus96/LenoreSchedule/commit/f08d00c3865596729510c63380a9c9f4e16f0b4d))
* created groups api ([5a425c9](https://github.com/Novanglus96/LenoreSchedule/commit/5a425c9e2797578382de3ea9253fb3295a6a87e4))
* setup initial colors and logos ([83e63e7](https://github.com/Novanglus96/LenoreSchedule/commit/83e63e7101d925d57b0b51d5cdcd33a4265b137a))

# [0.1.0-alpha.1](https://github.com/Novanglus96/LenoreSchedule/compare/v0.0.1-alpha.1...v0.1.0-alpha.1) (2026-01-29)


### Features

* added groups ([#9](https://github.com/Novanglus96/LenoreSchedule/issues/9)) ([a3a0e61](https://github.com/Novanglus96/LenoreSchedule/commit/a3a0e612b91b08a783e22bfb04c2f1e8c54d3b33))

## [0.0.1-alpha.1](https://github.com/Novanglus96/LenoreSchedule/compare/v0.0.0...v0.0.1-alpha.1) (2026-01-23)


### Bug Fixes

* build issue ([c00975d](https://github.com/Novanglus96/LenoreSchedule/commit/c00975da091b332232f8fcf959a225c431d05b53))
* reddit post workflow ([4205add](https://github.com/Novanglus96/LenoreSchedule/commit/4205add6568012168a17a9ac5168b71088c857b0))
* removed django_q2 ([bc08a1c](https://github.com/Novanglus96/LenoreSchedule/commit/bc08a1c629ef067a7dc08419c54802605689131a))
* removed django_q2 ([a0cc2dd](https://github.com/Novanglus96/LenoreSchedule/commit/a0cc2dd64812ddfdcbd9f7cc8234ceebbe374178))
* setup initial frontend view ([c89c380](https://github.com/Novanglus96/LenoreSchedule/commit/c89c3802460a80aa9857644e6cdad9682a9b9b83))
* update readme ([162048f](https://github.com/Novanglus96/LenoreSchedule/commit/162048f314ff2203ef1f560f5394fd516329fa0c))
* update to build ([250af74](https://github.com/Novanglus96/LenoreSchedule/commit/250af74342f2c59954a507a9d9d336f9187ca61f))

# [1.0.0-alpha.5](https://github.com/Novanglus96/LenoreSchedule/compare/v1.0.0-alpha.4...v1.0.0-alpha.5) (2026-01-23)


### Bug Fixes

* setup initial frontend view ([c89c380](https://github.com/Novanglus96/LenoreSchedule/commit/c89c3802460a80aa9857644e6cdad9682a9b9b83))
