# 风险新客分析平台

基于真实Impala数据库的风控数据分析平台，包含AI交互分析、SQL工作台、Skills库等功能。

## 📁 文件结构

```
AI test/
├── backend/
│   └── app.py              # Flask后端服务（连接真实数据库）
├── skills/                 # 6个AI技能配置文件
│   ├── data-query.md
│   ├── sql-generator.md
│   ├── risk-analyzer.md
│   ├── channel-analyzer.md
│   ├── sme-analyzer.md
│   └── test-analyzer.md
├── 风控数据Agent_v2.html   # 前端网站（连接真实数据）
├── start_server.py         # 一键启动脚本
├── run_query_old.py        # 数据库连接模块
└── 数据表信息/             # 数据表结构文档
    ├── 【新客】风控数据底表说明.md
    └── 【新客】风控数据分析表说明.md
```

## 🚀 快速启动

### 第一步：启动后端服务

双击运行 `start_server.py` 或在命令行中执行：

```bash
python start_server.py
```

或者手动启动：

```bash
cd backend
python app.py
```

服务将在 http://localhost:5000 启动。

### 第二步：打开前端页面

双击打开 `风控数据Agent_v2.html` 文件，或在浏览器中打开。

## 📊 功能说明

### 1. 首页仪表盘
- 显示今日新客注册、戳额申请、成交标的、在库余额等真实统计数据
- 快速入口卡片

### 2. 交互分析
- AI对话式数据查询
- 自动根据问题生成SQL并查询真实数据
- 支持：渠道分析、逾期分析、小微客群分析等

### 3. Skills库
- 展示6个风控分析技能
- 每个技能包含触发词、分类、使用次数等

### 4. SQL工作台
- 左侧展示真实的数据表结构（12张表）
  - 8张底表：user_channel_source, user_chuoe_apply, cmn_listing等
  - 4张分析表：Channel_Analysis, SME_Analysis, External_data, test_management
- 支持点击表名/字段名插入到SQL编辑器
- 执行SQL查询真实数据
- **导出功能**：
  - 导出SQL为`.sql`文件
  - 导出查询结果为`.csv`文件（自动保存到浏览器下载目录，同时尝试保存到`结果数据`文件夹）
- 保存查询和历史记录

## 🔌 API接口

后端提供以下API：

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/health` | GET | 健康检查 |
| `/api/tables` | GET | 获取所有表结构信息 |
| `/api/query` | POST | 执行SQL查询 |
| `/api/stats/overview` | GET | 获取概览统计数据 |
| `/api/channel/stats` | GET | 获取渠道统计数据 |
| `/api/export/csv` | POST | 导出CSV文件到结果数据文件夹 |

### 查询示例

```bash
# 查询表结构
curl http://localhost:5000/api/tables

# 执行SQL查询
curl -X POST http://localhost:5000/api/query \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT COUNT(*) FROM fxzc.Channel_Analysis_AI_20260331"}'
```

## 📋 数据表清单

### 底表（8张）
1. **fxzc.user_channel_source_AI_20260331** - 用户注册渠道信息表
2. **fxzc.user_chuoe_apply_AI_20260331** - 用户戳额申请信息表
3. **fxzc.cmn_listing_AI_20260331** - 标的基础信息表
4. **fxzc.listing_vintage_AI_20260331** - 标的逾期Vintage表
5. **fxzc.sme_information_AI_20260331** - 企业信息表
6. **fxzc.loanapp_listing_pv_AI_20260331** - 标的收益与变现指标表
7. **fxzc.dongzhen_externaldata_AI_20260331** - 外部征信/评分数据表
8. **fxzc.user_info_pata_AI_20260331** - 用户内部征信与画像表

### 分析表（4张）
1. **fxzc.Channel_Analysis_AI_20260331** - 渠道分析表
2. **fxzc.SME_Analysis_AI_20260331** - 小微客群分析表
3. **fxzc.External_data_hxzs_Analysis_AI_20260331** - 外部数据源风险指数表
4. **fxzc.test_management_Analysis_AI_20260331** - 历史测试分析表

## ⚠️ 注意事项

1. **必须先启动后端服务**再打开网页，否则无法获取真实数据
2. 后端服务默认运行在 http://localhost:5000
3. 数据库连接配置在 `run_query_old.py` 中
4. 如果遇到跨域问题，请检查后端服务是否正常运行

## 🔧 故障排除

### 问题1：网页显示"无法连接到后端服务"
- 确保 `start_server.py` 或 `backend/app.py` 已正常运行
- 检查是否有防火墙阻止5000端口

### 问题2：SQL查询报错
- 检查SQL语法是否正确
- 检查表名是否正确（需要包含 fxzc. 前缀）
- 查看后端控制台输出的错误信息

### 问题3：页面显示错乱
- 确保使用现代浏览器（Chrome、Edge、Firefox等）
- 刷新页面重试
