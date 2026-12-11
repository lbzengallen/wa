# wa

用一个链接按设备打开 WhatsApp。iPhone 和 iPad 会打开 WhatsApp 商业版；Mac、Windows、Android 以及其他设备会打开标准的 `https://wa.me/...`。

## 用法

```
https://lbzengallen.github.io/wa/?phone=6582204557&text=你好
```

- `phone`（可简写为 `p`）：电话号码。`+`、空格、连字符会被去掉，只保留数字。
- `text`（可简写为 `t`）：可选，打开后预填的消息。

也可以写成 `?p=6582204557&t=你好`。没有有效号码时，页面会提示：`?phone=6582204557&text=你好`。

在仓库的 Settings → Pages 里，从 `main` 分支的根目录发布后即可使用上面的地址。
