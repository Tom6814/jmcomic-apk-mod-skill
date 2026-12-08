---
name: "jmcomic-apk-mod-2.26"
description: "JMComic3 2.26.x APK 逆向修改：共享广告组件、first_links、签名校验绕过、GitHub Actions 打包。基于 2.26.10 实战经验。触发词：JMComic 2.26 去广告、JMComic 签名校验、APK 修改"
---

# JMComic3 2.26.x APK 逆向修改

> 适用于 2.26.x（实测 2.26.10 / 26101061）。通用架构、侦查七步法、打包思路沿用 ../jmcomic-apk-mod/SKILL.md；本 skill 只记录 2.26.x 差异，不改变 v2.0.29 skill 的语义。

## 1. 先确认广告是否都走同一个共享组件

    grep -rl 'adKey:"' assets/public/static/js/*.js

如果大量 JSX 都是 (0,X.jsx)(Y.A,{adKey:"..."})，找到 Y.A 对应的模块。2.26.10 中它是 chunk 8662 的 module 5255，导出函数 p。

在函数体最前面加早退（保留 app_user_notice 公告）：

    p=t=>{if("app_user_notice"!==(t&&t.adKey||""))return null;var e,n,p,_;let{adKey:h="",...}=t;

注意：这是在 hooks 之前返回。2.26.10 每个广告位是独立实例，实测正常；如果同一实例会在不同 adKey 间切换，把早退移到所有 hooks 之后，只改渲染分支。

## 2. first_links 文字链接

    grep -rl "first_links" assets/public/static/js/*.js

典型模式：

    return[...X.first_links||[],...Y]

全部替换为：

    return[]

2.26.10 共 15 处。另有变体：

    z=[...(L.first_links)||[],...O]      -> z=[]（会破坏状态，见第 3 节）
    C([...T.first_links||[],...a])        -> C([])

更稳的做法是只改渲染：把 children:z.map 改成 children:[].map，保留 z 的数据。

## 3. 不要把 5169 的 z/E/T 数据清空

2.26.10 的首页/线路选择在 5169.*.chunk.js。z（exchange_link）、E（splash_top）、T（pop1_list）既用于广告也参与启动状态。

直接 z=[] / {items:E}={items:[]} 会导致出现第 5 条默认线路并卡在「加載中」。

正确做法是保留数据，只改渲染：

    grid-rows-3 grid-cols-3 gap-4 mt-6 mx-6",children:z.map
    -> children:[].map

    E.map -> [].map

首页顶部 banner 广告轮播：

    !s&&(0,S.jsx)(j.RC
    -> !1&&(0,S.jsx)(j.RC

## 4. 路线后的倒计时广告页

2.26.10 在 5169.*.chunk.js 里有组件 V，渲染「看完等待3秒后，按右上角 X 關閉廣告」。把整个 V 组件替换为：

    V=e=>{const{onNext:t}=e;return(0,a.useEffect)((()=>{t()}),[]),null}

a 是该文件里的 React 变量名，按实际替换。这样进入该步骤会立即 onNext，不显示广告页，也不会留下右上角 X 与确认页重叠。

## 5. 18+ 确认页的文字链接和轮播

年龄确认组件里，z.map 渲染 9 个白色链接按钮。保留 z，只改渲染：

    children:z.map -> children:[].map

同一页的广告轮播用 E.map，改成：

    E.map -> [].map

## 6. 首页顶部小遊戲/小電影 tab

2.26.10 首页顶部 banner tab 在 5169 的 m 数组：

    {icon:...,label:i("banner.games"),link:"/games"},
    {icon:...,label:i("banner.movies"),link:"/movies"},

删除这两个对象即可。底部导航的 nav:"games"/nav:"movies" 是另一组，见第 7 节。

## 7. 底部导航 tab

    grep -rl 'nav:"games"\|nav:"movies"' assets/public/static/js/*.js

2.26.10 命中 11 个 chunk。每个文件删除整个 tab 对象（从 {icon: 到 link:"/games"} / link:"/movies"}），保留数组其余项。不要只删 label 或 icon，否则会留下空 tab。

## 8. 签名校验（2.26.10 新增）

重签后启动会弹「安全性警告」。反编译 classes.dex 后，在 MainActivity.smali 找到：

- 硬编码官方证书 SHA-256：88294155c8fce45461283ecbc15b5dc2b9399431235367d4d648e6fef272d46a
- 不匹配时 :cond_6 构建 AlertDialog 并 return-void。

最小绕过：在 :cond_6 标签后插入：

    goto :goto_1

这样不匹配时直接继续启动。也可以把硬编码哈希换成你的签名证书 SHA-256，但 debug keystore 每次重建都会变，goto 更稳。

注意：android:debuggable="true" 的包会跳过该检查；release 包不会。

## 9. GitHub Actions 打包

android-actions/setup-android@v3 在当前 runner 会因 tools 包不存在而失败。直接用 runner 预装的 SDK：

    env:
      ANDROID_SDK_ROOT: /usr/local/lib/android/sdk
      ANDROID_HOME: /usr/local/lib/android/sdk

步骤：

    - uses: actions/checkout@v4
    - uses: actions/setup-java@v5
      with:
        java-version: '17'
        distribution: 'temurin'
    - run: curl -fL -o apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v3.0.3/apktool_3.0.3.jar
    - run: java -jar apktool.jar b . -o app-unsigned.apk
    - run: |
        BT=$(ls -d "$ANDROID_SDK_ROOT"/build-tools/* | sort -V | tail -1)
        "$BT/zipalign" -v -p 4 app-unsigned.apk app-aligned.apk
        keytool -genkeypair -keystore debug.keystore -alias androiddebugkey \
          -keyalg RSA -keysize 2048 -validity 10000 \
          -storepass android -keypass android \
          -dname "CN=Debug, OU=Dev, O=JM" -noprompt
        "$BT/apksigner" sign --ks debug.keystore --ks-pass pass:android \
          --out JMComic3-debug.apk app-aligned.apk
        "$BT/apksigner" verify --verbose JMComic3-debug.apk

注意：apktool 工程要包含修改后的 assets/public/static/js；签名后再安装，安装前先卸载原版（签名不同）。

## 10. 验证清单（2.26.10）

- [ ] 启动不再弹安全性警告
- [ ] 线路选择默认 1，不出现第 5 条默认线路/卡加载
- [ ] 路线后无倒计时广告页
- [ ] 18+ 页无 9 个文字链接、无广告轮播、无多余 X
- [ ] 首页顶部无小遊戲/小電影 tab、无 banner 广告
- [ ] 底部导航无游戏/小电影
- [ ] 搜索/详情/阅读/登录/暗色模式正常
