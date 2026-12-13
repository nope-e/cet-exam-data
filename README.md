# cet-exam-data

> [!WARNING]
> **版权与使用声明（重要）**
> 本仓库仅用于数据结构化研究与个人非商业学习，**不附带任何开源许可证，不授予任何商业使用或二次分发授权**。所有 CET-4 / CET-6 原始试题文本与听力音频版权均归 **教育部教育考试院（NEEA）** 及原语料版权方所有。详情及侵权下架联系通道请参阅 [NOTICE.md](./NOTICE.md)。

## 仓库说明

本仓库存放 [yet-another-english-training-platform](https://github.com/nope-e/yet-another-english-training-platform) 配套的结构化四六级真题数据集与本地分段音频索引（作为代码仓的 `data/` 子模块引用）。

### 目录结构

```text
.
├── NOTICE.md               # 版权归属、使用限制与侵权下架说明
├── cet_exam_schema.json    # 真题 JSON Schema 定义
├── cet4_full_papers.json   # CET-4 结构化真题数据 (2015–2026)
├── cet6_full_papers.json   # CET-6 结构化真题数据 (2015–2026)
├── 001_init.sql            # 配套 PostgreSQL 初始化脚本参考
└── audio/                  # 本地听力音频文件 (.m4a)
    ├── cet4/
    └── cet6/
```

## License / 许可说明

**No License（All Rights Reserved by Original Rights Holders）**。请勿将本仓库内容用于任何商业用途或二次分发。若权利人认为存在侵权，请通过 [Issues](https://github.com/nope-e/cet-exam-data/issues) 联系下架。
