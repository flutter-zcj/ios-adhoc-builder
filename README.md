# ios-adhoc-builder

iOS Ad Hoc 打包专用 CI 仓库。在 GitHub Actions 的 `macos-15` runner 上，把一个 Flutter 工程打成 **Ad Hoc IPA**，签名材料通过 App Store Connect API 自动生成，产物发布到 release `ios-adhoc-latest`。

> **本仓库是 PUBLIC。** 选公开是为了让 Actions（含 `macos-15`）免费运行、不吃私有仓库的计费分钟。代价是下面这些东西对任何人可下载：workflow 文件、`src-cache` release 里的**工程源码快照**、`ios-adhoc-latest` release 里的 **IPA**。Actions secrets（证书 / 密码 / 描述文件）仍然不可被外部读取。

## 这个仓库做什么

- 只放 iOS Ad Hoc 打包链路，不掺杂 Android OTA / 热更新流程。
- 源码不从 Git 拉取，而是从 release `src-cache` 的 tar.gz 源码快照解包（工程在局域网 GitLab，runner 够不着）。
- 签名用**手动签名**，只注入 Runner application target，避免 CocoaPods framework 拒绝 profile。

## 公开仓库的可见面

| 内容 | 匿名可访问 | 说明 |
|---|---|---|
| `.github/workflows/ios-adhoc.yml` | 是 | 只有参数和步骤，无密钥 |
| `src-cache` 的 `src-zmoanew.tar.gz` | 是 | 已实测可匿名下载，内含工程完整源码与 26 个 `path:` 依赖闭包 |
| `ios-adhoc-latest` 的 IPA | 是 | 拿着就能装到已注册 UDID 的 Ad Hoc 设备，也能解包看代码资源 |
| Actions secrets | 否 | 证书、密码、描述文件只在 runner 内解密 |
| Actions 日志 | 是 | 含 bundle id / 证书名 / profile 名，不含密码 |

不想公开源码或安装包的话：把仓库转回 private，或者把 `src-cache` / `ios-adhoc-latest` 移到私有仓库、workflow 用细粒度 PAT（secret `SRC_REPO_TOKEN`）跨仓库取快照。

## 目录

```
.github/workflows/ios-adhoc.yml   # 唯一的工作流：build → 注入签名 → archive → export → IPA
README.md
```

## 需要的 Repository Secrets

由本地 `ios_provision.py`（配合 App Store Connect Admin API key）自动写入：

| Secret | 内容 |
|---|---|
| `IOS_CERTIFICATE_AD_HOC` | Apple Distribution `.p12` 的 base64 |
| `IOS_CERTIFICATE_PASSWORD_AD_HOC` | `.p12` 密码 |
| `IOS_PROVISIONING_PROFILE_AD_HOC` | Ad Hoc `.mobileprovision` 的 base64 |

仓库本身不放任何私钥、Key ID、Issuer ID。

## 触发构建

Actions → **iOS Ad Hoc Build** → Run workflow，参数：

| 参数 | 说明 | 默认 |
|---|---|---|
| `build_id` | IPA 文件名标识 | `adhoc` |
| `source_tag` | 源码快照 release tag | `src-cache` |
| `source_asset` | 源码快照文件名 | `src-zmoanew.tar.gz` |
| `project_path` | 解包后的工程绝对路径 | `.../zmoanew` |
| `build_name` | MARKETING_VERSION | 空则用 pubspec |
| `build_number` | CURRENT_PROJECT_VERSION | 空则用 pubspec |

命令行：

```bash
gh workflow run ios-adhoc.yml -R flutter-zcj/ios-adhoc-builder \
  -f build_id=zerogis-v4.2.2 -f build_name=4.2.2 -f build_number=11
```

## 产物

- Actions 产物：`ipa-adhoc`（保留 14 天）
- Release：`https://github.com/flutter-zcj/ios-adhoc-builder/releases/download/ios-adhoc-latest/<build_id>.ipa`

## 源码快照

构建前必须保证 release `src-cache` 里有最新的源码 tar.gz：

```bash
python3 scripts/update_snapshot.py --project <Flutter 工程根目录> \
  --repo flutter-zcj/ios-adhoc-builder
```

改过代码就必须更新快照，否则 CI 打的是旧代码。

## 安全

- 私钥 `.p8`、Key ID、Issuer ID 只在本机使用，不写入本仓库任何文件。
- `.p12` 密码由脚本随机生成并直接写入 secret，不出现在日志里。
