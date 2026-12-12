# 低效能模式適用的處理器

[English summary](#english-summary)

低效能模式會減少特效並取消頁面動畫，讓較舊或入門級的裝置也能順暢使用 SOPHRON。

在 Android 裝置上首次使用時，SOPHRON 會依照裝置的規格，決定是否預設開啟低效能模式。此設定僅為初始值，您可以隨時在「設定」中開啟或關閉；一經更改，即以您的選擇為準。

偵測過程只在裝置上進行，不會儲存或傳送任何裝置資料。

## 預設開啟的條件

裝置符合以下任何一項條件，即會預設開啟低效能模式：

1. Android 版本低於 10。
2. 處理器屬於下方清單所列的系列。
3. 處理器不在清單中，但裝置規格較低：
   - 記憶體為 3 GB 或以下；
   - 最快的核心低於 1.9 GHz；或
   - 核心數量為 4 個或以下。

## 清單的收錄原則

- 2019 年或以前推出的處理器，包括當年的旗艦型號。
- 2021 年或以前推出的中階處理器。
- 入門系列的處理器，不限推出年份。

清單只列出各系列的主要型號。採用相同晶片的其他型號，亦適用相同規則。

## 處理器清單

### Qualcomm Snapdragon

| 系列 | 型號 |
| --- | --- |
| 2 系列 | 200、205、208、210、212、215 |
| 4 系列 | 400、410、412、415、425、427、429、430、435、439、450、460、480、480+、4 Gen 1、4 Gen 2、4s Gen 2 |
| 6 系列 | 610、615、616、617、625、626、630、632、636、650、652、653、660、662、665、670、675、678、680、685、690、695、6 Gen 1 |
| 7 系列（2021 年或以前） | 710、712、720G、730、730G、732G、750G、765、765G、768G、778G、778G+、780G |
| 8 系列（2019 年或以前） | S4、600、800、801、805、808、810、820、821、835、845、850、855、855+、860 |

### MediaTek

| 系列 | 型號 |
| --- | --- |
| 早期手機處理器 | MT6580、MT6582、MT6592、MT6735、MT6737、MT6738、MT6739、MT6750、MT6752、MT6753、MT6795 |
| Helio A 系列 | A20、A22、A25 |
| Helio G 系列 | G25、G36、G37、G70、G80、G85、G88、G90、G90T、G95、G96 |
| Helio P 系列 | P10、P20、P22、P23、P25、P30、P35、P60、P65、P70、P90 |
| Helio X 系列 | X20 至 X27、X30 |
| 天璣（Dimensity）中階系列 | 700、720、800、800U、810、820、900、920、930、1080 |
| 平板電腦處理器 | MT8121、MT8127、MT8135、MT8151、MT8161、MT8163、MT8165、MT8166、MT8167、MT8168、MT8173、MT8175、MT8176、MT8183、MT8321、MT8382、MT8735、MT8765、MT8766、MT8768、MT8783、MT8786、MT8788 |

### Samsung Exynos

| 系列 | 型號 |
| --- | --- |
| 5 系列 | 5410 至 5433 |
| 7 系列 | 7420、7570、7580、7870、7872、7880、7884、7885、7904 |
| 8 系列 | 850、880、8890、8895 |
| 9 系列 | 980、9609、9610、9611、9810、9820、9825 |

### HiSilicon Kirin

| 系列 | 型號 |
| --- | --- |
| 6 系列 | 620、650、655、658、659 |
| 7 系列 | 710、710A |
| 8 系列 | 810、820、820E |
| 9 系列（2020 年或以前） | 910、920、925、930、935、950、955、960、970、980、990、990 5G、990E |

### Unisoc（展銳）

| 系列 | 型號 |
| --- | --- |
| SC 系列 | SC7731E、SC9832E、SC9850、SC9863A |
| Tiger 系列 | T310、T606、T610、T612、T615、T616、T618、T619、T620、T700、T710、T740、T760、T770 |

### 其他平板電腦處理器

| 廠商 | 型號 |
| --- | --- |
| Rockchip | RK3026、RK3066、RK3126、RK3128、RK3188、RK3228、RK3288、RK3326、RK3328、RK3368、RK3399、RK3562、RK3566、RK3568、PX30 |
| Allwinner | A13、A23、A33、A50、A64、A83T、A100、A133、A523 |
| Amlogic | S805、S905 全系列、S912、S922、A311D |

## 不會預設開啟的處理器

以下處理器效能足夠，不會因型號而預設開啟低效能模式。如有需要，仍可自行開啟。

| 廠商 | 型號 |
| --- | --- |
| Qualcomm Snapdragon | 865、888 及較新的旗艦型號；7 Gen 1 及較新的型號；8 Gen 系列 |
| MediaTek | Helio G99；天璣 1000、1100、1200、1300；天璣 7200；天璣 8000 及 9000 系列 |
| Samsung Exynos | 990、1280、1330、1380、2100、2200 |
| HiSilicon Kirin | 985、9000 系列 |
| Rockchip | RK3588 |
| Google | Tensor 系列 |

## 回報問題

如您的裝置運作不順暢卻未預設開啟低效能模式，或效能充足卻預設開啟，歡迎至 [Issues](https://github.com/HelloWorld233a/SOPHRON/issues) 回報裝置及處理器型號。

## English summary

Low-power mode reduces effects and turns off page animations, so that older and entry-level devices run smoothly.

On Android, it is on by default when any of these is true:

- Android is older than version 10.
- The processor is in one of the series listed above: chips released in 2019 or earlier, mid-range chips released in 2021 or earlier, and entry-level series of any year.
- The processor is not listed, but the device has 3 GB of memory or less, no core faster than 1.9 GHz, or four cores or fewer.

The lists show the main models of each series; other models that use the same chip are treated in the same way. This is only the starting value: you can change it in Settings at any time, and your choice is kept. The check runs on the device, and nothing is stored or sent.
