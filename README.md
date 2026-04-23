# ai-coding-global-conf

AI 辅助编码的全局规范配置仓库，为 [opencode](https://opencode.ai) 等 AI 编码工具提供统一的编码规范和最佳实践。

## 使用方式

将本仓库的 `opencode/AGENTS.md` 复制到你的项目目录下，AI 编码工具即可自动读取并遵循其中的规范。

```bash
# 复制到项目根目录的 opencode/ 目录下
cp opencode/AGENTS.md /your-project/opencode/AGENTS.md
```

## 规范覆盖

| 分类 | 说明 |
|------|------|
| 语言与沟通 | 中文回复、注释语言、commit message 格式 |
| 通用编码规范 | 命名、错误处理、函数拆分、魔法数字 |
| Go 专项 | gofmt、godoc、接口设计、context 传递 |
| Python 专项 | PEP 8、type hints、pathlib、异步规范 |
| React / 前端专项 | 组件命名、Hooks、状态管理、Tailwind CSS |
| UI 美化原则 | 8px 网格、设计 token、深色模式、可访问性 |
| Git 规范 | commit 格式、force push 禁止、敏感信息 |
| 安全规范 | 密钥管理、.env 处理、危险命令禁止 |
| 工具使用 | 专用工具优先、并行调用、精确匹配 |
| 任务执行 | 规划追踪、lint 验证、依赖检查 |

## License

[MIT](LICENSE)
