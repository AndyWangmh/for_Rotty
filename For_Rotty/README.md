# 今天我要暴打你

一个简单有趣的暴打BOSS小游戏，使用纯HTML、CSS和JavaScript开发。

## 游戏玩法

1. **输入页面**：输入你的名字和BOSS的名字
2. **战斗页面**：使用拳击和踢击攻击BOSS
   - 拳击：配文"薅你头发"
   - 踢击：配文"跪下吧你"
   - Final EX：当拳击+踢击达到6次时解锁，配文"给爷道歉！"
3. **结算页面**：显示战斗结果和胜利文案

## 游戏特色

- 精美的卡通风格图片
- 流畅的动画效果
- 实时战斗日志
- 响应式设计，支持手机端访问

## 如何运行

### 方法1：直接打开

1. 下载或克隆此仓库
2. 找到 `single_page.html` 文件
3. 用浏览器打开该文件即可开始游戏

### 方法2：使用本地服务器

1. 进入项目目录
2. 运行命令启动本地服务器：
   ```bash
   # Windows
   python -m http.server 8000
   
   # Mac/Linux
   python3 -m http.server 8000
   ```
3. 在浏览器中访问 `http://localhost:8000/single_page.html`

## 技术栈

- HTML5
- CSS3
- JavaScript (ES6+)
- 纯前端实现，无外部依赖

## 项目结构

```
├── assets/          # 游戏图片素材
│   ├── user_*.png   # 用户角色图片
│   └── boss_*.png   # BOSS角色图片
├── single_page.html # 游戏主文件
└── README.md        # 项目说明
```

## 游戏截图

![游戏截图](https://via.placeholder.com/800x400?text=游戏截图)  # 替换为实际截图

## 贡献

欢迎提交Issue和Pull Request来改进这个游戏！

## 许可证

MIT License
