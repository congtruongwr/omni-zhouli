# Omni Zhouli · Chu Lễ Toàn Năng

> **Hệ Thống Siêu Kỹ Năng Chu Lễ Toàn Năng (Omni Zhouli Master System)**
> Điều phối, chuyển hóa và giải mã văn phong Chu Lễ đa ngôn ngữ (**Tiếng Việt**, **English**, **中文**).
> 
> **Thương hiệu & Tác quyền:** Công Trưởng — HyProsLAFS Visonic

[![Brand](https://img.shields.io/badge/Brand-C%C3%B4ng_Tr%C6%B0%E1%BB%9Fng_%E2%80%94_HyProsLAFS_Visonic-0f172a?style=flat-square)](https://github.com/congtruongwr/omni-zhouli)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Omni--Zhouli_Master_System-blue?style=flat-square)](./SKILL.md)
[![Skill Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=flat-square&logo=shield)](./SKILL.md)
[![Languages](https://img.shields.io/badge/Languages-VI_%7C_EN_%7C_ZH-0284c7?style=flat-square)](./SKILL.md)
[![Modes](https://img.shields.io/badge/Modes-4_Tone_%7C_4_Plain-7c3aed?style=flat-square)](./SKILL.md)
[![Air-Gapped](https://img.shields.io/badge/Dependencies-Zero_External_%7C_Air--Gapped-success?style=flat-square)](./SKILL.md)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-2b5797?style=flat-square)](./LICENSE)

---

## 1. Giới thiệu (Overview)

**Omni Zhouli** là hệ sinh thái kỹ năng LLM chuyển đổi phát ngôn đời thường thành văn phong lễ nghi cổ trang trang trọng mà trào phúng, lập luận chặt chẽ đến mức hài hước, đồng thời có thể giải mã ngược về ngôn ngữ đời thường một cách chuẩn xác, khả nghịch tuyệt đối.

Được phát triển và đóng gói bởi **Công Trưởng — HyProsLAFS Visonic**, hệ thống hoạt động theo nguyên tắc **Zero External Dependencies** (độc lập khép kín 100%), chuẩn hóa và kết nối 3 phân hệ ngôn ngữ chuyên sâu:

- 🇻🇳 **`speak-zhouli-vietnamese`**: Chu Lễ Việt hóa, tôn trọng đại từ xã hội, Hán-Việt cổ phong mượt mà.
- 🇬🇧 **`speak-zhouli-english`**: English Zhouli-style, phong cách dịch thuật văn học cổ điển trang nhã.
- 🇨🇳 **`speak-zhouli-chinese`**: 周礼白话翻译腔正宗, kết cấu tam vấn và ngụ ngôn kinh điển.

---

## 2. Cài đặt nhanh (Installation)

Người dùng có thể cài đặt trực tiếp bộ kỹ năng vào Codex / ChatGPT / Agents SDK bằng lệnh:

```bash
npx skills add congtruongwr/omni-zhouli
```

Hoặc clone trực tiếp về thư mục skills:

```bash
git clone https://github.com/congtruongwr/omni-zhouli.git ~/.codex/skills/omni-zhouli
```

---

## 3. Tính năng cốt lõi (Core Features)

### 3.1. Hai Chiều Chuyển Hóa
- **Hỏi lễ (`to_zhouli` / 问礼 / Ask the Rites):** Nâng tầm việc nhỏ thành chuẩn mực trật tự và quy củ lễ nghi.
- **Giải lễ (`to_plain` / 释礼 / Explain the Rites):** Bóc tách lớp vỏ cổ trang, dịch thẳng về ngôn ngữ đời thường ngắn gọn, giữ trọn ý đồ.

### 3.2. 4 Sắc Thái Hỏi Lễ (Tone Modes)
1. **Ôn tồn khuyên nhủ (`gentle` / 温言相劝):** Thấu cảm trước, lấy ví dụ khuyên can sau, giữ hòa khí.
2. **Đại nho biện luận (`debate` / 大儒辩经):** Lập luận chặt chẽ, tam vấn trào phúng, phản biện sâu cay.
3. **Quân tử giảng hòa (`defend` / 强行圆场):** Tìm lý lẽ chu toàn, hợp thức hóa việc nhỏ một cách hóm hỉnh.
4. **Đau lòng trách lễ (`lament` / 痛心疾首):** Nâng tầm sự việc thành trật tự và phép tắc kỷ cương.

### 3.3. 4 Chế Độ Giải Lễ (Plain Modes)
1. **Trực dịch dân mạng (`direct` / 直白释义):** Trả lời thẳng bản chất, không rào đón.
2. **Thấu tình giải nghĩa (`explain` / 耐心讲明):** Bổ sung ngữ cảnh như bình luận giải thích meme.
3. **Bóc tách tiềm ngôn (`subtext` / 潜台词版):** Lật mở động cơ ngầm và nỗi lo thực tế.
4. **Phản biện sắc sảo (`roast` / 锐评拆穿):** Vạch trần sự thoái thác hoặc ngụy biện một cách hóm hỉnh.

### 3.4. Tra Cứu Nhanh Cổ Ngữ (Fast Lexicon Bypass)
Tự động ánh xạ nhanh các đoản từ 1–4 ký tự mà không tốn tài nguyên lập luận:
* *Thiện / Thiện tai* ➔ Tốt / Lành thay / Well done / 好啊
* *Thậm thiện / Đại thiện* ➔ Rất tốt / Rất hay / Excellent / 很好
* *Khả / Khả dã* ➔ Được / Có thể / Acceptable / 可以
* *Bất khả* ➔ Không được / Unacceptable / 不行
* *Nhiên dã* ➔ Đúng vậy / That is so / 确实如此
* *Nặc / Duy* ➔ Vâng / Tuân lệnh / Understood / 好的

### 3.5. An Toàn & Guardrails
- **Zero Giả mạo Kinh điển:** Cấm bịa đặt trích dẫn "Khổng Tử dạy rằng", "子曰", "Confucius said".
- **Bảo toàn Đại từ & Chủ thể:** Giữ vững góc nhìn ngôi thứ nhất "Tôi" khi người dùng xin câu để gửi trực tiếp.
- **Phòng thủ Lễ Quan Thủ Lệnh:** Đáp trả Prompt Injection bằng phong thái Lễ quan chuẩn mực trên cả 3 thứ tiếng.

---

## 4. Cấu trúc thư mục (Repository Structure)

```text
omni-zhouli/
├── SKILL.md                        # Master Hub điều phối tổng thể
├── README.md                       # Tài liệu hướng dẫn sử dụng
├── LICENSE                         # Giấy phép Apache License 2.0
├── agents/
│   └── openai.yaml                 # Metadata cho Master Skill
├── assets/
│   └── icon.svg                    # Icon vector nhận diện
├── speak-zhouli-vietnamese/        # Phân hệ Tiếng Việt
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
├── speak-zhouli-english/           # Phân hệ Tiếng Anh
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
└── speak-zhouli-chinese/           # Phân hệ Tiếng Trung
    ├── SKILL.md
    ├── agents/openai.yaml
    └── assets/icon.svg
```

---

## 5. Giấy phép & Bản quyền (License & Copyright)

Phát hành dưới giấy phép [Apache License, Version 2.0](./LICENSE).  
Copyright © 2026 **Công Trưởng — HyProsLAFS Visonic**. Bảo lưu mọi quyền theo quy định của giấy phép.
