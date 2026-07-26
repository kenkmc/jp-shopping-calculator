# **🛍️ 港日購物比價助手 (HK-JP Price Comparison Calculator)**

專為香港旅客赴日旅遊購物設計的**純靜態線上比價計算器**。支援日圓 (JPY) 與港幣 (HKD) 實時匯率自動更新、日本消費稅退稅 (Tax-Free) 計算、店家優惠券 (Bic Camera / Don Quijote 等)、香港折扣切換（金額/折價 %）以及歷史紀錄儲存。

## **✨ 主要特色 (Features)**

* 💱 **實時匯率更新**：自動連線免費外匯 API 獲取最新的 JPY 兌 HKD 匯率，亦支援手動調整匯率。  
* 🇯🇵 **日本售價精算**：  
  * 支持**含稅 (税込)** 與 **未稅 (税抜)** 標價切換。  
  * 支援 10% (一般商品) 與 8% (食品/飲料) 日本消費稅率。  
  * 支援**外國遊客免稅 (Tax-Free)** 勾選計算。  
  * **額外店家優惠券**：提供 3%、5%、7%、10% 快速設定按鈕，並允許使用者自訂任意 % 折扣。  
* 🇭🇰 **香港售價比較**：  
  * 支援輸入香港市價/專櫃價。  
  * 可自由切換**固定折扣金額 (HK$)** 或 **折扣百分比 (%)** 兩種計算模式。  
* 📊 **智慧比價結果**：  
  * 自動計算並提示於日本購買可**節省多少港幣**與**折扣幅度百分比**。  
  * 明確指出「日本買較划算」或「香港買較划算」。  
* 💾 **比價歷史紀錄**：  
  * 可隨時儲存比價結果，資料會安全保存在瀏覽器的 LocalStorage 中，離線或刷新頁面也不會丟失。  
* 📱 **手機體驗優化**：  
  * 基於 Tailwind CSS 構建，具備靈敏的響應式設計 (Responsive Design)，適合在遊日購物現場隨手使用。

## **🛠️ 技術棧 (Tech Stack)**

* **前端框架/語言**：HTML5, JavaScript (ES6+)  
* **UI 樣式**：[Tailwind CSS](https://tailwindcss.com/) (CDN)  
* **圖標庫**：[Font Awesome 6](https://fontawesome.com/)  
* **數據來源**：[Open Exchange Rates API](https://open.er-api.com/) (實時外匯數據)  
* **資料儲存**：Browser LocalStorage

## **🚀 快速開始與部署 (Quick Start & Deployment)**

本專案為**純前端靜態頁面**，完全無須架設後端伺服器服務或安裝 Node.js。

### **1\. 本地開啟 (Local Run)**

1. 下載專案原始碼：  
   git clone https://github.com/YOUR\_USERNAME/YOUR\_REPOSITORY\_NAME.git

2. 直接雙擊開啟 index.html 檔案，即可在任何瀏覽器中運作。

### **2\. 部署至 GitHub Pages (Deploy to GitHub Pages)**

1. 將本專案（包含 index.html 與 README.md）提交並推送到你的 GitHub 儲存庫。  
2. 前往儲存庫頁面，點選 **Settings** \-\> **Pages**。  
3. 在 **Branch** 選項中選擇 main (或 master) 分支與 / (root) 資料夾。  
4. 點擊 **Save**。  
5. 等待 1\~2 分鐘後，即可透過 GitHub 提供之網址開啟靜態網頁！

## **📱 介面預覽 (Preview)**

| 主畫面與實時匯率 | 比價結果與紀錄 |
| :---- | :---- |
| *(可以放上你的手機截圖或電腦截圖)* | *(可以放上歷史紀錄清單截圖)* |

## **📄 授權條款 (License)**

本專案採用 [MIT License](http://docs.google.com/LICENSE) 授權，歡迎自由修改、分發及商業使用。