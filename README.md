## **步骤 1：初始化项目**

请打开你的终端，执行以下命令初始化项目模块：

```bash
mkdir tiny-claw
cd tiny-claw
go mod init com/thomas/tiny-claw
```

## **步骤 2：创建目录骨架**

根据我们刚刚设计的架构蓝图，在项目根目录下创建如下的基础目录结构：

```bash
mkdir -p cmd/claw
mkdir -p internal/engine     # 核心引擎层 (Main Loop)
mkdir -p internal/provider   # 模型适配层 (Claude/Zhipu Adapter)
mkdir -p internal/context    # 上下文工程层 (Compactor, Prompt Composer)
mkdir -p internal/tools      # 工具与执行层 (Registry, Built-in Tools)
mkdir -p internal/memory     # 状态与记忆层 (基于文件的 PLAN/TODO)
mkdir -p internal/feishu     # 飞书集成层
```

创建完毕后，你的项目目录布局应该如下所示：

```
tiny-claw/
├── cmd/
│   └── claw/
│       └── main.go          # 程序入口
├── internal/
│   ├── engine/              # MainLoop 核心实现
│   ├── provider/            # 大模型接口抽象与具体厂商 SDK 实现
│   ├── context/             # Token 监控、Prompt 动态组装
│   ├── tools/               # 工具注册表、Middleware、基础极简工具(bash/edit等)
│   ├── memory/              # 基于文件系统的记忆状态存取
│   └── feishu/              # 飞书机器人交互回调
├── go.mod
└── README.md
```
