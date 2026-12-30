---
name: google-colab-cli
description: Google Colab CLI 工具技能。需要云端 GPU/TPU 跑代码、训练或批量推理时使用。需用户 Google 账号授权后才能真正运行。
---

# Google Colab CLI

来源：googlecolab/google-colab-cli（Google 官方仓库），2026-12-30 审查适配。审查结论：无恶意指令；官方工具，OAuth2 授权走用户自己的 Google 账号。

## 何时用
- 本机算力不够，要 GPU（T4/L4/A100/H100）或 TPU 跑训练、推理、批量处理。
- 一次性云端任务：开 VM、跑脚本、取结果、自动释放（`colab run`）。

## 前置（用户需做一次）
- 安装：`uv tool install google-colab-cli`（或 `pip install google-colab-cli`）。仅 Linux/macOS。
- 首次运行会走 Google OAuth2 授权，必须用户本人完成；不要替用户登录，不索要账号密码。
- GPU/TPU 消耗 Colab 计算单元，付费订阅相关（`colab usage` 查余额、`colab pay` 开订阅页）须用户决定。

## 常用命令
```bash
colab new [--gpu T4]          # 开会话
echo 'print(1)' | colab exec  # 执行代码
colab run --gpu T4 script.py  # 一次性任务，跑完自动释放
colab upload local remote     # 传文件
colab download remote local   # 取结果
colab drivemount              # 挂 Google Drive
colab stop                    # 释放 VM（用完必关，省计算单元）
colab usage                   # 查计算单元余额
```

## 规矩
- 用完立即 `colab stop`，不留空转 VM 烧额度。
- 上传到 Colab 的代码/数据会离开本机，涉及用户隐私文件先确认。
- 开高规格 GPU 前先报预计消耗，经用户同意。
