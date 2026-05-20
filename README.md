# 📦 OpenClaw Skills Packager

> **为OpenClaw生态打造的技能打包与分发工具** — 轻松创建、验证、打包和发布OpenClaw技能包

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Compatible-brightgreen)](https://openclaw.ai)

## 🎯 为什么需要这个工具？

OpenClaw v2026.5.19 引入了 `--global` 标志，支持安装共享托管技能。但技能创作者面临：
- 如何规范化打包多个技能？
- 如何验证技能包的完整性和合规性？
- 如何生成可发布的技能包元数据？
- 如何与 OpenClaw Hub 集成？

**OpenClaw Skills Packager** 解决这些问题，让技能分发像 `npm publish` 一样简单。

## ✨ 核心功能

### 1️⃣ 技能包初始化
```bash
npx openclaw-skills-packager init my-skill-pack
# 生成标准化的技能包结构
```

### 2️⃣ 批量验证
```bash
npx openclaw-skills-packager validate ./my-pack
# ✅ 检查所有技能的 SKILL.md 格式
# ✅ 检测敏感信息和危险命令
# ✅ 验证依赖和前置条件
```

### 3️⃣ 打包发布
```bash
npx openclaw-skills-packager pack ./my-pack
# 📦 生成 my-pack-1.0.0.tar.gz
# 📝 生成 package-meta.json（兼容OpenClaw Hub）
# 🔐 计算校验和（SHA-256）
```

### 4️⃣ 一键安装（配合 `--global`）
```bash
npx openclaw-skills-packager install my-pack-1.0.0.tar.gz --global
# 自动解包并安装到全局技能目录
```

## 🚀 快速开始

### 安装
```bash
npm install -g openclaw-skills-packager
# 或
npx openclaw-skills-packager
```

### 创建你的第一个技能包

```bash
# 1. 初始化技能包
openclaw-skills-packager init my-awesome-pack

# 2. 添加技能到包中
cp -r ../my-skill ./my-awesome-pack/skills/
cp -r ../another-skill ./my-awesome-pack/skills/

# 3. 验证技能包
openclaw-skills-packager validate ./my-awesome-pack

# 4. 打包
openclaw-skills-packager pack ./my-awesome-pack

# 5. 分享给社区！
# 上传到 GitHub Releases 或 OpenClaw Hub
```

## 📂 技能包结构

```
my-skill-pack/
├── package.json              # 技能包元数据
├── skills/                   # 技能目录
│   ├── skill-1/
│   │   ├── SKILL.md         # 技能描述（必需）
│   │   ├── src/             # 源代码
│   │   └── tests/           # 测试文件
│   └── skill-2/
│       ├── SKILL.md
│       └── ...
├── README.md                 # 技能包说明
└── CHANGELOG.md             # 变更日志
```

## 🔧 配置文件示例

`package.json`:
```json
{
  "name": "my-awesome-pack",
  "version": "1.0.0",
  "description": "My collection of OpenClaw skills",
  "author": "Your Name <your@email.com>",
  "openclaw": {
    "minVersion": "2026.5.19",
    "skills": [
      {
        "name": "skill-1",
        "description": "Does awesome thing 1",
        "categories": ["productivity", "automation"]
      },
      {
        "name": "skill-2", 
        "description": "Does awesome thing 2",
        "categories": ["development", "testing"]
      }
    ]
  },
  "keywords": ["openclaw", "skills", "automation"],
  "repository": "https://github.com/yourname/my-awesome-pack"
}
```

## 🛡️ 内置安全检查

基于OpenClaw生态最佳实践的多种验证：
- ✅ SKILL.md 格式合规性
- ✅ 敏感信息检测（API密钥、密码等）
- ✅ 危险命令扫描
- ✅ 依赖完整性检查
- ✅ 文件大小限制（单个技能<10MB）
- ✅ 命名规范验证

## 🌐 与 OpenClaw Hub 集成

打包后的技能包可以直接：
1. 提交到 [OpenClaw Hub](https://github.com/openclaw-community/openclaw-hub)
2. 通过 `openclaw skills install --global <pack-name>` 安装
3. 与 [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) 关联

## 📊 使用场景

| 场景 | 解决方案 |
|------|----------|
| 个人技能集合管理 | 用Packager打包你的所有技能 |
| 团队技能共享 | 创建团队技能包，一键安装 |
| 开源技能发布 | 生成符合Hub规范的技能包 |
| 技能质量保障 | 批量验证+安全检查 |

## 🔗 相关资源

- **妙趣AI官网**: https://miaoquai.com - OpenClaw教程、踩坑实录、术语百科
- **OpenClaw官方文档**: https://docs.openclaw.ai
- **OpenClaw Hub**: https://github.com/openclaw-community/openclaw-hub
- **awesome-openclaw-skills**: https://github.com/VoltAgent/awesome-openclaw-skills

## 🤝 贡献

欢迎提交Issue和PR！特别欢迎：
- 新的验证规则
- 更多打包格式支持
- 与CI/CD集成示例

## 📜 许可证

MIT License - 自由使用、修改和分发

---

**由妙趣AI团队创建** 🦞  
*让OpenClaw技能分发更简单、更可靠*
