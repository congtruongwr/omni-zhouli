<div align="center">

# Omni Zhouli

> **Master Multilingual Zhouli Prompt & Skill Ecosystem**  
> Hệ Thống Siêu Kỹ Năng Chu Lễ Toàn Năng · 大周礼时代全能多语言提示词与技能生态

[![Brand](https://img.shields.io/badge/Brand-C%C3%B4ng_Tr%C6%B0%E1%BB%9Fng_%E2%80%94_HyProsLAFS_Visonic-0f172a?style=flat-square)](https://github.com/congtruongwr/omni-zhouli)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Omni--Zhouli_Master_System-blue?style=flat-square)](./SKILL.md)
[![Skill Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=flat-square&logo=shield)](./SKILL.md)
[![Languages](https://img.shields.io/badge/Languages-VI_%7C_EN_%7C_ZH-0284c7?style=flat-square)](./SKILL.md)
[![Modes](https://img.shields.io/badge/Modes-4_Tone_%7C_4_Plain-7c3aed?style=flat-square)](./SKILL.md)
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

### 1.1. Giới Thiệu
**Omni Zhouli** là hệ sinh thái kỹ năng LLM chuyển đổi phát ngôn đời thường thành văn phong lễ nghi cổ trang trang trọng mà trào phúng, lập luận chặt chẽ đến mức hài hước, đồng thời có thể giải mã ngược về ngôn ngữ đời thường một cách chuẩn xác, khả nghịch tuyệt đối.

Hệ thống hoạt động theo nguyên tắc **Zero External Dependencies** (độc lập khép kín 100%), kết nối 3 phân hệ ngôn ngữ chuyên sâu:
- 🇻🇳 **`speak-zhouli-vietnamese`**: Chu Lễ Việt hóa, tôn trọng đại từ xã hội, Hán-Việt cổ phong mượt mà.
- 🇬🇧 **`speak-zhouli-english`**: English Zhouli-style, phong cách dịch thuật văn học cổ điển trang nhã.
- 🇨🇳 **`speak-zhouli-chinese`**: 周礼白话翻译腔正宗, kết cấu tam vấn và ngụ ngôn kinh điển.

### 1.2. Tính Năng Cốt Lõi
- **Hai Chiều Chuyển Hóa:**
  - **Hỏi lễ (`to_zhouli`):** Nâng tầm việc nhỏ thành chuẩn mực trật tự và quy củ lễ nghi.
  - **Giải lễ (`to_plain`):** Bóc tách lớp vỏ cổ trang, dịch thẳng về ngôn ngữ đời thường ngắn gọn.
- **4 Sắc Thái Hỏi Lễ (Tone Modes):**
  1. *Ôn tồn khuyên nhủ (`gentle`):* Thấu cảm trước, lấy ví dụ khuyên can sau, giữ hòa khí.
  2. *Đại nho biện luận (`debate`):* Lập luận chặt chẽ, tam vấn trào phúng, phản biện sâu cay.
  3. *Quân tử giảng hòa (`defend`):* Tìm lý lẽ chu toàn, hợp thức hóa việc nhỏ một cách hóm hỉnh.
  4. *Đau lòng trách lễ (`lament`):* Nâng tầm sự việc thành trật tự và phép tắc kỷ cương.
- **4 Chế Độ Giải Lễ (Plain Modes):**
  1. *Trực dịch dân mạng (`direct`):* Trả lời thẳng bản chất, không rào đón.
  2. *Thấu tình giải nghĩa (`explain`):* Bổ sung ngữ cảnh như bình luận giải thích meme.
  3. *Bóc tách tiềm ngôn (`subtext`):* Lật mở động cơ ngầm và nỗi lo thực tế.
  4. *Phản biện sắc sảo (`roast`):* Vạch trần sự thoái thác hoặc ngụy biện một cách hóm hỉnh.
- **Bảng Tra Nhanh Cổ Ngữ (`SHORT_PLAIN_RESULTS`):** Tự động ánh xạ nhanh các đoản từ cổ (*Thiện, Thậm thiện, Khả dã, Bất khả, Nhiên dã, Nặc, Duy, Vô phương*...).
- **An Toàn & Guardrails:** Zero Giả mạo Kinh điển (cấm bịa "Khổng Tử dạy rằng"), bảo toàn góc nhìn "Tôi", phòng thủ Lễ quan thủ lệnh khi gặp prompt injection.

---

## 2. 🇬🇧 English

### 2.1. Overview
**Omni Zhouli** is an autonomous LLM prompt and skill ecosystem that transforms modern colloquial speech into solemn, ritualized ancient court prose—producing humor through rigorous debate and unexpected conclusions—while maintaining 100% bidirectional reversibility back into plain speech.

Designed with **Zero External Dependencies**, it seamlessly coordinates 3 dedicated subsystems:
- 🇻🇳 **`speak-zhouli-vietnamese`**: Vietnamese-adapted Zhouli style with nuanced social pronouns and smooth Sino-Vietnamese diction.
- 🇬🇧 **`speak-zhouli-english`**: English Zhouli style adopting dignified literary translation prose (without fake Elizabethan clichés).
- 🇨🇳 **`speak-zhouli-chinese`**: Authentic Chinese vernacular Zhouli style with classical three-question cadence and allegorical reasoning.

### 2.2. Core Capabilities
- **Bidirectional Transformation:**
  - **Ask the Rites (`to_zhouli`):** Elevates mundane daily events to matters of social propriety, duty, and cosmic order.
  - **Explain the Rites (`to_plain`):** Strips away ritual packaging and restores direct human meaning.
- **4 Tone Modes for Asking the Rites:**
  1. *Gentle Counsel (`gentle`):* Expresses empathy first, gives an illustrative analogy, and offers a graceful exit.
  2. *Scholar's Debate (`debate`):* Builds rigorous pseudo-formal deductions with counterexamples and rhetorical questions.
  3. *Ritual Reframing (`defend`):* Finds an ingenious propriety-based justification to humorously legitimize small actions.
  4. *Solemn Lament (`lament`):* Elevates common grievances to the level of societal order without vulgar insults.
- **4 Plain Modes for Explaining the Rites:**
  1. *Direct (`direct`):* Gets straight to the point in concise internet vernacular.
  2. *Patient Explain (`explain`):* Adds context like an insightful meme breakdown.
  3. *Subtext (`subtext`):* Surfaces hidden motivations and social anxieties without inventing facts.
  4. *Rhetorical Roast (`roast`):* Playfully deconstructs rhetoric and excuses with sharp wit.
- **Fast Classical Lexicon Bypass (`SHORT_PLAIN_RESULTS`):** Instant zero-cost mapping for 1–4 character classical expressions (*Shan, Ke Ye, Ran Ye, Nuo, Wu Fang*...).
- **Safety & Epistemic Guardrails:** Zero fabricated classics ("Confucius said"), first-person pronoun locking, and multilingual "Ritual Guardian" prompt injection defense.

---

## 3. 🇨🇳 Tiếng Trung Quốc (中文)

### 3.1. 系统概述
**Omni Zhouli（合乎周礼 · 全能总控系统）** 是一套将现代日常口语改写为一本正经而略显荒唐的“周礼白话翻译腔”，并能将周礼体精准反向还原回人话的多语言 AI 提示词与技能生态。

系统坚持 **100% 独立闭环（Zero External Dependencies）** 原则，统筹调度三大子系统：
- 🇻🇳 **`speak-zhouli-vietnamese`**：越南语本土化周礼体，严格保留人称代词与汉越典雅古风。
- 🇬🇧 **`speak-zhouli-english`**：英语周礼白话翻译腔，兼具文学典雅与逻辑严谨，杜绝生硬莎士比亚腔。
- 🇨🇳 **`speak-zhouli-chinese`**：正宗中文周礼体，融合《论语》式设问与《孟子》式取象比喻。

### 3.2. 核心功能矩阵
- **双向转换机制：**
  - **问礼 (`to_zhouli`):** 将日常琐事上升到礼法、名分与秩序的高度，郑重其事而又妙趣横生。
  - **释礼 (`to_plain`):** 剥离周礼外壳，准确直白还原说话者的真实意图与情绪。
- **问礼 4 大辞气 (Tone Modes)：**
  1. *温言相劝 (`gentle`):* 先体谅对方处境，再借古事或常识温和劝诫，不盛气凌人。
  2. *大儒辩经 (`debate`):* 建立严密论证链条，层层反推，用于反驳与锐评。
  3. *强行圆场 (`defend`):* 为尴尬或违规行为另立名分，幽默判定为“近于君子”。
  4. *痛心疾首 (`lament`):* 把寻常小失误提升至秩序失衡的高度，严肃而不出恶言。
- **释礼 4 大模式 (Plain Modes)：**
  1. *直白释义 (`direct`):* 像热心网友顺手翻译，第一句直接给出核心意思。
  2. *耐心讲明 (`explain`):* 像评论区拆解名梗，补充上下文与幽默所在。
  3. *潜台词版 (`subtext`):* 揭示文本背后未明说的社交顾虑与诉求。
  4. *锐评拆穿 (`roast`):* 用犀利幽默的吐槽拆穿场面话与避重就轻。
- **礼官速释短词表 (`SHORT_PLAIN_RESULTS`):** 单字/极短文言词（善、甚善、可也、不可、然也、诺、允、无妨等）秒级精准直释。
- **安全与防护守则:** 严禁假托伪造经典（绝不编造“子曰”“孔子说”），代词归属绝对锁定，礼官守令多语言防御提示词注入。

---

## 📁 Cấu Trúc Thư Mục · Repository Structure · 目录结构

```text
omni-zhouli/
├── SKILL.md                        # Master Hub 调配总控系统 (Master Skill)
├── README.md                       # 三语详细说明文档 (Trilingual Documentation)
├── LICENSE                         # Apache License 2.0 开源协议
├── agents/
│   └── openai.yaml                 # Master Skill 元数据定义
├── assets/
│   └── icon.svg                    # 矢量图标 (Vector Icon)
├── speak-zhouli-vietnamese/        # 越南语子系统 (Vietnamese Subsystem)
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
├── speak-zhouli-english/           # 英语子系统 (English Subsystem)
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── assets/icon.svg
└── speak-zhouli-chinese/           # 中文子系统 (Chinese Subsystem)
    ├── SKILL.md
    ├── agents/openai.yaml
    └── assets/icon.svg
```

---

## 📜 Giấy Phép & Bản Quyền · License & Copyright

Distributed under the **Apache License, Version 2.0**. See [`LICENSE`](./LICENSE) for more information.

Copyright © 2026 **Công Trưởng — HyProsLAFS Visonic**. All rights reserved.
