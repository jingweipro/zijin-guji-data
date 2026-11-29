# 子衿古籍 · 开放古籍数据

子衿古籍是一项免费公益阅读工程，致力于古籍数字化、传播与共同校勘。
在线阅读：https://guji.wuyunliuqi.top/

## 在线体验 / Live demo

[免费在线阅读](https://guji.wuyunliuqi.top/) · [全部古籍书目](https://guji.wuyunliuqi.top/catalogue/) · [阅读器源码与13张实机功能截图](https://github.com/jingweipro/zijin-guji-reader#实际界面截图--screenshots)

[<img src="https://raw.githubusercontent.com/jingweipro/zijin-guji-reader/main/docs/screenshots/05-mobile-reading.png" width="220" alt="子衿古籍手机宽度竖排阅读体验">](https://guji.wuyunliuqi.top/)

阅读器支持右起竖排、字体与纸色设置、全文检索、笔记、分享和电子书下载。截图来自公开阅读器实际运行界面（手机宽度模拟视口），并非概念图。

## 下载与使用 / Download & reuse
每部书的 `books/<id>/content.json` 是结构化正文，`edition.txt` 与 `edition.epub` 可直接下载阅读，`meta.json` 是版本与来源信息。`catalog-sharing.json` 登记每部书的许可、署名、来源和文件 SHA-256。请保留这些信息与对应出处页。
Each book includes JSON, TXT, EPUB, metadata and attribution. Preserve per-book notices and follow its original license. No blanket software license applies to the collection.

## 授权 / Licensing
本仓库不对公有领域的古籍原文主张专有权利；电子整理、校注等依法受保护的贡献按各自许可使用。子衿古籍拥有权利的整理贡献沿用相应书籍许可。权利人继续保有其权利。各书的详细许可、修改说明与上游链接见出处页及目录清单。

本组共 40 部。1 部采用 CC BY 4.0，38 部采用 CC BY-SA 4.0，1 部采用 MIT。MIT 原文见 licenses/MIT-chinese-poetry.txt。

## 书目 / Catalogue

| 书名 | 许可 | 下载 | 出处 |
|---|---|---|---|
| 太乙金華宗旨 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/taiyi-jinhua-zongzhi/edition.txt) · [EPUB](books/taiyi-jinhua-zongzhi/edition.epub) · [JSON](books/taiyi-jinhua-zongzhi/content.json) | [版本及署名](s/01.html) |
| 了凡四訓 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/liaofan-sixun/edition.txt) · [EPUB](books/liaofan-sixun/edition.epub) · [JSON](books/liaofan-sixun/content.json) | [版本及署名](s/02.html) |
| 黃帝內經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/huangdi-neijing/edition.txt) · [EPUB](books/huangdi-neijing/edition.epub) · [JSON](books/huangdi-neijing/content.json) | [版本及署名](s/03.html) |
| 論語 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/lunyu/edition.txt) · [EPUB](books/lunyu/edition.epub) · [JSON](books/lunyu/content.json) | [版本及署名](s/04.html) |
| 菜根譚 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/caigentan/edition.txt) · [EPUB](books/caigentan/edition.epub) · [JSON](books/caigentan/content.json) | [版本及署名](s/05.html) |
| 浮生六記 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/fusheng-liuji/edition.txt) · [EPUB](books/fusheng-liuji/edition.epub) · [JSON](books/fusheng-liuji/content.json) | [版本及署名](s/06.html) |
| 夢溪筆談 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/mengxi-bitan/edition.txt) · [EPUB](books/mengxi-bitan/edition.epub) · [JSON](books/mengxi-bitan/content.json) | [版本及署名](s/07.html) |
| 茶經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/chajing/edition.txt) · [EPUB](books/chajing/edition.epub) · [JSON](books/chajing/content.json) | [版本及署名](s/08.html) |
| 詩品 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/shipin/edition.txt) · [EPUB](books/shipin/edition.epub) · [JSON](books/shipin/content.json) | [版本及署名](s/09.html) |
| 大學 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/daxue/edition.txt) · [EPUB](books/daxue/edition.epub) · [JSON](books/daxue/content.json) | [版本及署名](s/10.html) |
| 中庸 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/zhongyong/edition.txt) · [EPUB](books/zhongyong/edition.epub) · [JSON](books/zhongyong/content.json) | [版本及署名](s/11.html) |
| 孟子 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/mengzi/edition.txt) · [EPUB](books/mengzi/edition.epub) · [JSON](books/mengzi/content.json) | [版本及署名](s/12.html) |
| 老子河上公注 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/laozi-heshanggong/edition.txt) · [EPUB](books/laozi-heshanggong/edition.epub) · [JSON](books/laozi-heshanggong/content.json) | [版本及署名](s/13.html) |
| 水滸傳 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/shuihu-zhuan/edition.txt) · [EPUB](books/shuihu-zhuan/edition.epub) · [JSON](books/shuihu-zhuan/content.json) | [版本及署名](s/14.html) |
| 三國演義 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/sanguo-yanyi/edition.txt) · [EPUB](books/sanguo-yanyi/edition.epub) · [JSON](books/sanguo-yanyi/content.json) | [版本及署名](s/15.html) |
| 西遊記 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/xiyou-ji/edition.txt) · [EPUB](books/xiyou-ji/edition.epub) · [JSON](books/xiyou-ji/content.json) | [版本及署名](s/16.html) |
| 國語 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/guoyu/edition.txt) · [EPUB](books/guoyu/edition.epub) · [JSON](books/guoyu/content.json) | [版本及署名](s/17.html) |
| 陳書 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/chenshu/edition.txt) · [EPUB](books/chenshu/edition.epub) · [JSON](books/chenshu/content.json) | [版本及署名](s/18.html) |
| 牡丹亭 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/mudanting/edition.txt) · [EPUB](books/mudanting/edition.epub) · [JSON](books/mudanting/content.json) | [版本及署名](s/19.html) |
| 千字文 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [TXT](books/qianziwen/edition.txt) · [EPUB](books/qianziwen/edition.epub) · [JSON](books/qianziwen/content.json) | [版本及署名](s/20.html) |
| 聲律啓蒙 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/shenglv-qimeng/edition.txt) · [EPUB](books/shenglv-qimeng/edition.epub) · [JSON](books/shenglv-qimeng/content.json) | [版本及署名](s/21.html) |
| 莊子 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/zhuangzi/edition.txt) · [EPUB](books/zhuangzi/edition.epub) · [JSON](books/zhuangzi/content.json) | [版本及署名](s/22.html) |
| 夜航船 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/yehangchuan/edition.txt) · [EPUB](books/yehangchuan/edition.epub) · [JSON](books/yehangchuan/content.json) | [版本及署名](s/23.html) |
| 金匱要略 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/jinkui-yaolue/edition.txt) · [EPUB](books/jinkui-yaolue/edition.epub) · [JSON](books/jinkui-yaolue/content.json) | [版本及署名](s/24.html) |
| 周易 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/zhouyi-jing/edition.txt) · [EPUB](books/zhouyi-jing/edition.epub) · [JSON](books/zhouyi-jing/content.json) | [版本及署名](s/25.html) |
| 詩經 | [MIT](https://github.com/chinese-poetry/chinese-poetry/blob/b8594f81a89752241442f2ce267d6f66f96704ee/LICENSE) | [TXT](books/shijing/edition.txt) · [EPUB](books/shijing/edition.epub) · [JSON](books/shijing/content.json) | [版本及署名](s/26.html) |
| 傳習錄 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/chuanxilu/edition.txt) · [EPUB](books/chuanxilu/edition.epub) · [JSON](books/chuanxilu/content.json) | [版本及署名](s/27.html) |
| 山海經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/shanhaijing/edition.txt) · [EPUB](books/shanhaijing/edition.epub) · [JSON](books/shanhaijing/content.json) | [版本及署名](s/28.html) |
| 古文觀止 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/guwen-guanzhi/edition.txt) · [EPUB](books/guwen-guanzhi/edition.epub) · [JSON](books/guwen-guanzhi/content.json) | [版本及署名](s/29.html) |
| 孝經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/xiaojing-jing/edition.txt) · [EPUB](books/xiaojing-jing/edition.epub) · [JSON](books/xiaojing-jing/content.json) | [版本及署名](s/30.html) |
| 爾雅 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/erya-jing/edition.txt) · [EPUB](books/erya-jing/edition.epub) · [JSON](books/erya-jing/content.json) | [版本及署名](s/31.html) |
| 荀子 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/xunzi/edition.txt) · [EPUB](books/xunzi/edition.epub) · [JSON](books/xunzi/content.json) | [版本及署名](s/51.html) |
| 神滅論 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/shenmie-lun/edition.txt) · [EPUB](books/shenmie-lun/edition.epub) · [JSON](books/shenmie-lun/content.json) | [版本及署名](s/52.html) |
| 誡子書 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/jiezi-shu/edition.txt) · [EPUB](books/jiezi-shu/edition.epub) · [JSON](books/jiezi-shu/content.json) | [版本及署名](s/53.html) |
| 教條示龍場諸生 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/jiaotiao-longchang/edition.txt) · [EPUB](books/jiaotiao-longchang/edition.epub) · [JSON](books/jiaotiao-longchang/content.json) | [版本及署名](s/54.html) |
| 太上感應篇 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/taishang-ganying-pian/edition.txt) · [EPUB](books/taishang-ganying-pian/edition.epub) · [JSON](books/taishang-ganying-pian/content.json) | [版本及署名](s/55.html) |
| 太上老君說常清靜經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/qingjing-jing/edition.txt) · [EPUB](books/qingjing-jing/edition.epub) · [JSON](books/qingjing-jing/content.json) | [版本及署名](s/56.html) |
| 寒窯賦（破窯賦） | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/hanyao-fu/edition.txt) · [EPUB](books/hanyao-fu/edition.epub) · [JSON](books/hanyao-fu/content.json) | [版本及署名](s/57.html) |
| 黃帝陰符經 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/huangdi-yinfu-jing/edition.txt) · [EPUB](books/huangdi-yinfu-jing/edition.epub) · [JSON](books/huangdi-yinfu-jing/content.json) | [版本及署名](s/58.html) |
| 備急千金要方 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [TXT](books/beiji-qianjin-yaofang/edition.txt) · [EPUB](books/beiji-qianjin-yaofang/edition.epub) · [JSON](books/beiji-qianjin-yaofang/content.json) | [版本及署名](s/59.html) |

## 纠错 / Corrections
欢迎使用 Issues 提交书名、版本、章句、原始出处及修改理由。不要上传未授权资料或个人信息。
