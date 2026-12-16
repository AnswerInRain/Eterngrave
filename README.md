# 白昼尽头

基于 [Fuwari](https://github.com/saicaca/fuwari)（Astro 5 + Svelte + Tailwind CSS）构建的个人博客。

- 站点地址：https://eterngrave.littlewhite-blog.workers.dev/
- 自定义配置：`src/config.ts`
- 文章目录：`src/content/posts/`
- 部署平台：Cloudflare Workers（静态资源，wrangler 配置见 `wrangler.jsonc`）

## 本地开发

要求 Node.js 22、pnpm 9。

```sh
pnpm install
pnpm dev
```

新建文章：

```sh
pnpm new-post my-first-post
```

构建与预览：

```sh
pnpm build
pnpm preview
```

## 部署到 Cloudflare Pages

在 Cloudflare Dashboard 中连接本 GitHub 仓库，配置如下：

| 配置项 | 值 |
| --- | --- |
| Framework preset | Astro |
| Build command | `pnpm build` |
| Build output directory | `dist` |
| 环境变量 | `NODE_VERSION=22`（仓库根目录已有 `.node-version`） |

推送到 `main` 分支后会自动构建和发布。
