# hermes.loongzero.com

Loongzero 团队 **Hermes Agent** 相关资料与知识沉淀仓库。

## 仓库用途

集中存放 Hermes 的安装配置、使用笔记、Skills、工作流、踩坑记录及团队内约定，便于协作与复用。

## 目录规划

```
docs/          # 文档（安装、配置、API、集成等）
skills/        # 自定义 Skill 与模板
workflows/     # 常用工作流与脚本
notes/         # 踩坑记录、FAQ
```

## 外部参考

- [Hermes Agent 中文社区](https://hermesagent.org.cn/)
- [快速入门](https://hermesagent.org.cn/docs/getting-started/quickstart)
- [官方文档](https://hermes-agent.nousresearch.com/docs)
- [GitHub 仓库](https://github.com/NousResearch/hermes-agent)

## 安装（Windows）

```powershell
irm https://res1.hermesagent.org.cn/install.ps1 | iex
```

安装完成后关闭并重新打开 PowerShell，执行 `hermes onboard` 完成初始化。

## 仓库地址

`git@github.com:beyondOurself/hermes.loongzero.com.git`
