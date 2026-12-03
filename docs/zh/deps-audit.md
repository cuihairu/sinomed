# Dependabot 依赖告警清理（分批升级轮）

对照基准：GitHub dependabot open alerts **188 条**（快照 2026-10-08：critical 29 / high 74 / medium 74 / low 11）。
分布：npm 187（`app/pnpm-lock.yaml` 131、`web/pnpm-lock.yaml` 52、`docs/pnpm-lock.yaml` 4）+ rust 1（`desktop/src-tauri/Cargo.lock` glib）。

口径约定：

- 告警全部落在 **lockfile 传递依赖**上（manifest 均为 lockfile，非直接依赖声明）。修复三档：
  1. **范围内升级**：`pnpm up --depth=Infinity --lockfile-only <pkg>@<fix>` 改 lockfile resolution，不动 node_modules；
  2. **overrides 钉版**：修复版超出父依赖 semver 范围、但属于 dev-only 或未使用路径时，package.json `pnpm.overrides` 强制（构建+测试全绿兜底）；
  3. **upstream-blocked 登记**：无补丁版本（NO-PATCH）、或修复版被上游依赖树钉死（如 Taro 3.6.x 钉 swiper 6）→ 如实登记不动。
- **每批全绿才提交推送下一批**：server `./mvnw test` + web/kiosk/tablet/app 各端构建 + desktop `cargo check`。
- 告警计数随升级自动关闭，最终以 dependabot 面板归零（或剩余=blocked 登记）为完成标准。

## 批次进度

- [x] 批1 critical（29 条）→ commit 见 git log：lockfile up vm2@3.12.2/proxy-addr@2.0.8/websocket-driver@0.7.5/form-data@2.5.6+4.0.6（app+web）、underscore→1.13.7（web 范围内）；overrides 补钉 form-data@2.3.3→2.5.6（app+web，request@2.88.2 精确钉死）+ immer@8→9.0.21（web，dva-immer ^8 范围外）；swiper critical 1 条 blocked（见登记表）。全端绿：server 4/4、web/kiosk/tablet/app build 过、cargo check 过
- [x] 批2 high（74 条）：app up source-map-js/fast-uri/brace-expansion×2/lodash-es/joi/js-yaml/browserslist/svgo/immutable/minimatch/qs/ws/glob + web up react-router/node-fetch/path-to-regexp×2/@babel/core；overrides 新增 app{serialize-javascript@6→7.0.5, tough-cookie@2→4.1.4, tmp→0.2.7, adm-zip@0.4.16→0.6.1, glob@10.2.6→10.5.0, compression@1.7.4→1.8.2, http-cache-semantics@3.8.1→4.1.1（后改范围形式 `<4.3.0: 4.3.0`，见登记表）, minimatch@3.0.8/9.0.3→修复版, node-fetch@1→2.7.0} web{axios@0.27.2→0.34.0, underscore@1.7.0→1.13.8, debug@0.7.4→2.6.9, postcss@7→8.5.28, path-to-regexp@8.2.0→8.4.0}；app 的 postcss@7 override 实测破坏 Taro 老 autoprefixer（unprefixed undefined 构建崩）已撤销→blocked 登记。全端绿（app 重建 0，仅框架自带 2 warning）。audit 余量：app crit3/high8/med29/low0、web crit0/high4/med15/low1——剩余=blocked 清单（见下表）
- [x] 批3 medium（74 条）：app up http-proxy-middleware→2.0.10/@humanfs/node→0.16.8/colord→2.9.4/qs→6.16.0 + web up @babel/runtime→7.29.10/qs；overrides app{got@8.3.2/9.6.0→11.8.5, esbuild@0.19.12/0.14.54→0.25.0, uuid@8.3.2/3.4.0→11.1.1, qs@6.5.5/6.14.2→6.16.0, decode-uri-component→0.5.0, postcss-selector-parser@6.1.4→7.1.6, webpack-dev-server@4.11.1→5.2.6（实测撤销，见登记）} web{log4js@1.1.1→6.4.0, esbuild@0.18.20/0.21.4→0.25.0, uuid@3.4.0→11.1.1, decode-uri-component→0.5.0, postcss-selector-parser@6→7.1.6, react-router@6.3.0→6.30.6, @babel/runtime@7.23.6→7.29.10} docs{esbuild@0.21.5→0.25.0}；webpack-dev-server override 实测破坏 Taro dev:h5（wds5 options schema 不兼容 Taro 3.6.40 编程式集成，dev server 起不来）已撤销→blocked 登记，dev:h5 冒烟复测 6s 返回 200。全端绿（七端含 docs VitePress build）。audit 余量：app crit3/high8/med13/low0、web crit0/high4/med4/low1、docs med2/high1——剩余=blocked 清单
- [x] 批4 low（11 条）：无可动项——app low 已被前三批顺带清零（body-parser→1.20.6、postcss-selector-parser、@babel/core→7.29.6、@babel/runtime→7.29.10 均已到位）；web 唯一 low=elliptic 6.6.1 NO-PATCH（已登记）
- [x] 批5 rust：glib 0.18.5 唯一告警——`cargo update -p glib --precise 0.20.0` 实测被依赖图拒绝（tauri 2.12.1 → gtk ^0.18 → glib ^0.18，0.x 语义跨 minor 即 breaking），blocked 登记；Cargo.lock 零变更
- [x] 终验（2026-10-08）：dependabot open **188 → 36**（-81%：critical 29→3、high 74→12、medium 74→20、low 11→1），面板剩余 36 条按包聚合 17 项与 upstream-blocked 登记表逐一吻合、零遗漏——swiper/decompress/braces/git-clone/html-minifier/node-forge/http-cache-semantics/webpack-dev-middleware/postcss/mockjs/extract-zip/elliptic/request/sprintf-js/webpack-dev-server/react-router(7.x 线)/vite(vitepress 钉)/glib。全部为 NO-PATCH 或上游依赖树钉死，解除路径=工具链大版本升级（Taro/umi/vitepress/tauri），按轮次口径不动
- [x] 补批（2026-10-12）：web mockjs high 1 条解除——mockjs 本身 NO-PATCH，但其依赖链 `umi-presets-pro → @umijs/max-plugin-openapi → @umijs/openapi` 属未使用功能（服务层手写维护），移除该 devDep 及 config 中 openAPI/requestRecord 配置，锁文件 -1179 行零 mockjs；web jest 17 绿 + build 绿；dependabot #12 归 fixed。剩余 blocked 35 条口径不变
- [x] 收口（2026-10-14 复核）：dependabot 面板 open **0**，完成标准「面板归零」达成（fixed 100+、dismissed 18——dismissed 集中在 2026-10-11 手工登记，not_used 14 / tolerable_risk 4，10 包 swiper/decompress/braces/git-clone/extract-zip/request/sprintf-js/elliptic/glib/react-router 全部在登记表内）；登记表 18 行中 webpack-dev-server/vite 已解除（2026-10-13 范围形式 override），余 16 行 NO-PATCH/钉死维持，解除路径仍=工具链大版本升级（Taro/umi/vitepress/tauri），按轮次口径不动
- [x] 跟进轮（2026-11-09）：收口后重开的 advisory 已清——web 钉 `minimatch@<11.0.1: '>=11.0.1'`、`fast-uri@<3.1.9: 3.1.9`、`@hono/node-server@<2.1.3: 2.1.3`（commit 516c9e9）；desktop 跟 rustls 0.23.45→0.23.46（commit 0bdac96）。minimatch override 随后按越权审核发现收窄为 `minimatch@^9.0.4: '>=11.0.1'`（commit b983316；原范围还把声明 `^3` 的 recursive-readdir / test-exclude 提到 11.0.5，test-exclude 在默认导入调用形态下崩）。残余风险如实登记不清除：收窄后 `glob@10.5.0` 仍配对 minimatch 11.0.5，该配对的文件匹配已坏（2026-11-14 复现：web `globSync('src/**/*.test.{ts,tsx,js,jsx}')` 0/7 命中盘上实有测试文件，app 的 glob@10.5.0＋minimatch@9 配对命中真实文件；已按待修登记在 todo.md Codex 深审节）——现行 build/jest 门禁不走该路径，故仍绿。web 门禁复核 2026-11-14：`pnpm install --frozen-lockfile` 一致。
- [x] 跟进轮（2026-12-04）：新一波 advisory 重开面板——app 1 → 15（新公告：cross-spawn critical；websocket-driver critical + high ×5；ws high；http-proxy-middleware high + moderate；minimatch high + moderate；terser moderate；glob moderate）、web 5 → 11（cross-spawn/ws/minimatch/terser 同族）、desktop 新增 cookie 告警 #423。修复（commit adac273；两处 `pnpm-workspace.yaml`，lockfile 重锁，`pnpm install --frozen-lockfile` 一致）：app `cross-spawn@>=7.0.0 <7.1.0: 7.1.0` / `ws@>=8.0.0 <8.23.0: 8.23.0` / `websocket-driver@>=0.7.0 <0.8.2: 0.8.2` / `http-proxy-middleware@>=2.0.0 <2.0.12: 2.0.12` / `terser@>=5.0.0 <5.51.3: 5.51.3` / minimatch 重定界 `>=7.4.0 <11.0.8: 11.0.8` / glob 钉 14.0.2→14.0.6；web `minimatch@>=7.4.0 <11.0.8: 11.0.8`（glob@14 原生配对随之到 11.0.8）+ 同款 cross-spawn / ws / terser 钉。轮后 audit：app → 1（request NO-PATCH）、web → 5（elliptic NO-PATCH + react-router ×4，补丁仍仅 7 线，维持代决）、docs 0（未动）。门禁绿：app `pnpm test` 2/2 + `tsc --noEmit --skipLibCheck` 0 错 + build:weapp / build:h5 编译成功（框架自带 2 warning）；web jest 10 套件 38 例（含 globTooling 在 minimatch 11.0.8 下的真实文件匹配）+ tsc 0 错 + lint 无输出 + build exit 0。desktop 复核：zip crate 最新 9.9.0、仍无 4.x 补丁，tauri-plugin-updater 最新 2.14.1 仍声明 `zip ^4` → blocked 不变；cookie 0.18.3（2026-11-23 发布）早于公告（2026-12-01）→ 按 NO-PATCH 登记。

## upstream-blocked 登记

| 包 | manifest | 告警 | blocked 原因 |
|---|---|---|---|
| swiper | app/pnpm-lock.yaml | critical 1 | ✅ 已解除（VULN-SINOMED-004，commit 631d38d，后经 585c4c5 对齐 12.2.0）：override `swiper: 12.2.0` + 显式依赖 + scripts/swiper-shim 桥接 v6 API 与修饰类 CSS；audit 不再命中 swiper |
| decompress 4.2.1 | app/pnpm-lock.yaml | critical 2 | ✅ 已解除（2026-11-27）：唯一链路为 `@tarojs/cli > download-git-repo > download > decompress`；已用本地零依赖 shim 替换 download-git-repo（本仓不使用的 `taro init/create` 路径），该链已从 lockfile 消失 |
| braces 3.0.3 | app+web/pnpm-lock.yaml | high 各1 | NO-PATCH（3.0.3 已是发布线最新，advisory 无补丁版本） |
| git-clone 0.1.0 | app/pnpm-lock.yaml | high 1 | ✅ 已解除（2026-11-27）：同一个 download-git-repo shim 使 git-clone 从 lockfile 消失 |
| html-minifier 4.0.0 | app/pnpm-lock.yaml | high 1 | ✅ 已解除（VULN-SINOMED-002，commit c63bb09）：override `html-minifier: npm:html-minifier-terser@^6.1.0` 换掉弃坑包；audit 不再命中 html-minifier |
| node-forge 1.4.0 | app/pnpm-lock.yaml | high 1 | NO-PATCH（1.4.0 已最新，advisory 无补丁） |
| http-cache-semantics 4.1.1 | app/pnpm-lock.yaml | high 1 | ✅ 已解除（2026-10-13）：NO-PATCH，但 override 换范围形式钉修复版 `http-cache-semantics@<4.3.0: 4.3.0`（app/package.json:106），锁文件已全量 4.3.0 |
| webpack-dev-middleware 5.3.4 | app/pnpm-lock.yaml | high 1 | ✅ 已解除（2026-10-13）：override `webpack-dev-middleware@<7.4.6: 7.4.6` 钉修复版（app/package.json），Taro webpack5-runner 兼容 |
| postcss 7.0.39 | app/pnpm-lock.yaml | high/medium | ✅ 已解除（2026-10-13）：override 换范围形式 `postcss@<8.5.23: 8.5.28` + `autoprefixer@9: ^10.4.21`（app/package.json:107-108），构建绿 |
| mockjs 1.1.0 | web/pnpm-lock.yaml | high 1 | ✅ 已解除（2026-10-12）：NO-PATCH（上游停更），但依赖链 `umi-presets-pro → @umijs/max-plugin-openapi → @umijs/openapi → mockjs` 属未使用功能（服务层手写维护、openAPI/requestRecord 配置一并移除），整体摘除后锁文件零 mockjs，alert #12 归 fixed |
| extract-zip 1.7.0 | web/pnpm-lock.yaml | high 2 | ✅ 已解除（2026-11-27）：唯一链路为 `@ant-design/pro-cli > carlo > puppeteer-core > extract-zip`；已删除 pro-cli（其唯一 `i18n-remove` 脚本本已崩溃——`Failed to load config "prettier"`，且 umi max 4 无原生替代），extract-zip 已从 lockfile 消失 |
| elliptic 6.6.1 | web/pnpm-lock.yaml | low 1 | NO-PATCH（6.6.1 已最新线） |
| request 2.88.2 | app+web/pnpm-lock.yaml | medium | NO-PATCH（上游弃坑；其漏洞主链 form-data 已 override 2.5.6 缓解） |
| sprintf-js | app+web/pnpm-lock.yaml | medium | NO-PATCH（1.1.2 修复未发布） |
| webpack-dev-server 4.11.1 | app/pnpm-lock.yaml | medium 2/high 2 | ✅ 已解除（2026-10-13）：override 换范围形式 `webpack-dev-server@<5.2.6: 5.2.6`（app/package.json:109）——只钉住依赖树内传递实例，Taro 编程式集成入口不受 wds5 schema 影响 |
| react-router 6.30.6 | web/pnpm-lock.yaml | medium 1 | 该实例剩余 1 条 advisory 修复版 7.18.0 为 major 跳版，umi max 集成 react-router 6，跳 7 破坏路由栈（6.3.0 旧实例已 override 到 6.30.6） |
| vite 5.4.21 | docs/pnpm-lock.yaml | high 1/medium 1 | ✅ 已解除（2026-10-13）：override `vite@<6.4.3: 6.4.3` 钉修复版（C12 后迁至 docs/pnpm-workspace.yaml），vitepress 1.6.4 构建绿。新公告 2026-11-27（queries 绕过 server.fs.deny，=6.4.4，告警 #398）：钉抬到 `vite@<6.4.5: 6.4.5`（commit 5dca074），audit 归零 |
| glib 0.18.5 | desktop/src-tauri/Cargo.lock | medium 1 | tauri 2.12.1 → gtk ^0.18 → glib ^0.18 钉死，0.20.0 需 gtk-rs 0.20 线（tauri/wry 升级跟随） |
| zip 4.6.1 | desktop/src-tauri/Cargo.lock | critical 1 / high 2（告警 #395-397） | tauri-plugin-updater 2.13.1 声明 `zip = "^4"` 钉死；4.6.1 已是 4.x 线最新，修复版 9.0.0+/9.0.5 为 major 跳版（与 glib 同类，解除=tauri-plugin-updater 大版本升级）。运行时面：仅 updater 自身解压路径；更新包来自本仓 GitHub nightly 通道且解压前强制 minisign 签名校验（已配 pubkey），可达输入限于自发布的签名验证包（2026-11-27）。复核 2026-12-04：zip crate 最新 9.9.0、仍无 4.x 补丁；tauri-plugin-updater 最新 2.14.1 仍声明 `zip ^4` → 不变 |
| fast-uri 3.1.8 | app/pnpm-lock.yaml | moderate 1 | ✅ 已解除（2026-11-27 新公告轮）：范围 override `fast-uri@<3.1.9: 3.1.9`，在 ajv 声明 `^3.0.1` 范围内 |
| qs ≤6.16.0 | app+web/pnpm-lock.yaml | moderate 各 1 | ✅ 已解除（2026-11-27 新公告轮）：范围 override `qs@<6.16.1: 6.16.1` 取代原两个精确钉（6.5.5/6.14.2） |
| glob 10.5.0 | app/pnpm-lock.yaml | moderate 1 | ✅ 已解除（2026-11-27 新公告轮）：`glob@10.2.6: 10.5.0` 钉抬到 `14.0.2`（原生配对 minimatch ^11）；消费方 @tarojs/plugin-doctor 仅在 `taro doctor` 加载，构建/CI 不用。新公告 2026-12-04（`ignore` 模式缺 braceExpandMax 上限，>=13.0.5 <=14.0.5，告警 #419）：钉抬到 `14.0.6`（与 web 的 glob 同版），audit 归零 |
| minimatch 7.4.9 / 9.0.x | app/pnpm-lock.yaml | moderate | ✅ 已解除（2026-11-27 新公告轮）：范围 override `minimatch@>=7.0.0 <11.0.1: 11.0.1`；消费方逐一核验兼容——@typescript-eslint/typescript-estree 为命名导入 `minimatch.minimatch`，npm-check>depcheck 是 @tarojs/cli dist 从不 require 的死依赖。新公告 2026-12-04（长通配编译二次方回归，>=11.0.0 <=11.0.6 high 告警 #420/#422 + >=7.4.0 <=11.0.7 moderate）：override 重定界为 `minimatch@>=7.4.0 <11.0.8: 11.0.8`（app 与 web 同款；web 的 glob@14 原生配对 ^11.0.5 随之到 11.0.8，globTooling.test.ts 真实文件匹配仍绿） |
| hono 4.13.13 / @hono/node-server 2.1.3 | web/pnpm-lock.yaml | moderate 5 | ✅ 已解除（2026-11-27 新公告轮）：范围 override `hono@<4.13.16: 4.13.16` + `@hono/node-server@<2.1.6: 2.1.6` |
| react-router 6.30.6（公告 ×4） | web/pnpm-lock.yaml | moderate 3 / high 1（audit） | 6 线无补丁（仅 7.18.0 / 7.18.3 修复，major 跳版）；umi max 4 集成 react-router 6，跳 7 破坏路由栈——维持上方已代决口径（重评触发=umi/router 大版本）；第 3 条公告 2026-11-27 为 SSR hydrated deserializeErrors() 构造器注入，告警 #147 open；第 4 条公告 2026-12-04（>=6.0.0 <7.18.3 high + moderate，修复仍 7.18.3）→ 同一代决口径 |
| request 2.88.2（SSF 公告） | app/pnpm-lock.yaml | moderate 1 | 已在上方登记 NO-PATCH；本轮后 app audit 8 → 1，仅余该项 |
| cross-spawn 7.0.6 | app+web/pnpm-lock.yaml | critical 1（audit） | ✅ 已解除（2026-12-04）：范围 override `cross-spawn@>=7.0.0 <7.1.0: 7.1.0`——在 `^7` 消费方范围内（app 为 @tarojs/helper 链、web 为构建工具链）；audit 不再命中 cross-spawn |
| ws 8.22.0 | app+web/pnpm-lock.yaml | high 1（audit） | ✅ 已解除（2026-12-04）：范围 override `ws@>=8.0.0 <8.23.0: 8.23.0`——jsdom 21 + webpack-dev-server 5.2.6 声明 `^8`；audit 不再命中 ws |
| websocket-driver 0.7.5 | app/pnpm-lock.yaml | critical 1 / high 5（audit） | ✅ 已解除（2026-12-04）：范围 override `websocket-driver@>=0.7.0 <0.8.2: 0.8.2`；消费方 faye-websocket@0.11.4 声明 `>=0.7.0`，链路（sockjs → webpack-dev-server）纯 dev；重锁后 weapp/h5 构建绿 |
| http-proxy-middleware 2.0.10 | app/pnpm-lock.yaml | high 1 / moderate 1（audit） | ✅ 已解除（2026-12-04）：范围 override `http-proxy-middleware@>=2.0.0 <2.0.12: 2.0.12`——webpack-dev-server 5.2.6 声明 `^2.0.7`，dev 链路；覆盖告警 #424（fixRequestBody 请求走私） |
| terser 5.46.0 / 5.51.2 | app+web/pnpm-lock.yaml | moderate 1（audit） | ✅ 已解除（2026-12-04）：范围 override `terser@>=5.0.0 <5.51.3: 5.51.3` 把两处解析收敛到单一 5.51.3（terser-webpack-plugin 声明 `^5`）；weapp/h5/umi 构建绿 |
| cookie 0.18.2 | desktop/src-tauri/Cargo.lock | medium 1（告警 #423） | NO-PATCH（GHSA-8wcq-xq25-7fhm，2026-12-01：fork 出的进程私 cookie nonce 可重复；公告未给出补丁版本——cookie 0.18.3 发布于 2026-11-23、早于公告，升级不构成修复）；消费方为 tauri http 栈 |
