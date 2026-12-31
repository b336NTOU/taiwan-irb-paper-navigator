# 研究倫理（IRB／REC）與論文投稿導航工具
# Taiwan IRB / REC & Paper Submission Navigator

**線上直接使用（Live Tool）：** https://irb.naihsuan.org

一個為臺灣大學生、研究生、指導教授與跨校研究團隊打造的**純前端、零上傳、開源免費**互動式導航工具（支援 **繁體中文／English** 即時切換），協助研究者在開案前與論文投稿前，快速釐清研究倫理（IRB／REC）送審途徑、跨團隊掛名（CRediT）規範與投稿前合規檢核。

A free, zero-server, bilingual (**Traditional Chinese / English**) interactive navigator helping students, advisors, and cross-university research teams in Taiwan handle **IRB / REC ethics routing**, **CRediT authorship & cross-lab communication**, and **end-to-end paper submission checks**.

---

## 核心功能 Features

1. **互動式 IRB／REC 送審決策樹（Interactive IRB / REC Decision Tree）**
   - 依循臺灣《人體研究法》與衛福部《得免倫理審查委員會審查之人體研究案件範圍》（衛署醫字第 1010265075 號）整理。
   - 涵蓋前瞻性研究 vs. 現存／次級資料、醫院 IRB vs. 大學 REC（北／中／南區聯盟）、易受傷害族群檢核（含原住民研究《原基法》第 21 條提醒）、免審／簡易審查／一般審查／變更申請判斷，以及預估時程與參考費用。
2. **跨實驗室貢獻者與 CRediT 掛名判斷器（Cross-Lab CRediT Classifier）**
   - 區分「經費補助計畫（國科會）」、「研究倫理審查（REC／IRB）」與「論文作者群」三層權責。
   - 依 CRediT 標準自動建議「共同作者 vs. 致謝欄」，並即時提醒跨領域溝通地雷，附一鍵複製的「防誤會註記」。
3. **投稿前五關檢核表（5-Gate Submission Checklist）**
   - 從第 0 關（資料蒐集前）到第 4 關（正式投稿與後續持續審查提醒），支援多研究計畫管理與本機自動儲存（`localStorage`）。
4. **列印／存成 PDF 與 Markdown 匯出（Print to PDF & Markdown Export）**
   - 一鍵匯出 Markdown 摘要（貼入 Obsidian、Notion 或 Email），或直接列印／存成 PDF（附指導教授確認簽署欄）。
5. **臺灣規範速查與研究生 FAQ（Taiwan Rules & Student FAQ）**
   - 整理學生最常踩的 4 大迷思與官方網站連結（臺灣學術倫理教育資源中心、NTU-REC、NTNU-REC、NCKU-REC、CRediT）。

---

## 隱私與離線使用 Privacy & Offline Use

- **100% 純本機運算：** 單一 `index.html` 檔案，零後端伺服器、零第三方追蹤、所有輸入與勾選進度僅儲存於你的瀏覽器 `localStorage`，絕不上傳任何研究資訊。
- **離線使用：** 直接下載 `index.html` 雙擊即可於任何瀏覽器離線開啟。

---

## 授權與貢獻 License & Contributions

- **License:** [MIT License](./LICENSE) — 歡迎各校系所、實驗室與課程自由轉載、改編或部署。
- **回饋與勘誤：** 若各校 REC／IRB 最新收費標準、聯盟成員名單或表單連結有更新，歡迎直接開 [Issue](https://github.com/b336NTOU/taiwan-irb-paper-navigator/issues) 或提交 Pull Request！
- **Disclaimer:** 本工具僅供學術研究規劃參考，實際審查類別認定、法規適用與收費標準請以各審查委員會（REC／IRB）最新官方公告為準。
