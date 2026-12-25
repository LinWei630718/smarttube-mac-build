# SmartTube Mac 雲端編譯

用 GitHub Actions 在 macOS runner 上編譯 [milika/SmartTubeIOS](https://github.com/milika/SmartTubeIOS) 的 Mac 版，不需要在自己的 MacBook 裝 Xcode。

## 使用方式

1. Actions 分頁 → **Build SmartTube for Mac** → **Run workflow**（上游版本預設 `master`，也可填 tag / commit）。
2. 等編譯完成（第一次抓 Swift 套件較久），在該次 run 的 **Artifacts** 下載 `SmartTube-macOS`。
3. 解開後有 `SmartTube-macOS.dmg`（拖到 Applications 安裝）與 `SmartTube-macOS.zip`。
4. 第一次開啟若被 Gatekeeper 擋下：對 SmartTube.app 按右鍵 → 打開 → 再按「打開」；或終端機執行 `xattr -dr com.apple.quarantine /Applications/SmartTube.app`。

## 說明

- 產出為 Universal 版（Apple Silicon + Intel），需求 macOS 14 以上。
- 本地修補：佔位 Firebase 設定、停用 Analytics/Crashlytics、移除 iCloud/App Group 權限、ad-hoc 簽名。代價是 iCloud 同步停用；播放、SponsorBlock、Google 登入不受影響。
- 公開 repo 的 macOS runner 免費；私有 repo 會以 10 倍費率扣 Actions 分鐘數。
- SmartTube 本體採 GPL-3.0 授權，原始碼見上游專案。
