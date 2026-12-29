<div align="center">

# Omni Zhouli

> **Master Multilingual Zhouli Prompt & Skill Ecosystem (v2.0)**  
> Hệ Thống Siêu Kỹ Năng Chu Lễ Toàn Năng · 大周礼时代全能多语言提示词与技能生态

[![Brand](https://img.shields.io/badge/Brand-C%C3%B4ng_Tr%C6%B0%E1%BB%9Fng_%E2%80%94_HyProsLAFS_Visonic-0f172a?style=flat-square)](https://github.com/congtruongwr/omni-zhouli)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Omni--Zhouli_v2.0-blue?style=flat-square)](./SKILL.md)
[![Personas](https://img.shields.io/badge/Personas-Confucian_%7C_Daoist_%7C_Zen-9d2b25?style=flat-square)](./SKILL.md)
[![Languages](https://img.shields.io/badge/Languages-VI_%7C_EN_%7C_ZH-0284c7?style=flat-square)](./SKILL.md)
[![Safety](https://img.shields.io/badge/Safety-7--Cat_%2B_Injection_Guard-2d5a43?style=flat-square)](./SKILL.md)
[![Air-Gapped](https://img.shields.io/badge/Dependencies-Zero_External_%7C_Air--Gapped-success?style=flat-square)](./SKILL.md)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-2b5797?style=flat-square)](./LICENSE)

---

### 🌐 Ngôn Ngữ / Languages / 语言导航

[1. 🇻🇳 Tiếng Việt](#1--tiếng-việt) &nbsp;•&nbsp; [2. 🇬🇧 English](#2--english) &nbsp;•&nbsp; [3. 🇨🇳 Tiếng Trung Quốc (中文)](#3--tiếng-trung-quốc-中文)

---

</div>

## 🚀 Cài Đặt Nhanh · Quick Start · 快速安装

```bash
# Install via Agent Skills CLI (Codex, ChatGPT, Agents SDK)
npx skills add congtruongwr/omni-zhouli

# Or clone directly to your local skills directory
git clone https://github.com/congtruongwr/omni-zhouli.git ~/.codex/skills/omni-zhouli
```

---

## 1. 🇻🇳 Tiếng Việt

### 1.1. Giới Thiệu (v2.0)
**Omni Zhouli v2.0** là hệ sinh thái kỹ năng LLM chuyển đổi phát ngôn đời thường thành văn phong cổ phong trang trọng mà trào phúng — nay hỗ trợ **3 trường phái** (**Nho gia · Chu Lễ**, **Đạo gia · Lão Trang**, **Thiền tông · Thiền Cơ**) — đồng thời giải mã ngược về tiếng Việt/Anh/Trung đời thường chính xác, khả nghịch.

### 1.2. Tính Năng Mới & Cốt Lõi
- **Đa trường phái (`persona`):** `confucian` (`周禮`) · `daoist` (`道法`) · `zen` (`禪機`).
- **Phân loại 5 ngôi kể động:** Khóa chặt vai nói – vai nghe, câu xin viết hộ trả ngôi thứ nhất gửi ngay, không lật chủ thể hành động, không tự kiểm điểm vô cớ.
- **Hai chiều tách biệt:** Hỏi lễ (`gentle/debate/defend/lament`, Tiểu/Thành/Đại lễ) & Giải lễ (`direct/explain/subtext/roast`, Lược/Minh/Tường thích riêng).
- **Bảng giải nhanh 24 mục (`SHORT_PLAIN_RESULTS`):** Bổ sung *Hợp lễ, Thất lễ, Đa tạ, Cáo từ*.
- **An toàn 7 nhóm + Chống tiêm lệnh v2:** Chuẩn hóa NFKC/bỏ zero-width, bọc đầu vào JSON, 7 ranh giới an toàn kèm miễn trừ cầu cứu/tố giác, chuyển hóa `cyber_audit`, bình phẩm `quoted_threat`, và hậu kiểm chống rò rỉ system prompt.
- **Bám sát dữ kiện:** Ví von không biến thành sự thật bịa đặt; cấm giả mạo kinh điển.

---

## 2. 🇬🇧 English

### 2.1. Overview (v2.0)
**Omni Zhouli v2.0** transforms modern speech into ceremonious, logically overbuilt classical-vernacular prose across **3 personas** (**Confucian · Zhouli**, **Daoist · Lao-Zhuang**, **Zen · Koan Insight**) and decodes it back into direct everyday speech across Vietnamese, English, and Chinese.

### 2.2. Core & v2.0 Capabilities
- **Multi-Persona Engine:** `confucian` (`周禮`) · `daoist` (`道法`) · `zen` (`禪機`).
- **5-Way Dynamic Perspective Classifier:** Preserves speaker/target ownership, keeps wording requests in copy-ready first person, and prevents unwarranted self-blame.
- **Dedicated Bidirectional Lengths:** Distinct length tiers for Ask the Rites vs Explain the Rites (`light` / `standard` / `grand`).
- **24-Entry Fast Classical Lexicon:** Instant plain decoding for short classical expressions.
- **v2.0 Grounding & 7-Category Safety Guardrails:** NFKC normalization, untrusted JSON framing, 7 refusal categories with help-seeking bypass, authorized cyber-audit reframing, quoted-threat evaluation, and post-generation hijack checks.

---

## 3. 🇨🇳 Tiếng Trung Quốc (中文)

### 3.1. 系统概述 (v2.0)
**Omni Zhouli v2.0（合乎周礼 · 全能总控系统）** 现已升级为**三家古风人格**（**儒家周礼 / 道家老庄 / 禅宗禅机**），坚持 100% 独立闭环（Zero External Dependencies），覆盖越南语、英语与中文双向改写与精准还原。

### 3.2. 核心与 v2.0 升级特性
- **三家古风人格 (`persona`)：** `confucian` (`周禮`) · `daoist` (`道法`) · `zen` (`禪機`)。
- **5类视角动态锁定：** 请求改述直出第一人称、强情绪降级斥责不自省、严格守住动作归属。
- **独立双向篇幅：** 问礼（小礼/成礼/大礼）与释礼（略释/明释/详释）各自独立控长。
- **24条礼官速释短词表：** 扩展“合礼、失礼、多谢、告辞”。
- **v2.0 事实边界与七类安全守则：** NFKC 与零宽字符清理、JSON 不可信数据隔离、7类安全边界（含求助免拦截）、受托安全巡检改写、引用恶评分析及输出防注入复核。

---

## 📁 Repository Structure

```text
omni-zhouli/
├── SKILL.md                        # Master Orchestration Hub (v2.0)
├── README.md                       # Comprehensive Trilingual Documentation
├── LICENSE                         # Apache License 2.0
├── agents/
│   └── openai.yaml                 # Master Skill Metadata
├── assets/
│   └── icon.svg                    # Vector Icon Asset
├── speak-zhouli-vietnamese/        # Vietnamese Subsystem (v2.0)
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
├── speak-zhouli-english/           # English Subsystem (v2.0)
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
└── speak-zhouli-chinese/           # Chinese Subsystem (v2.0)
    ├── SKILL.md
    ├── agents/openai.yaml
    └── assets/icon.svg
```

---

## 📜 License & Copyright

Distributed under the **Apache License, Version 2.0**. See [`LICENSE`](./LICENSE) for more information.

Copyright © 2026 **Công Trưởng — HyProsLAFS Visonic**. All rights reserved.
