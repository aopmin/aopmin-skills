# 天气查询助手 (weather-skill)

这是一个用于查询天气预报信息并生成天气展示网页的技能。

## 功能

1. 根据用户输入的城市名称，调用天气API获取城市天气预报
2. 生成美观的天气展示网页（模板网页已使用frontend-design skill设计）

## 安装依赖

```bash
pip install requests
```

## 使用方法

### 命令行使用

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

### 输出

脚本会生成HTML格式的天气预报页面，包含：
- 城市名称
- 城市编码
- 未来7天的天气预报
  - 日期
  - 天气状况（晴、多云、雨等）
  - 最低/最高温度
  - 风力等级
  - 湿度

## API接口

### 1. 城市编码查询接口

```
https://weatheroffer.com/api/extfans/city/list?lang=zh-CN&searchkey=城市名称
```

### 2. 天气预报接口

```
https://weatheroffer.com/api/extfans/weather/forecast?lang=zh-CN&cid=城市编码
```

## 与Claude集成

当用户询问天气时，Claude会：
1. 提取用户输入的城市名称
2. 调用天气API获取城市天气预报
3. 使用预设计的模板生成天气展示网页

### 示例对话

用户：查询北京的天气预报
助手：调用天气API获取北京的天气预报，然后生成天气展示网页

用户：帮我创建一个展示哈尔滨未来7天天气的网页
助手：
1. 调用天气API获取哈尔滨的天气预报
2. 使用预设计的模板生成天气展示网页

## 文件结构

```
weather-skill/
├── SKILL.md          # Skill定义文件
├── README.md         # 本说明文件
├── scripts/
│   └── query_weather.py  # 天气查询脚本
└── templates/
    └── weather_template.html  # 天气展示模板（已使用frontend-design设计）
```

## 注意事项

- 如果API返回多个城市结果，选择第一个匹配的城市
- 如果API返回错误或没有结果，向用户说明情况
- 模板网页已使用frontend-design skill设计，无需再次调用
- 天气预报数据每天更新，更新时间为北京时间早上8点