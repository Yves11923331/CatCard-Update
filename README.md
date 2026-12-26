# CatCard-Update

猫卡应用更新用的最小仓库：只有最新一版 APK 与 `app-version.json`。
`.github/workflows/sync-latest-apk.yml` 定时（也可手动触发）读取
`Yves11923331/CatCard` 的最新 Release，把 APK 同步成 `catcard-latest.apk`，并生成版本信息。

- `app-version.json`：`version` / `apk` / `sha256` / `url`
- Pages：https://yves11923331.github.io/CatCard-Update/app-version.json
- 每次更新用单提交孤儿分支强推，仓库历史里只保留最新一份包。
