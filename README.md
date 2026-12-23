# 如今也慢 Slow, Still

> 從前慢，如今也慢。

有些話不敢當面說，用通訊軟體傳又太快。「如今也慢」是一個模擬書信流程的網站：在手繪的書桌上寫一封信，到櫃台選信封、貼郵票、蓋郵戳，投進郵筒；信依發車班次、上下班時間、週末、假日和天氣走上幾天；收信人收到通知信後，親手打開信封讀信。

[線上版](https://manxin.tail9a311c.ts.net) · [期末報告](docs/期末報告.pdf)

![首頁](assets/home.jpg)

## 寫信

用鍵盤、拼音鍵盤或手寫，字落在信紙的格線上。寫下的字不能刪改，也不能複製貼上，寫錯了只能劃掉，或謄一張新的。信紙、字型、墨水顏色都能換，還可以夾一張照片。

![書桌](assets/desk.jpg)

## 寄信

到櫃台選信封，裝信、填地址，貼郵票、蓋郵戳或壓火漆，再拖進郵筒。

![櫃台](assets/counter.jpg)

## 信在路上

寄出後得到一組虛擬單號，可以看路線圖和物流紀錄。送達時間依班次、上下班時間、週末、假日和天氣計算，送達後 48 小時沒人開信，會提醒寄件人。

![追蹤](assets/track.jpg)

## 收信與收藏

收信人不用登入，點通知信裡的連結就能開信。信、附件、郵票和火漆都收進抽屜，可以隨時重看。

![開信](assets/receive.jpg) ![抽屜](assets/drawer.jpg)

## 在本機跑

需要 Node 24，不用 Docker：

```bash
npm install
npm run dev:all:pglite   # 打開 http://localhost:5173
```

---

團隊：toolmenj（前端、後端）、plugin1（PM、QA、美術）。原始專案：[toolmenj/manxin](https://github.com/toolmenj/manxin)。木吉他音效：tonejs-instruments（University of Iowa），CC BY 3.0。
