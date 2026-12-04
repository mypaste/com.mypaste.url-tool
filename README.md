# URL 工具

MyPaste extension `com.mypaste.url-tool` (version `1.0.1`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「URL 工具」即可打开。

一页装下日常的 URL 与文本转换：URL 编码／解码（组件、整条链接、表单三种范围）、URL 拆分（协议到片段，查询参数按浏览器规则解码并保留重复项）、Base64（标准与 URL 安全字母表，解出的字节必须仍是 UTF-8 文本）、JWT（只解码头部与载荷、列出注册声明与过期时间，不校验签名）、转义（HTML 实体、Unicode `\uXXXX`、JSON 字符串）。

在设置里它是「菜单」下的一级页面；在剪切坞按 `Ctrl+Alt+U` 会把当前选中的记录开成独立扩展窗口，页面先按内容判断该用哪个工具（JWT、完整链接、Base64、百分号编码依次识别），左边可直接改用别的工具。复制走宿主剪贴板，并像其他菜单页一样记成一条新记录。全部转换在本机完成，不联网。

This repository is an independent package. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity, the `menus` entry and its `panelShortcut`, capability declaration (`entity.read`, needed for the dock's carried record).
- `src/panel.html`: the page's markup and styles; the host theme arrives as `--mp-*` tokens with a fallback palette for older hosts.
- `src/main.ts`: page state, rendering, keyboard handling and the menu bridge wiring.
- `src/tools.ts`: the conversions as pure functions, kept away from the DOM.
- `src/bridge.ts`: the menu-page channel (menu notice, carried item, draft ask/delivery, theme, copy, close).
- `scripts/build.mjs`: inlines the esbuild bundle into `panel.html` (1 MiB host limit enforced).

## Build

```bash
bun install
bun run typecheck
bun run build
bun run test
```

The generated `panel.html` is intentionally ignored; edit `src/panel.html` and `src/main.ts` instead.

## 致谢

编解码与解析按公开标准实现：WHATWG URL Standard https://url.spec.whatwg.org/ 、Base64 的 RFC 4648 https://www.rfc-editor.org/rfc/rfc4648 、JWT 的 RFC 7519 https://www.rfc-editor.org/rfc/rfc7519 、JSON 的 RFC 8259 https://www.rfc-editor.org/rfc/rfc8259 。本扩展没有引入第三方代码。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
