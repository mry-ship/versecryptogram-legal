# Verse Cryptogram · 法务静态页

Google Play 上架用的隐私政策与数据删除页。

已上线（GitHub Pages，分支 `main`，根目录）：

- 入口：https://mry-ship.github.io/versecryptogram-legal/
- 隐私政策（英文，商店填这个）：https://mry-ship.github.io/versecryptogram-legal/privacy.html
- 数据删除（英文）：https://mry-ship.github.io/versecryptogram-legal/data-deletion.html
- 隐私政策（中文）：https://mry-ship.github.io/versecryptogram-legal/privacy-zh.html
- 数据删除（中文）：https://mry-ship.github.io/versecryptogram-legal/data-deletion-zh.html

改完文件后 `git push`，Pages 会自动重新构建（约半分钟）。

## 文件

| 文件 | 用途 |
|---|---|
| `privacy.html` | 隐私政策（英文，商店填这个链接） |
| `data-deletion.html` | 数据删除与联系方式（英文） |
| `privacy-zh.html` | 隐私政策（中文） |
| `data-deletion-zh.html` | 数据删除与联系方式（中文） |
| `index.html` | 入口页 |
| `.nojekyll` | 让 Pages 原样输出文件，不走 Jekyll |

## 发布前必须处理

1. **署名已填好**：控制者 `Cozy Cat Games`，联系邮箱 `cozycatgames.legal@gmail.com`（与 `cozy-cat-jigsaw-legal` 一致）。若以后换主体或邮箱，改四个 HTML 里的这两处。
2. **内容必须与实际发版一致**，否则改页面而不是留着不实描述：
   - 若发版时仍**不接 Firebase**（目前 `Assets/` 下没有 `google-services.json`），删掉隐私政策里
     "Google Analytics for Firebase" 相关的表格行和第 3.2 节的对应条目，Data safety 也同步不申报。
   - 若发版时仍**不接 UMP 同意弹窗**（目前代码里没有任何 ConsentInformation 调用），
     第 5 节的"通过 Google 同意表单收集同意"和第 9 节的"更改同意"要改写。
   - 若之后新增了广告形式（激励视频）、崩溃上报或归因 SDK，要补进第 3.2 节和第 6 节。
3. **主体若有注册地址**，建议在第 1 节和联系方式里补上，便于欧洲经济区合规。
4. **游戏内也要有隐私政策入口**：Play 政策要求收集个人数据的应用在应用内也能打开隐私政策，
   目前游戏设置页没有任何隐私链接（`GameStrings.cs` 里没有 Privacy / Terms 文案）。

## 部署

```powershell
cd versecryptogram-legal
git init
git add -A
git commit -m "Add privacy policy and data deletion pages"
gh repo create versecryptogram-legal --public --source=. --remote=origin --push
gh api -X POST repos/<用户名>/versecryptogram-legal/pages -f source[branch]=main -f source[path]=/
```

之后在 Play Console 填：

- 隐私政策网址：`https://<用户名>.github.io/versecryptogram-legal/privacy.html`
- 数据删除网址：`https://<用户名>.github.io/versecryptogram-legal/data-deletion.html`
