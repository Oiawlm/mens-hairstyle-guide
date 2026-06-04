# 男士发型推荐 AI 知识库

供 AI 大模型根据客户脸型和发质进行男士发型匹配推荐的结构化参考数据。

## 内容说明

- `mens-hairstyles.md` — 核心数据文件，包含 22 款男士发型的结构化信息
- `images/` — 每款发型的参考图片（AI 识图比对用）

## 使用方式

在 AI 提示词中引用 raw URL：
```
参考发型数据：https://raw.githubusercontent.com/你的用户名/mens-hairstyle-guide/main/mens-hairstyles.md
```

AI 会根据客户照片识别脸型 → 查脸型速查表 → 浏览候选发型图片 → 给出推荐。

## 字段说明

| 字段 | 含义 |
|------|------|
| 名称 | 发型名称 |
| 长度 | 建议留发长度 |
| 适配发质 | 硬/软/粗硬/自然卷等 |
| 烫染要求 | 不烫不染/气垫烫/钢夹烫/不限 |
| 适合脸型 | 方脸/圆脸/椭圆脸/菱形脸/五角脸/长脸/三角脸/瓜子脸 |

## 目录

```
mens-hairstyle-guide/
├── mens-hairstyles.md
├── images/
│   ├── 美式前刺.png
│   ├── 前刺-基础短款.png
│   ├── ... (共24张)
│   └── 狼尾.png
└── README.md
```
