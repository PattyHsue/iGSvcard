# 📇 iGSvcard — Patricia Hsue 數位名片

> **新學智科技有限公司 iGrowth Solutions Co., Ltd.**  
> 精密量測解決方案 · Semiconductor Test & Measurement

---

## 🌐 Live Links

| 頁面 | 說明 | 連結 |
|------|------|------|
| 🏠 **Design Selector** | 選擇名片設計入口 | [menu.html](https://pattyhsue.github.io/iGSvcard/menu.html) |
| 📄 **Design A — Classic** | 經典金線版（Senior Marketing Manager） | [index.html](https://pattyhsue.github.io/iGSvcard/) |
| ✨ **Design C — Premium** | 流星鑽石動態版（Senior Marketing Manager） | [index_design_c.html](https://pattyhsue.github.io/iGSvcard/index_design_c.html) |
| 🌟 **Design C — PM Edition** | 流星鑽石動態版（Project Manager） | [index_design_c_pm.html](https://pattyhsue.github.io/iGSvcard/index_design_c_pm.html) |
| 🌟 **Design C — SPM Edition** | 流星鑽石動態版（資深專案經理 / AI 數位教育顧問） | [index_design_c_spm.html](https://pattyhsue.github.io/iGSvcard/index_design_c_spm.html) |
| 🌟 **Design C — SPM English Edition** | 流星鑽石動態版（Senior Project Manager / AI Digital Education Consultant） | [index_design_c_spm_en.html](https://pattyhsue.github.io/iGSvcard/index_design_c_spm_en.html) |
| 📥 **vCard File (SMM)** | 聯絡資料下載（Senior Marketing Manager） | [PatriciaHsue_iGrowth.vcf](https://pattyhsue.github.io/iGSvcard/PatriciaHsue_iGrowth.vcf) |
| 📥 **vCard File (PM)** | 聯絡資料下載（Project Manager） | [PatriciaHsue_PM.vcf](https://pattyhsue.github.io/iGSvcard/PatriciaHsue_PM.vcf) |
| 📥 **vCard File (SPM)** | 聯絡資料下載（資深專案經理 / AI 數位教育顧問） | [PatriciaHsue_SPM.vcf](https://pattyhsue.github.io/iGSvcard/PatriciaHsue_SPM.vcf) |
| 📥 **vCard File (SPM English)** | 聯絡資料下載（英文職稱） | [PatriciaHsue_SPM_EN.vcf](https://pattyhsue.github.io/iGSvcard/PatriciaHsue_SPM_EN.vcf) |

---

## 👤 Contact Information

| Field | Value |
|-------|-------|
| **Name** | Patricia Hsue 徐桂梅 |
| **Title** | Senior Marketing Manager / Project Manager |
| **Company** | 新學智科技有限公司 iGrowth Solutions Co., Ltd. |
| **Mobile** | +886-926-185-085 |
| **Email** | igrowth.gai@gmail.com |
| **Website** | https://www.igrowthgai.com/ |
| **Address** | 新竹市東區力行一路1號1樓(B5-8), Taiwan |
| **VAT No.** | 28115572 |

---

## 🎨 Design Overview

### Design A — Classic (`index.html`)
- 深藍底色 Navy background with gold gradient accents
- 英文姓名 → 中文姓名 → 職稱 → 金色漸層裝飾線
- Gold shimmer name animation
- QR Code + 儲存名片 button

### Design C — Premium (`index_design_c.html` / `index_design_c_pm.html`)
- 英文姓名 → 中文姓名 → 職稱 → 流星鑽石裝飾（提供 `Senior Marketing Manager` 與 `Project Manager` 雙版本）
- **🌠 Shooting Star Animation**: meteor flies left → right with tapered cone tail, micro-particle debris, and bow-shock flares
- **💎 Diamond Impact Flash**: `diamondImpact` keyframe synced to meteor arrival (42% @ 3.5s cycle)
- **Gradient ghost track**: faint orbital path beneath the meteor
- **Aerodynamic Redesign**: 1:2:4 golden ratio teardrop proportions, cubic-bezier physics, curved bow-shock arc, responsive mobile scaling

### 🏠 Menu Selector (`menu.html`)
- Dark navy starfield background with animated shooting stars
- Side-by-side preview thumbnails of all card designs & titles
- Feature tags + CTA buttons
- Fully responsive

---

## 📁 File Structure

```
igrowth_vcard/
├── menu.html                  # 🏠 Design selector landing page
├── index.html                 # 📄 Design A — Classic gold line (SMM)
├── index_design_c.html        # ✨ Design C — Shooting star + diamond (SMM)
├── index_design_c_pm.html     # 🌟 Design C — Shooting star + diamond (Project Manager)
├── index_design_c_spm.html    # 🌟 Design C — Shooting star + diamond (資深專案經理 / AI 數位教育顧問)
├── index_design_c_spm_en.html # 🌟 Design C — English title (Senior Project Manager / AI Digital Education Consultant)
├── PatriciaHsue_iGrowth.vcf   # 📥 vCard contact file (SMM)
├── PatriciaHsue_PM.vcf        # 📥 vCard contact file (Project Manager)
├── PatriciaHsue_SPM.vcf       # 📥 vCard contact file (資深專案經理 / AI 數位教育顧問)
├── PatriciaHsue_SPM_EN.vcf    # 📥 vCard contact file (English title)
└── igs_logo.jpg               # Company logo
```

---

## 🛠 Tech Stack

- Pure **HTML5 + Vanilla CSS + SVG**
- Google Fonts: `Playfair Display` + `Inter`
- SVG animations: `@keyframes`, `feGaussianBlur`, radial/linear gradients
- QR Code: Inline Vector SVG / [goqr.me API](https://api.qrserver.com)
- No frameworks, no dependencies

---

## 📅 Changelog

| Date | Update |
|------|--------|
| 2026-11-12 | Add `index_design_c_pm.html` & `PatriciaHsue_PM.vcf` (Project Manager edition) and update `menu.html` selector |
| 2026-12-15 | Add `index_design_c_spm.html` & `PatriciaHsue_SPM.vcf` (資深專案經理 / AI 數位教育顧問 edition) and update `menu.html` selector (4 designs) |
| 2026-12-15 | Add `index_design_c_spm_en.html` & `PatriciaHsue_SPM_EN.vcf` (English title edition), menu now offers 5 designs |
| 2026-06-06 | Design C: Optimal aerodynamic teardrop ratio redesign (1:2:4 scaling) |
| 2026-06-06 | Clean up repository: delete draft files (design_a, design_b, proposals) |
| 2026-06-06 | Design A: Swap title and gold line order for design consistency |
| 2026-06-06 | Add `menu.html` design selector page |
| 2026-06-06 | Add `index_design_c.html` — Shooting Star + Diamond (10-round hardened) |
| 2026-06-06 | Update VCF: `TITLE` → Senior Marketing Manager, add `EMAIL` field |
| 2026-06-06 | Initial release — `index.html` Classic Design A |

---

*Precision · Intelligence · Growth*  
*© 2026 新學智科技有限公司 iGrowth Solutions Co., Ltd.*
