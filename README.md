# 谁是最强外卖员

一款以中国外卖骑手为主角的 HTML5 俯视角配送闯关游戏。玩家在 60 秒内控制骑手接住从上方掉落的中式外卖，送达路边等待的客户，同时躲避城市障碍，冲击更高收入、连击和好评率。https://icntw3fpd4vu.feishu.cn/wiki/Jqocw6gHAiYdjckdLU3cBo48n3b

## 项目结构

```
game-deliveryman/
├── index.html              # 游戏主文件（单文件 H5 游戏）
├── home-bg.jpg             # 背景图片资源
├── game-deliveryman-h5.zip # 发布的压缩包
├── PRD-who-is-the-best-deliveryman.md   # 产品需求文档
├── 游戏玩法更新.md          # 玩法迭代说明
├── poster-design-requirements.md       # 海报设计需求
└── 互动空间创作.md          # 互动空间创作规范
```

## 快速开始

### 本地预览

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

### 发布上传

压缩为 `.zip`（确保 `index.html` 在压缩包根目录）：

```bash
cd game-deliveryman
zip -r game-deliveryman-h5.zip index.html home-bg.jpg
```

## 游戏玩法

- **目标**：60 秒内完成尽可能多的订单，获得更高收入
- **操作**：左右移动骑手，接住从上方掉落的外卖
- **送餐**：接住食物后，送到路边等待的客户处
- **躲避**：避开共享单车、汽车、障碍物
- **连击**：连续成功送餐可获得连击加分
- **评价**：客户根据等待时间给出好评/差评

## 技术规格

| 项目 | 说明 |
|------|------|
| 类型 | 离线 H5 游戏（单文件） |
| 屏幕方向 | 竖屏 |
| 依赖 | 无外部资源，纯本地运行 |
| 平台 | 移动端优先，支持 PC |
| 字体 | Press Start 2P（像素风格） |

## 开发说明

游戏核心逻辑在 `index.html` 内，包括：

- Canvas 渲染引擎
- 触控/鼠标操控
- 食物生成与掉落
- 客户等待与送达判定
- 障碍物生成与碰撞检测
- 连击系统
- 时间倒计时
- 结算画面

如需修改玩法，参考 `游戏玩法更新.md` 和 `PRD-who-is-the-best-deliveryman.md`。