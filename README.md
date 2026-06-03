# 量化交易 Skills for OpenCode

专为 [OpenCode](https://opencode.ai) 设计的量化交易工作流 Skills。

## 包含的 Skills

- **`quant-feature-dev`**: 因子/特征开发的完整工作流——数据验证、前视偏差规避、滚动窗口、IC 分析、回测验证、集成上线。
- **`quant-project-context`**: 量化代码库快速上手检查清单，在任何项目编码前先理解项目结构。

## 安装

### 方式 1：Clone + 配置（推荐）

**Linux / macOS:**
```bash
git clone https://github.com/macxp1211/quant-opencode-skills.git ~/quant-opencode-skills
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/macxp1211/quant-opencode-skills.git $HOME\quant-opencode-skills
```

然后在 OpenCode 配置文件 (`~/.config/opencode/opencode.json`) 中添加：

**Linux / macOS:**
```json
{
  "skills": {
    "paths": ["~/quant-opencode-skills/skills"]
  }
}
```

**Windows:**
```json
{
  "skills": {
    "paths": ["C:/Users/你的用户名/quant-opencode-skills/skills"]
  }
}
```

### 方式 2：直接复制

**Linux / macOS:**
```bash
mkdir -p ~/.config/opencode/skills
cp -r ~/quant-opencode-skills/skills/* ~/.config/opencode/skills/
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path $HOME\.config\opencode\skills
Copy-Item -Recurse -Force $HOME\quant-opencode-skills\skills\* $HOME\.config\opencode\skills\
```

## 使用

安装后 OpenCode 会自动发现 Skills，可以这样调用：

```
/use_skill quant-feature-dev
/use_skill quant-project-context
```

或者在描述任务时自动触发，例如："给我的回测加一个新的收益率特征"。

## 贡献

欢迎 PR！添加或改进 Skill：

1. Fork 本仓库
2. 编辑 `skills/<skill-name>/SKILL.md`
3. 确保 frontmatter 包含 `name` 和 `description`
4. 提交 PR

## License

MIT
