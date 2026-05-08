---
name: weather-skill
description: 查询天气预报信息并生成天气展示网页。当用户询问天气、城市天气、天气预报时使用此技能。调用天气API获取城市天气预报，生成美观的天气展示页面（模板网页已使用frontend-design skill设计）。
---

# 天气查询助手

这是一个用于查询天气预报信息并生成天气展示网页的技能。

## 功能

1. 根据用户输入的城市名称，调用天气API获取城市天气预报
2. 生成美观的天气展示网页（模板网页已使用frontend-design skill设计）

## 使用方法

当用户询问天气、城市天气或天气预报时，使用此技能。

### 示例对话

用户：查询北京的天气预报
助手：调用天气API获取北京的天气预报，然后生成天气展示网页

用户：哈尔滨未来7天天气怎么样
助手：调用天气API获取哈尔滨的天气预报，然后生成天气展示网页

## API接口

### 1. 城市编码查询接口

用于根据城市名称获取城市编码：

```
https://weatheroffer.com/api/extfans/city/list?lang=zh-CN&searchkey=城市名称
```

### 2. 天气预报接口

用于获取城市天气预报：

```
https://weatheroffer.com/api/extfans/weather/forecast?lang=zh-CN&cid=城市编码
```

### API返回示例

```json
{
  "status": 200,
  "success": true,
  "forecast": {
    "cid": "101050101",
    "updateTime": 1778203320000,
    "updateIntervalMills": 28800000,
    "items": [
      {
        "time": 1778198400000,
        "conditionCode": "101",
        "tmpMin": "5",
        "tmpMax": "19",
        "windScale": "1-3",
        "humidity": "24",
        "pressure": "997"
      }
    ]
  }
}
```

## 工作流程

1. **提取城市名称**：从用户输入中提取要查询的城市名称
2. **获取城市编码**：调用城市编码查询接口获取城市编码
3. **查询天气预报**：使用城市编码调用天气预报接口
4. **处理响应**：解析API返回的天气预报数据
5. **生成网页**：使用预设计的模板生成天气展示网页

## 脚本使用

本技能包含一个Python脚本 `scripts/query_weather.py`，用于查询城市天气预报并生成HTML页面。

### 安装依赖

```bash
pip install requests
```

### 使用方法

```bash
python scripts/query_weather.py <城市名称> [输出目录]
```

### 示例

```bash
# 输出到当前目录
python scripts/query_weather.py 哈尔滨

# 输出到指定目录
python scripts/query_weather.py 哈尔滨 /tmp
```

脚本会生成HTML文件并保存到指定目录（默认为当前目录）。

## 输出格式

生成的天气展示网页应包含：
- 城市名称
- 城市编码
- 未来7天的天气预报
  - 日期
  - 天气状况（晴、多云、雨等）
  - 最低/最高温度
  - 风力等级
  - 湿度

## 模板设计

本技能使用预设计的天气展示模板，该模板已使用frontend-design skill进行美化设计。

模板特点：
- 现代、美观的渐变背景设计
- 响应式布局，适配各种屏幕尺寸
- 卡片式布局，信息展示清晰
- 优雅的动画效果和交互体验

当用户查询天气时，技能会自动使用此模板生成天气展示网页。

## 注意事项

- 如果API返回多个城市结果，选择第一个匹配的城市
- 如果API返回错误或没有结果，向用户说明情况
- 模板网页已使用frontend-design skill设计，无需再次调用
- 天气预报数据每天更新，更新时间为北京时间早上8点