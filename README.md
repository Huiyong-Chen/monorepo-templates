# Monorepo Lab

一个用于收集、实践和沉淀 Monorepo 架构方案的模板仓库。

本项目通过构建多个**独立可运行的模板（templates）**，探索不同技术栈与组织方式下的 Monorepo 最佳实践，
涵盖前后端一体、多应用协作、多服务拆分等典型场景。

既作为个人工程能力的训练场，也作为可复用模板的集合，方便在实际项目中快速落地。

---

## 🎯 项目目标

- 📚 系统化整理常见 Monorepo 架构方案
- 🧪 基于真实项目结构进行实践验证
- 🧱 提供可直接复用的工程模板（核心）
- ⚙️ 探索构建工具与工程化方案
- 🔗 实现前后端共享（types / sdk / utils）

---

## 🧩 模板类型（规划中）

本仓库将逐步沉淀以下类型的模板：

### 1. 前后端一体（Fullstack）

- Web + API（Node）
- TypeScript 类型共享
- BFF 层设计

### 2. 多前端应用

- Web / Admin / Mobile
- 共享 UI 组件库
- 统一设计系统

### 3. 多服务架构（Microservices）

- user / order / payment 等服务拆分
- 服务间依赖管理
- API 聚合

### 4. 工程化方案

- ESLint / Prettier / TSConfig 统一管理
- 构建任务编排
- 缓存与性能优化

---

## 🏗️ 仓库结构

本仓库以 **templates 为核心**，每个模板都是一个独立的 Monorepo 项目：

```bash
templates/
  ├── react-bff-app/     # 前后端一体（React + Node）
  ├── fullstack-app/     # 全栈应用
  └── microservice/      # 多服务架构
```
