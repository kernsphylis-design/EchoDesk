# EchoDesk — 网页客服 × Telegram 机器人

EchoDesk 是一个将网页聊天与 Telegram Bot 连接的实时客服系统。网站访客在网页端发消息，机器人把消息转发到指定客服（群组或个人）；客服在 Telegram 中“直接回复”即可回传到网页即时显示。

## 功能特性

- **实时双向通信**：Socket.IO 驱动，网页 ↔ Telegram 同步
- **多客服选择**：访客可选择在线客服接入会话
- **消息提示音**：网页端收到客服消息会播放短提示音
- **会话分组视图**：前端按客服分组展示历史消息
- **管理员权限**：除 `/help`、`/whoami` 外的命令仅管理员可用
- **快速部署**：配置 Telegram Bot Token 即可运行
- **公告弹出层**：支持在嵌入网站右上角显示最新公告提醒

## 技术栈

- Node.js, Express
- Socket.IO
- node-telegram-bot-api
- 前端：原生 HTML/CSS/JS

## 快速开始

1. 安装依赖：

```bash
npm install
```

1. 按 `.env.example` 新建 `.env`，设置你的 Bot Token：

```env
TELEGRAM_BOT_TOKEN=你的_Telegram_Bot_Token
```

1. 启动服务：

```bash
npm start
```

默认地址：<http://localhost:3000>

## Telegram 使用

- 将机器人加入目标群组，或与机器人进行私聊。
- 让消息正确回传到网页的方式：
  - 在 Telegram 中“直接回复”机器人转发的那条用户消息，或
  - 使用手动前缀：`session_<id>: 你的内容`

### 管理员策略

管理员 Telegram 用户 ID 在 `server.js` 中配置：`ADMIN_ID = 5294431884`。

- 所有人可用：`/help`、`/whoami`
- 仅管理员可用：
  - `/addsupport <名称>` 或 `/addsupport <名称> <tg_id|@username>`
  - `/listsupport`
  - `/removesupport [me|<tg_id|@username>]`

> 注：使用 `@username` 注册/移除时，该用户需要先至少与机器人聊过一次。

## 系统展示

- 首页与客服选择

![首页与客服选择](doc/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-08-18%20032055.png)

_访客进入后选择在线客服开始会话。_

- 实时聊天与 Telegram 联动

![实时聊天与 Telegram 联动](doc/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-08-18%20032150.png)

_网页与 Telegram 机器人双向同步，客服在 Telegram 直接回复即可回传到网页。_

## 网页端

- 选择一个在线客服后开始对话
- 收到客服消息会自动显示并播放提示音
- 前端页面与使用指南位于 `public/`（`index.html`、`client.js`、`style.css`、`guide.html`）

## 嵌入网页

将以下代码片段嵌入你的网站 HTML 中：

```html
<iframe src="http://localhost:3000" style="width: 800px; height: 500px; border: none;"></iframe>
```

### 启用公告弹出层功能

为了让公告弹出层在嵌入网站的右上角显示（而不是在 iframe 内部），需要在您的网站中添加以下 JavaScript 代码：

```html
<!-- EchoDesk 公告弹出层支持脚本 -->
<script>
// 接收来自 EchoDesk 的公告消息
window.addEventListener('message', function(event) {
    // 可选：验证消息来源（建议替换为您的实际域名）
    // if (event.origin !== 'http://your-echodesk-url:3000') return;
    
    if (event.data.type === 'ECHO_DESK_NOTICE') {
        const noticeData = event.data.data;
        
        // 创建弹出层容器（如果不存在）
        let popupContainer = document.getElementById('echodesk-notice-popups');
        if (!popupContainer) {
            popupContainer = document.createElement('div');
            popupContainer.id = 'echodesk-notice-popups';
            popupContainer.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                z-index: 1000;
                max-width: 300px;
            `;
            document.body.appendChild(popupContainer);
        }
        
        // 限制最多显示2个弹出层
        if (popupContainer.children.length >= 2) {
            return;
        }
        
        // 创建弹出层样式
        const styleId = 'echodesk-popup-styles';
        if (!document.getElementById(styleId)) {
            const style = document.createElement('style');
            style.id = styleId;
            style.textContent = `
                @keyframes slideInRight {
                    from {
                        transform: translateX(100%);
                        opacity: 0;
                    }
                    to {
                        transform: translateX(0);
                        opacity: 1;
                    }
                }
            `;
            document.head.appendChild(style);
        }
        
        // 创建弹出层
        const popup = document.createElement('div');
        popup.style.cssText = `
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            padding: 16px;
            margin-bottom: 10px;
            animation: slideInRight 0.3s ease-out;
            position: relative;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        `;
        
        const timeStr = new Date(noticeData.timestamp).toLocaleString('zh-CN', {
            month: '2-digit',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit'
        });
        
        popup.innerHTML = `
            <div style="margin-bottom: 8px; font-size: 14px; line-height: 1.4;">${noticeData.text}</div>
            <div style="font-size: 12px; color: #666;">${timeStr}</div>
            <button onclick="this.parentElement.remove()" 
                    style="position: absolute; top: 8px; right: 8px; background: none; border: none; font-size: 18px; cursor: pointer; color: #999;">×</button>
        `;
        
        popupContainer.appendChild(popup);
        
        // 自动关闭（10秒后）
        setTimeout(() => {
            if (popup.parentNode) {
                popup.remove();
            }
        }, 10000);
    }
});
</script>
```

将上述脚本添加到您的网站 HTML 中（通常放在 `</body>` 标签之前），这样当 EchoDesk 发送公告时，就会在您网站的右上角显示弹出层。

## 联系开发者

- Telegram：[@abcz110](https://t.me/abcz110)
- Telegram: [@qixingshequ](https://t.me/qixingshequ)

## 项目结构

- `server.js` — 服务端与 Telegram 机器人逻辑
- `public/` — 前端静态资源
  - `index.html`, `client.js`, `style.css`, `guide.html`
- `.env.example` — 环境变量示例
- `package.json` — 脚本与依赖

## 安全与提交

- `.gitignore` 已忽略 `node_modules/` 与 `.env`（不要提交密钥）
- 仅提交 `.env.example`

## 许可证

MIT License（见 `LICENSE`）。