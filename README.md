# 555-breathing-light

# 555 呼吸灯板

Type-C 充电 + 锂电池供电 + NE555 呼吸灯电路，使用嘉立创 EDA 专业版设计。

## 项目简介

本工程为 555 呼吸灯板，核心功能：
- Type-C 接口充电管理
- 锂电池供电
- NE555 定时器产生 PWM 信号驱动 LED 实现呼吸灯效果

## 硬件参数

| 项目 | 说明 |
|------|------|
| 主控 | NE555 定时器 |
| 供电 | 锂电池（Type-C 充电） |
| LED | 呼吸灯效果 |
| 设计工具 | 嘉立创 EDA 专业版 |

## 文件结构
555_breathing_light/    # 嘉立创 EDA 工程文件

├── pcb/                # PCB 数据

├── sch/                # 原理图数据

├── build_555.js        # 构建脚本

└── 555_breathing_light # 工程主文件

gerber/                 # PCB 制版文件（Gerber）

BOM.xlsx                # 物料清单

README.md               # 本文件

纯文本
## 使用说明

1. 用嘉立创 EDA 专业版打开 `555_breathing_light` 工程文件
2. Gerber 文件可直接提交嘉立创打板
3. BOM 表格用于采购物料

## 参赛信息

本项目为「嘉立创 EDA AI 生态热身赛」参赛练习工程。

#嘉立创EDA AI生态热身赛

---

> 仓库地址：https://github.com/longonefast/555-breathing-light