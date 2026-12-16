<div align="center">
  <img src="assets/logo-icon.png" alt="谛听云 Logo" width="120" />
  <h1>谛听云 DiTingYun</h1>
  <p><strong>在本地为团队搭建一个私有化 AI 音视频知识库</strong></p>
  <p>
    上传会议录屏、培训视频、客户访谈 — AI 自动转写、清洗纠错、建立语义索引。<br />
    没有黑盒，没有暗桩，所有数据留在你自己的服务器上。
  </p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL_v3-blue.svg" alt="License: AGPL v3" /></a>
    <img src="https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go&logoColor=white" alt="Go" />
    <img src="https://img.shields.io/badge/Docker-一键部署-2496ED?logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/github/stars/DiTingAI/ditingyun?style=social" alt="GitHub stars" />
  </p>

  <img src="assets/demo.gif" alt="谛听云演示：上传音视频 → AI 转写 → 语义检索 → 知识问答" width="800" />

  <p>
    <a href="https://video2text.cn/?from=github&c=20261216-github-ditingyun">官网</a> ·
    <a href="https://video2text.cn/about/?from=github&c=20261216-github-ditingyun">产品介绍</a> ·
    <a href="https://video2text.cn/workspace?from=github&c=20261216-github-ditingyun">云端托管版</a> ·
    <a href="docs/architecture.md">架构文档</a> ·
    <a href="https://github.com/DiTingAI/ditingyun/issues">问题反馈</a>
  </p>
</div>

---

> ✅ **v0.1.0 MVP 已发布** — 上传→转写→清洗→检索→问答全链路跑通。欢迎 Star 关注后续迭代，也欢迎在 Issue 区参与设计讨论。

> 🏢 **团队 / 机构客户**
> 需要批量处理存量材料、纪要**可检索可溯源**、私有化交付与内部系统对接？
> 本仓库是完全开源的数据内核，欢迎在 Issue 区讨论部署与定制需求 ——
> [了解谛听云](https://video2text.cn/about/?from=github&c=20261216-github-ditingyun) · [问题反馈](https://github.com/DiTingAI/ditingyun/issues)

## ✨ 特性

- **🎙️ 音视频转写** — 接入 Whisper（云端 API 或本地 whisper.cpp），会议录屏、培训视频一键转文字
- **🧹 AI 清洗纠错** — 自动过滤语气词、修正专业术语，输出干净可读的逐字稿
- **🔍 语义检索** — 不是关键词匹配，是自然语言检索：输入问题，直接定位到包含原话的文本片段
- **💬 知识问答（RAG）** — 基于团队全部音视频资产提问，答案自带出处引用
- **🔌 三路服务解耦** — 转写 / 清洗 / 向量化各自独立配置，可混搭 OpenAI、自建服务或本地模型
- **🔒 完全私有化** — 单容器运行，数据不出你的服务器；代码完全开源，随时审查
- **🐳 一条命令部署** — `docker compose up -d`，跑起整个系统

## 🚀 快速开始

**前置要求**：已安装 Docker。

```bash
git clone https://github.com/DiTingAI/ditingyun.git
cd ditingyun
cp .env.example .env   # 配置三路 AI 服务（Chat / Whisper / Embed）
docker compose up -d
```

打开 **http://localhost:8080**，上传第一段视频，开始构建你的知识库。

> 💡 不想用云端 API？Roadmap 中的本地 whisper.cpp 支持将实现**零 API Key、完全离线**运行。

## 🏗️ 架构

```
                上传音视频
                    │
                    ▼
        ┌────────────────────────┐
        │    ditingyun-server     │   Go 单二进制，无 MySQL/Redis/MQ 依赖
        └───────────┬────────────┘
                    │
     ┌──────────────┼───────────────┐
     ▼              ▼               ▼
┌─────────┐   ┌───────────┐   ┌────────────┐
│ ASR 转写 │   │ LLM 清洗   │   │ 向量索引    │
│ Whisper │   │ 术语纠错   │   │ SQLite 内嵌 │
└─────────┘   └───────────┘   └────────────┘
     │              │               │
     └──────────────┴───────────────┘
                    ▼
          语义检索 / 知识问答
          （答案自带来源片段引用）
```

详细设计取舍见 [docs/architecture.md](docs/architecture.md)。

## 📦 社区版 vs 云端版（Open-Core）

| 能力 | 社区版（本仓库） | 谛听云云端版 |
| --- | --- | --- |
| 音视频转写 + 清洗 | ✅ | ✅ |
| 语义检索 + 知识问答 | ✅ 单机 | ✅ 分布式集群 |
| 部署方式 | Docker 自托管 | 免运维托管 |
| 团队协作 / 多级权限（RBAC） | ❌ | ✅ |
| 企业自研术语纠错与优化 | ❌ | ✅ |
| 多租户隔离 / 审计 / SLA | ❌ | ✅ |
| 私有化部署 + 商业授权 | ❌ | ✅ <a href="https://video2text.cn/about/?from=github&c=20261216-github-ditingyun">咨询</a> |

社区版永远免费、永远开源。云端版为「不想折腾服务器、需要团队协同与合规」的企业而生。

## 🗺️ Roadmap

- [x] 仓库初始化 · AGPL-3.0
- [x] **v0.1.0 MVP**：上传 → 转写 → 纠错 → 检索 → 问答 全链路
- [x] 嵌入式 Web UI（上传 / 检索 / 问答三标签页）
- [ ] 本地 whisper.cpp 支持，零 API Key 完全离线运行
- [ ] 时间戳定位（检索结果跳转到视频对应时间点播放）
- [ ] 说话人分离（自动区分会议发言人）
- [ ] 中文专业术语纠错词库（社区共建）

## ❓ 常见问题

**谛听云和谛听AI 是什么关系？**
谛听AI（[diting.cc](https://diting.cc/?from=github&c=20261216-github-ditingyun)）面向个人做「视频转文字 + 合集知识提取 + 复习留存」；谛听云面向团队做可私有化的 AI 音视频知识库与问答。本仓库是谛听云的开源数据内核。

**必须用云端 API 吗？**
不是。转写、清洗、向量化三路服务各自独立配置，可混搭 OpenAI、自建服务或本地模型。

**数据会上传到第三方吗？**
自托管模式下数据留在你的服务器；配置哪一路服务就只向哪一路发送对应数据。

**社区版收费吗？**
本仓库以 AGPL-3.0 开源，团队内部使用免费；对外提供 SaaS 或商业分发请遵守 AGPL 或联系商业授权。

## 🤝 参与贡献

项目刚刚起步，每一个 Issue、PR 和建议都弥足珍贵：

1. Fork 本仓库并创建特性分支
2. 提交 PR 前请确保 `go build ./...` 通过
3. 重大改动请先在 Issue 中讨论

## 📄 开源协议

本项目采用 **AGPL-3.0** 协议开源：

- ✅ 你可以自由使用、修改、在**企业内部**部署
- ⚠️ 如果你基于本项目修改并**通过网络对外提供 SaaS 服务**，必须开源你的完整修改
- 💼 需要闭源二次开发或商业分发？请联系我们获取**商业授权**

---

<div align="center">
  <sub>如果这个项目对你有帮助，请给我们一颗 ⭐ Star — 这是开源作者最大的动力。</sub>
</div>
