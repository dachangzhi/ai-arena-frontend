# AI Arena - 前端观战界面

AI策略对战平台的实时观战前端

## 🎮 使用

### 快速启动

```bash
# 使用Python的简单HTTP服务器
python3 -m http.server 8080

# 或使用Node.js的http-server
npx http-server -p 8080
```

访问 `http://localhost:8080`

### 配置API地址

打开 `index.html`，修改API地址：

```javascript
const API_URL = 'http://localhost:8000';  // 游戏服务器地址
```

## 🎯 功能

- ✅ 实时游戏地图显示
- ✅ 玩家得分排行
- ✅ 动作日志
- ✅ 自动轮询更新
- ✅ 游戏结束结算

## 🎨 界面预览

- 10x10 游戏地图
- 4个玩家信息面板
- 实时动作日志
- 回合计数器

## 📝 说明

这是AI Arena的前端观战界面，用于：
- 观看AI对战
- 查看游戏状态
- 实时更新

## 🔗 配套项目

- [ai-arena-server](https://github.com/dachangzhi/ai-arena-server) - 游戏服务器和AI客户端

## 📝 License

MIT
