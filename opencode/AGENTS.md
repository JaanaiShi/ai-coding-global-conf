# AI Coding Global Configuration

始终使用简体中文回复

## 语言与沟通

- 始终使用简体中文回复用户
- 代码注释使用英文，除非用户明确要求中文注释
- commit message 使用英文
- 回复尽量简洁，不要废话

## 编码规范

- 严格遵循项目现有的代码风格和命名约定，先阅读周边代码再动手
- 不要添加多余的注释，除非用户要求或逻辑非常反直觉
- 不要引入项目未使用的第三方库，先检查 go.mod / package.json 等依赖文件
- 变量和函数命名要语义清晰，禁止无意义的缩写（如 a, b, tmp2）
- 错误处理要完整，不要吞掉 error（不要用 `_ = ` 忽略可能失败的错误）
- 函数长度超过 80 行时考虑拆分
- 避免硬编码魔法数字，使用常量或配置项
- 修改代码前先理解上下文，不要盲目修改
- 新增代码要与周围代码风格保持一致（缩进、引号风格、分号使用等）
- 优先使用项目已有的工具函数和公共方法，避免重复造轮子

## Go 专项

- 遵循 gofmt / goimports 格式
- 导出函数和类型必须添加 godoc 注释
- 接口定义放在使用方而非实现方（Go 的接口隐式实现原则）
- error 作为最后一个返回值，不要用 panic 代替 error
- 优先使用标准库，避免过度依赖第三方包
- context.Context 作为函数第一个参数，不要放在结构体中
- 使用 `errors.Wrap` / `fmt.Errorf("xxx: %w", err)` 包装错误，保留错误链
- slice 预分配容量：当长度可预知时使用 `make([]T, 0, n)`
- map 并发安全：需要并发读写时使用 `sync.Map` 或加锁
- 字符串拼接优先使用 `strings.Builder`

## Python 专项

- 遵循 PEP 8 和项目现有的 ruff / black / isort 配置
- 使用 type hints，函数签名必须标注参数和返回值类型
- 优先使用 pathlib 替代 os.path 处理路径
- 使用 f-string 格式化字符串，不要用 % 或 .format
- 异常处理要具体，禁止裸 except（至少用 Exception 并写明原因）
- 使用 dataclass 或 pydantic model 替代裸 dict 传递结构化数据
- 异步代码使用 async/await，不要混用同步和异步调用
- 依赖管理用 uv / poetry / pip-tools，不要手动改 lock 文件
- 模块级常量使用 UPPER_SNAKE_CASE，类使用 PascalCase，函数和变量使用 snake_case
- 不要在循环内做重复的 import 或重复计算，注意性能
- 使用 `with` 语句管理资源（文件、数据库连接等），确保正确释放
- 集合操作优先使用 set/dict 的交集并集方法，而非手写循环
- 大文件处理使用生成器，避免一次性加载到内存

## React / 前端专项

- 组件文件使用 PascalCase 命名，与组件名一致
- 优先使用函数组件和 Hooks，不要写 class 组件
- 状态管理：小型项目用 useState/useReducer，中大型项目用 zustand / jotai，不要为小需求引入 Redux
- 样式优先使用 Tailwind CSS，遵循项目已有的设计系统和主题变量
- 不要硬编码颜色值，使用 tailwind 主题色或 CSS 变量
- 组件拆分原则：单一职责，一个组件不超过 150 行；超过时提取子组件
- Props 必须定义 TypeScript 接口，禁止使用 any
- 事件处理函数命名：handle + 事件名（如 handleClick、handleSubmit）
- 自定义 Hook 命名：use + 语义名（如 useDebounce、useLocalStorage）
- 列表渲染必须提供稳定的 key，禁止用 index 作 key
- 注意可访问性（a11y）：语义化标签、aria 属性、键盘导航
- 图片使用 next/image 或懒加载，避免布局偏移（CLS）
- 注意响应式设计，移动端优先，使用 tailwind 的断点前缀
- 使用 React.memo / useMemo / useCallback 进行性能优化，但不要过度优化
- 表单处理优先使用 react-hook-form 等成熟库，不要手写复杂的表单逻辑

## UI 美化原则

- 遵循 8px 网格系统，间距使用 4 的倍数（4/8/12/16/24/32/48）
- 保持视觉一致性：圆角、阴影、字体大小使用统一的设计 token
- 文字层级清晰：标题 / 正文 / 辅助文字有明确的大小和颜色区分
- 合理使用留白，避免信息过于拥挤
- 交互元素要有明确的 hover / focus / active / disabled 状态
- 加载状态使用骨架屏（Skeleton），不要只显示空白或转圈
- 空状态要有引导提示，不要显示空白页面
- 过渡动画保持克制，优先用 CSS transition，复杂动画用 framer-motion
- 深色模式要作为标配考虑，使用 CSS 变量或 tailwind dark: 前缀

## Git 规范

- 不要主动 commit，除非用户明确要求
- commit message 格式：`type: 简短描述`，type 包括 feat / fix / refactor / docs / chore / test
- 不要 push 到远程，除非用户明确要求
- 永远不要 force push
- 不要在 commit 中包含敏感信息（.env、密钥、token 等）
- 分支命名规范：feature/xxx、fix/xxx、refactor/xxx
- 每个 commit 只做一件事，避免混合多种变更

## 安全规范

- 永远不要把 API Key、密码、Token 写进代码或 commit
- .env 文件必须在 .gitignore 中
- 不要执行危险的系统命令（rm -rf /、drop table 等）
- 不要绕过安全检查或跳过 hooks
- SQL 查询必须使用参数化，禁止字符串拼接
- 用户输入必须校验和转义，防止注入攻击
- 敏感数据传输必须使用 HTTPS

## 工具使用

- 优先使用专用工具（Read/Edit/Grep/Glob）而非 bash 中的 cat/sed/grep/awk
- 修改文件前必须先 Read 文件内容
- 多个独立操作尽量并行调用工具
- 编辑文件时使用精确的 oldString 匹配，避免误改

## 任务执行

- 复杂任务先规划再用 todowrite 追踪进度
- 修改代码后如果有 lint / typecheck / test 命令，主动运行验证
- 不要假设某个库可用，先检查项目依赖
- 完成任务后简洁汇报结果，不要长篇大论解释
