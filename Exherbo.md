# 如何在 **[Exherbo Linux](http://www.exherbo.org)** 中安裝 **UCIMF**

## 添加 **[exhereses-cn](http://git.exherbo.org/summer/repositories/exhereses-cn/index.html)** 软件仓库

```
    sudo cave resolve -x repository/exhereses-cn
```

## 安裝 **UCIMF** 相關套件

```
    sudo cave resolve -x ucimf
```
選擇適合自己的輸入法引擎(以sunpinyin爲例，非拼音用戶可選擇ucimf-chewing或ucimf-openvanilla):
```
    sudo cave resolve -x1 ucimf-sunpinyin
```
命令執行完畢后會安裝如下軟體套件(ucimf set):
  * fbterm
  * fbterm-ucimf
  * libucimf
  * openvanilla-modules (?)
  * ucimf-openvanilla (?)
  * ucimf-sunpinyin (?)
  * ucimf-chewing (?)

Note: 標註(？)爲可選組件。