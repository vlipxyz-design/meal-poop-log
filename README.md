# 吃饭拉屎记录 · Meal & Poop Log

一键记录吃饭、拉屎、维生素和月经的时间。纯静态网页（PWA），不需要服务器和数据库，也不用登录。

- 数据只存在用户自己的浏览器里（localStorage），不会上传
- 可以加到手机主屏幕，像 App 一样全屏打开，没网也能用
- 中英文切换（默认跟随手机语言）
- 导出 JSON 备份 / CSV 表格，可以导入备份

## 文件

```
index.html              整个应用（页面 + 样式 + 逻辑）
manifest.webmanifest    App 名字、图标、主题色
sw.js                   离线缓存
icons/                  图标
```

## 上线（GitHub Pages，免费，约 5 分钟）

1. 登录 GitHub，右上角 **+ → New repository**，起个名字（比如 `meal-log`），选 **Public**，点 **Create repository**。
2. 在新仓库页面点 **uploading an existing file**，把这个文件夹里的所有文件（包括 `icons` 文件夹）拖进去，点 **Commit changes**。
3. 进入仓库的 **Settings → Pages**，**Source** 选 **Deploy from a branch**，Branch 选 `main`，文件夹选 `/ (root)`，点 **Save**。
4. 等一两分钟，页面上方会显示网址：`https://你的用户名.github.io/meal-log/`。

也可以用 Vercel 或 Netlify：注册后选 “Import from GitHub”，选这个仓库，不用改任何设置，直接 Deploy。

## 本地预览

```
cd 这个文件夹
python3 -m http.server 8000
```

然后打开 http://localhost:8000 。（直接双击 index.html 也能用，但离线缓存要通过网址打开才生效。）

## 更新网页后

改完 `index.html` 后，把 `sw.js` 第 2 行的 `VERSION` 改一下（比如 `v1` 改成 `v2`）再上传。不改的话，已经装到主屏幕的用户可能还在用旧缓存。

## 注意

- iPhone 上，只在 Safari 里打开、长时间不用的网站，系统可能会清掉它的数据。加到主屏幕后就不会。所以页面里会提示用户添加到主屏幕，并提醒定期导出备份。
- 隐私/无痕模式下无法保存数据，页面会提示。
- 旧数据格式：如果要把 Claude 里那个版本的记录搬过来，可以导出成 `{"entries":[...]}` 格式的 JSON，用“导入备份”导入。
