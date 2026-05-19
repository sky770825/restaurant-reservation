# 小餐廳訂位管理系統 — 產品規格書

## 1. 產品定位

**名稱**：TableBook 小店訂位  
**口號**：「一個連結，座位不重複」  
**目標客群**：小型餐廳（10-30個座位）、週年纪念/節慶訂位需求  
**核心價值**：老闆分享訂位連結，顧客自己選時段，不會超收

---

## 2. MVP 功能

### 2.1 訂位頁（顧客視角）
- 看到餐廳名稱 / 當日座位圖
- 選擇日期（今日起可選14天內）
- 選擇時段（午餐/晚餐/宵夜）
- 選擇人數（1-10人）
- 填寫姓名 + 電話
- 確認訂位（QR Code 存至手機）

### 2.2 管理後台（老闆視角）
- 密碼登入
- 當週訂位一覽（行事曆視圖）
- 每日可預訂座位數設定（維護庫存）
- 手動新增 / 取消訂位
- 訂位狀態管理（確認/候補/取消）
- 取消率統計（哪個時段最容易取消）

### 2.3 訂位確認
- 填寫完即顯示「訂位成功」卡（包含姓名/日期/時段/人數）
- 同一瀏覽器可查詢自己的訂位（電話末四碼）

---

## 3. 資料模型

### Reservation
| 欄位 | 類型 |
|------|------|
| id | UUID |
| name | string |
| phone | string |
| date | YYYY-MM-DD |
| time_slot | enum（lunch/dinner/night） |
| guests | number（1-10） |
| status | enum（confirmed/cancelled/waitlist） |
| created_at | datetime |

### Settings
| 欄位 | 類型 |
|------|------|
| admin_password | bcrypt hash |
| restaurant_name | string |
| daily_capacity | object（date→{lunch: N, dinner: N, night: N}） |

**儲存**：localStorage（無後端，連結分享即是用)

---

## 4. 視覺方向
- 主色：#7C3AED（紫，代表精緻餐飲）
- 確認綠：#059669
- 取消紅：#DC2626
- 字體：Noto Sans TC
- 全響應式（手機預訂優先）
- 卡片式 + 行事曆格

---

## 5. 交付產出
- `/tmp/restaurant-reservation/tablebook.html`
- 部署至 GitHub Pages
