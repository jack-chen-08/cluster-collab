# 会员空间平台 · 官网响应式栅格

一套可直接复用的官网展示层：Container（最大宽度 1200px、四档留白）、12 列 Grid、ResponsiveImage（四档 srcset 与宽高比预留），配一个示例首页与 Playwright 截图回归。

页面里的品牌、数据与配图全部是虚构的示意内容，不含任何真实企业或个人信息。

## 目录

| 路径 | 内容 |
| --- | --- |
| src/components/Container.tsx | 容器组件，负责 1200px 上限与 16/24/32/40px 两侧留白 |
| src/components/Grid.tsx | 12 列栅格与 GridItem，按断点声明 span |
| src/components/ResponsiveImage.tsx | 自适应图片，输出 480/960/1440/1920 四档 srcset |
| src/components/SiteHeader.tsx | 四档导航形态：折叠菜单 / 抽屉 / 横向导航 / 横向导航加二级下拉 |
| src/lib/srcset.ts | srcset 生成与校验，宽高集合写死为四档 |
| src/lib/span.ts | 断点列数与 span 收敛 |
| src/styles/tokens.css | 断点、留白、间距、字号令牌 |
| src/styles/layout.css | 容器与栅格实现 |
| src/styles/components.css | 页头、卡片、页脚等展示样式 |
| docs/breakpoints.md | 四档断点的列数、间距、导航形态说明 |
| docs/screenshots/ | 四个尺寸的整页截图 |
| docs/checks/ | 测试日志、AC 对照日志、安全扫描与反向对照记录 |
| tests/unit/ | srcset、令牌阶梯、span 收敛的单元测试 |
| tests/e2e/ | 四档断点的 Playwright 断言与截图回归 |
| tests/capture/ | 生成 docs/screenshots 的截图脚本 |
| scripts/make_images.py | 重新生成示意配图（纯几何图形，不依赖字体与网络） |
| scripts/normalize_log.py | 提交日志前清理本机路径与长哈希 |

## 环境

- Node.js 20 及以上（本项目在 Node 26 上验证）
- Python 3.10 及以上，仅在重新生成配图时需要 Pillow
- Playwright 首次使用需要 Chromium，命令见下

## 安装与运行

    npm install
    npm run build
    npm run preview

构建产物在 release/ 目录。预览服务由 vite 启动，端口在命令里自行指定。

## 命令

| 命令 | 作用 | 预期输出 |
| --- | --- | --- |
| npm run typecheck | TypeScript 全量类型检查 | 无错误，退出码 0 |
| npm run build | 生产构建 | release/index.html 与 release/assets 下两个文件 |
| npm test | 单元测试 | 3 个测试文件、20 条用例全部通过 |
| npm run test:e2e | 构建后跑 Playwright 断点断言与截图回归 | 37 条用例全部通过，退出码 0 |
| npm run shots | 重新生成 docs/screenshots 下的四张整页截图 | 四张 PNG 与 docs/checks/screenshot-metrics.log |

Playwright 由配置里的 webServer 自动拉起预览服务，不需要手工先开服务。

## 断点

| 断点 | 范围 | 列数 | 留白 | 间距 | 导航 |
| --- | --- | --- | --- | --- | --- |
| xs | 小于 576px | 12 | 16px | 16px | 折叠菜单加抽屉 |
| sm | 576 至 991px | 12 | 24px | 20px | 折叠菜单加抽屉 |
| md | 992 至 1279px | 12 | 32px | 24px | 横向导航加登录文字链 |
| lg | 1280px 及以上 | 12 | 40px | 32px | 横向导航加二级下拉与主按钮 |

细节与理由见 docs/breakpoints.md。

## 组件用法

    import { Container } from './components/Container';
    import { Grid, GridItem } from './components/Grid';
    import { ResponsiveImage } from './components/ResponsiveImage';

    <Container>
      <Grid>
        <GridItem span={{ xs: 12, sm: 6, md: 4, lg: 4 }}>卡片</GridItem>
      </Grid>
      <ResponsiveImage basePath="/images/hero" alt="示意配图" width={1920} height={1080} />
    </Container>

- Container 的内容区上限 1200px，两侧留白随断点变化，宽屏不再继续拉伸。
- Grid 在四档都保持 12 轨，卡片按 span 跨列：xs 每行一张，sm 每行两张，md 与 lg 每行三张。
- ResponsiveImage 的 basePath 指向不带宽度后缀的文件名，组件自行拼出四档；width 与 height 必填，用于预留宽高比。

## 证据

docs/checks/ 下每次交付都会刷新：

| 文件 | 内容 |
| --- | --- |
| test.log | 单元测试原始输出 |
| e2e.log | Playwright 断点断言与截图回归原始输出 |
| ac-evidence.log | 检查项、方法、预期、实测、证据文件五列对照 |
| clean-run.log | 全新克隆与全新依赖安装后的复跑输出 |
| negative-control.log | 故意改坏后测试确实变红的记录 |
| security-scan.log | 密钥与敏感串扫描结果 |
| screenshot-metrics.log | 四张截图的尺寸、字节数与短哈希 |
| metrics.log | 五个视口下容器宽、留白、列数、间距、标题字号与 currentSrc 的实测值 |

## 截图回归

基线在 tests/e2e/screenshots.spec.ts-snapshots/ 下，文件名带浏览器与平台后缀。同一浏览器版本下重跑应零差异；升级 Playwright 或更换操作系统后，用下面的命令重新生成基线并人工确认画面：

    npx playwright test tests/e2e/screenshots.spec.ts --update-snapshots

## 对接点

本单不依赖任何后端接口，图片来自仓库内的静态文件。接入真实官网时把 basePath 换成图床前缀即可，组件本身不需要改。
