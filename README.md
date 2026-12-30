# 輔大校園安全教育 SPA v0.2（中英雙語）
FJU Campus Safety — independent educational prototype / 自主學習教材，非正式校方網站。

## 部署至 GitHub Pages（新專案）
1. 建議另開 GitHub repository，例如 `fju-campus-safety`，不要覆蓋既有國際情勢網站。
2. 將本資料夾內的 `index.html` 上傳到 repository 根目錄。README 是維護說明，可上傳但不是網站運作必需。
3. GitHub → Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 等待 GitHub Pages 顯示實際網址，開啟測試。網址依實際 repo 名稱而定，不預先宣稱已上線。
5. 須先經教師與校內權責單位確認，才對學生或正式電子看板使用。部署後可用實際網址製作 QR Code。未經校方同意不以校方名義正式發布。

## 功能
- 單一 HTML，無安裝、無後端、無外部程式、無登入/表單/追蹤；本頁不持久保存答案。
- 初始語言依瀏覽器語系判斷；全站中英切換。可在網址加 #en/home 或 #zh/home，直接分享指定語言入口；#en/help 為英文求助，#zh/display 為雙語看板。
- 六個大學生活核心模組：地震、宿舍與租屋、交通、防詐、人際界線、心理健康與同儕支持，含情境問題、解說、延伸思考及來源連結。
- 兩種閱讀入口（自學／求助）及雙語看板，手動切換、可選輪播每12秒、全螢幕（須瀏覽器支援）。
- 重要緊急電話常駐，中英文求救句可直接展示；提供國際學生中心、1990、多語服務資訊，並區分一般諮詢及緊急救援。
- 不含校徽、真實個案、教師私人信箱或未授權校內資訊。主機/外部網站仍可能有自己的紀錄與隱私政策。
- 教材內容為教學摘要（含 AI 輔助翻譯），非正式法律、醫療或校方指示。看板不含 QR 圖，需正式網址及分享核准後製作。

## 維護
所有主題與來源集中在 index.html 的 MODULES、CONTACTS、SOURCES。更新中英文時請同步核對，尤其電話、校內服務地址、學期主題、防災及反詐指引。每學期檢查來源及資源，再保留更新日期。
本版公開資料檢索日期：2026-12-30。英語目前為教學用譯文，尚未由校內國際學生中心/母語人士審校，不保證各校內窗口即時英文服務。其他語言日後依學生需求另行審譯。

## 2026-12-30 v0.2 教學與雙語內容複核
定位：大專校院的自主安全學習及友善校園宣導，不是幼兒或高中式規範背誦、不替代校方正式通報／訓練。從成人自主決策、權益、同儕支持、風險與求助四個面向進行增修。

| 主題 | 檢核重點及修正 | 原始資料 |
|---|---|---|
| 地震 | 保留趴下掩護穩住、停止後視需要疏散；補輪椅使用者保護方式與無障礙路線思考 | [消防署地震](https://www.nfa.gov.tw/eng/index.php?article_id=8963&code=list&flag=detail&ids=1371)、[行動不便人士](https://www.nfa.gov.tw/eng/index.php?act=article&article_id=8962&code=print&ids=1371) |
| 住宿 | 安全可通行才逃生、濃煙阻斷關門撥119、不躲浴室；增租屋契約及修繕責任的自主判斷 | [消防署](https://www.nfa.gov.tw/cht/index.php?article_id=20255&code=list&flag=detail&ids=1468)、[宿舍中心](https://dsc.fju.edu.tw/en/) |
| 交通 | 通勤壓力與風險、具有合格安全帽與駕照規範；事故先安全救護，後續由警方處理 | [Talent Taiwan 英文事故指引](https://talent.nat.gov.tw/en/life/what-to-do-after-a-traffic-accident-in-taiwan) |
| 防詐 | 加入打工契約／工作許可、代收轉帳及帳戶個資；避免將受騙等同犯罪或必然遣返 | [移民署防詐](https://www.immigration.gov.tw/5385/7229/7238/420589/)、[輔大工作許可](https://iscoie.fju.edu.tw/administration.jsp?labelID=5) |
| 人際界線 | 同意、性騷擾、性侵害、校園霸凌（含網路）、旁觀者支持及求助／正式程序的差別；不責難當事人 | [輔大生輔組](https://life.dsa.fju.edu.tw/administration.jsp?labelID=11)、[衛福部113](https://dep.mohw.gov.tw/DOPs/cp-1183-6499-105.html) |
| 心理健康 | 求助與同儕陪伴、即時危險與保密界線；1925心理支持，提醒同儕不是專業諮商人員 | [學輔中心](https://scc.fju.edu.tw/webPage/1125)、[衛福部1925](https://dep.mohw.gov.tw/domhAoh/cp-4906-54077-107.html) |

英語：使用簡明國際英語（如 Ambulance / Fire、Campus Safety Center、Mental health & peer support）；本地名詞首次保留中文及可辨識的校方英文名稱；避免艱深行政直譯。針對1990的各語言服務時段及113通譯資訊已補充；其餘窗口未保證即時英文服務。語言仍需國際學生中心／學生實際讀者及校內權責單位審查。

範圍：依[輔大學生活動安全13事項](https://www.fju.edu.tw/newsDetail.jsp?newsClassID=32&newsID=7910)，六單元為此次優先核心，並非完整覆蓋。後續可增藥物濫用／菸害、活動與戶外安全、網路賭博及資訊倫理、傳染病與健康等主題，再依每學期友善校園主題調整。

測試：Chrome 桌面 1363px，六單元中英切換、每題英文正誤回饋與切換中文後的答案、六個延伸思考、11張求助卡、22項來源連結渲染及看板手動切換已確認；未逐一實際撥打電話（避免占用緊急資源）、未確認各外部連結對所有網路皆可開啟、未在實體手機或正式校園電子看板測試；全螢幕在雲端瀏覽器未能確認啟用。待母語／國際學生使用測試及校方正式審核。
