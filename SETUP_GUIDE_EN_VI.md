# Installation & Setup Guide — SieuBui Quant MT5 Expert Advisors (EN / VI)

---

## ENGLISH — Quick Installation (3 Steps)

1. **Copy the EA file:**
   - Open MetaTrader 5 → click **File → Open Data Folder** → open `MQL5\Experts\`.
   - Paste the `.ex5` file into `MQL5\Experts\`.
   - *(Optional)* Paste the `.set` preset file into `MQL5\Profiles\Tester\` or any folder you prefer.
2. **Refresh & Attach to Chart:**
   - In MT5 **Navigator** panel → right-click **Expert Advisors** → click **Refresh**.
   - Open a **`XAUUSD` chart** and switch timeframe to **`M5`**.
   - Drag the EA onto the chart → open the **Inputs** tab → click **Load** to load the `.set` preset (or keep the built-in Champion defaults).
3. **Enable Algo Trading:**
   - Check **"Allow Algo Trading"** in the EA's **Common** tab.
   - Click the **"Algo Trading"** button on the top MT5 toolbar (green play icon).
   - Verify the chart top-left shows: `Licensed to #<YourAccount> | SieuBui Quant`.

### Recommended Settings by EA
- **`XAUUSD_M5_PropFirm_Pro.ex5` (FTMO / The5ers):** Load `PF3_B3_ATR_H1Trend.set` | Risk `0.50%` (Funded/Phase 2) or `0.75%` (Phase 1) | Daily Loss Guard `2.0%`.
- **`XAUUSD_M5_SmartCentGrid.ex5` (Cent Account `$100–$200` = `10,000–20,000` USC):** Load `CG8_CentGrid_Champion.set` (Ultra-Safe `PF 2.79`) or `CG9_CentMaxROI_100ms.set` (`0.06` lot on `20,000` Cent).
- **`XAUUSD_M5_HedgeStop_Lab.ex5` (Cent Account `$100–$200`):** Load `HS4_ZoneRecovery_Stop.set` (`0.02–0.06` lot, Zone `$10`, Recovery `1.6x`, Hard Stop `35%`).

---

## TIẾNG VIỆT — Hướng Dẫn Cài Đặt Nhanh (3 Bước)

1. **Chép file Bot vào MT5:**
   - Mở MetaTrader 5 → chọn **File → Open Data Folder** → vào thư mục `MQL5\Experts\`.
   - Dán file `.ex5` vào thư mục này.
2. **Gắn Bot lên biểu đồ Vàng (`XAUUSD M5`):**
   - Trong khung **Navigator** bên trái → chuột phải vào **Expert Advisors** → chọn **Refresh**.
   - Mở biểu đồ **`XAUUSD`**, chuyển sang khung thời gian **`M5`**.
   - Kéo thả Bot vào biểu đồ → qua tab **Inputs** → bấm **Load** chọn file `.set` đi kèm (hoặc giữ nguyên thông số mặc định chuẩn Champion).
3. **Bật chạy tự động:**
   - Tick chọn **"Allow Algo Trading"** ở tab **Common**.
   - Bấm nút **Algo Trading** trên thanh công cụ trên cùng của MT5 cho chuyển sang màu xanh.
   - Kiểm tra góc trên bên trái biểu đồ hiện dòng `Licensed to #<Số tài khoản> | BUI NGOC SIEU | SieuBui Quant` là Bot đã hoạt động chuẩn!

### Lưu ý an toàn
- Luôn chạy thử **Demo / Free Trial tối thiểu 1–2 tuần** trước khi chạy tiền thật.
- Nên cài đặt trên **VPS chạy 24/5** để tránh mất điện/rớt mạng khi đang giữ lệnh.
- Hỗ trợ kỹ thuật & cấp lại bản quyền: `buingocsieu1997@gmail.com`
