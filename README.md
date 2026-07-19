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
<style>
        body {
            font-family: sans-serif;
            height: 200vh; /* 制造滚动条以测试固定定位 */
            background-color: #f4f4f4;
        }

        /* 1. 可拖拽按钮样式 */
        #chat-toggle-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 60px;
            height: 60px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 50%;
            font-size: 24px;
            cursor: grab; /* 鼠标变成抓取形状 */
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
            z-index: 99999; /* 最高层级，确保能拖拽 */
            transition: transform 0.1s, background-color 0.3s; /* 移除位置过渡，保证拖拽跟手 */
            display: flex;
            align-items: center;
            justify-content: center;
            user-select: none; /* 禁止选中文字 */
            -webkit-user-select: none;
            touch-action: none; /* 禁止浏览器默认的触摸滚动行为 */
        }

        #chat-toggle-btn:active {
            cursor: grabbing; /* 抓取中 */
            transform: scale(1.1);
            background-color: #0056b3;
        }

        /* 2. 弹窗容器样式 (4:3) */
        #chat-modal {
            display: none;
            position: fixed;
            z-index: 99998;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
            overflow: hidden;
            border: 1px solid #ccc;
            
            /* 4:3 比例设置 */
            width: 800px;
            height: 500px;
            
            flex-direction: column;
            /* 初始位置，JS 会根据按钮位置动态调整，或者保持默认右下 */
            bottom: 90px;
            right: 20px;
        }

        .modal-header {
            background-color: #f8f9fa;
            padding: 10px 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #eee;
            flex-shrink: 0;
            cursor: default; /* 头部不可拖拽 */
        }

        .modal-header h3 { margin: 0; font-size: 16px; color: #333; }
        .close-btn {
            background: none; border: none; font-size: 20px;
            cursor: pointer; color: #666; line-height: 1;
        }
        .close-btn:hover { color: #d9534f; }

        .iframe-container {
            flex-grow: 1; width: 100%; height: 100%; position: relative;
        }

        #chat-frame {
            width: 100%; height: 100%; border: none; display: block;
        }

        /* --- 公告弹出层样式（在父页面中）--- */
        .webbot-notice-popups-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 99997; /* 在聊天窗口下方，但在其他内容上方 */
            pointer-events: none;
        }

        .webbot-notice-popup {
            background: #fff;
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            padding: 16px;
            margin-bottom: 12px;
            max-width: 320px;
            width: 100%;
            pointer-events: auto;
            opacity: 0;
            transform: translateX(100px);
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        .webbot-notice-popup.show {
            opacity: 1;
            transform: translateX(0);
        }

        .webbot-notice-popup .notice-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
        }

        .webbot-notice-popup .notice-title {
            font-weight: 600;
            color: #1f2937;
            font-size: 14px;
        }

        .webbot-notice-popup .notice-close {
            background: transparent;
            border: none;
            color: #6b7280;
            cursor: pointer;
            font-size: 18px;
            padding: 2px;
            border-radius: 4px;
        }

        .webbot-notice-popup .notice-close:hover {
            background: #f3f4f6;
            color: #1f2937;
        }

        .webbot-notice-popup .notice-content {
            font-size: 13px;
            line-height: 1.4;
            color: #4b5563;
            word-wrap: break-word;
        }

        .webbot-notice-popup .notice-time {
            font-size: 11px;
            color: #9ca3af;
            margin-top: 8px;
            text-align: right;
        }

        /* 移动端适配 */
        @media (max-width: 850px) {
            #chat-modal {
                width: 90vw;
                height: 67.5vw; /* 4:3 */
                max-height: 80vh;
                right: 50%;
                bottom: 50%;
                transform: translate(-50%, 40%); /* 居中 */
            }
            /* 移动端通常不需要拖拽按钮，或者拖拽体验较差，这里保留但建议固定 */
            #chat-toggle-btn {
                width: 50px; height: 50px; font-size: 20px;
            }
        }
    </style>

<!-- 公告弹出层容器 -->
    <div id="webbot-notice-popups" class="webbot-notice-popups-container"></div>

    <script>
    (function(){
        if (window.__ECHODESK_WIDGET_INITIALIZED__) {
            return;
        }
        window.__ECHODESK_WIDGET_INITIALIZED__ = true;

        const baseUrl='https://www.88sq.top/webbot';
        let userData={};
        try{
            const storedUser=JSON.parse(localStorage.getItem('user'));
            if(storedUser&&storedUser.userinfo){
                userData=storedUser.userinfo
            }
        }catch(e){
            console.error('读取 localStorage 失败:',e)
        }
        console.log(userData);
        const lzUrl=userData['LzUrl']||'';
        const vName=userData['VName']||'';
        const userId=userData['Id']||'';
        const params=new URLSearchParams({LzUrl:lzUrl,VName:vName,Id:userId});
        const chatUrl=`${baseUrl}?${params.toString()}`;
        
        // 添加公告弹出层功能
        const noticePopupsContainer = document.getElementById('webbot-notice-popups');
        let hasShownInitialNotices = false;
        let hasHashNavigated = Boolean(window.__ECHODESK_HASH_NAVIGATED__);
        const shownNoticeIds = new Set();

        window.addEventListener('hashchange', () => {
            hasHashNavigated = true;
            window.__ECHODESK_HASH_NAVIGATED__ = true;
        });
        
        function formatTimeForPopup(ts) {
            try {
                const d = new Date(ts);
                const pad = (n) => (n < 10 ? '0' + n : '' + n);
                return `${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}`;
            } catch (e) { return ''; }
        }
        
        function escapeHtmlForPopup(s) {
            return String(s || '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;');
        }
        
        function showWebbotNotice(text, ts, title = '📢 系统公告') {
            if (!text || !noticePopupsContainer) return;
            
            // 防止重复显示相同的通知
            const noticeId = `${text}-${ts}`;
            if (shownNoticeIds.has(noticeId)) return;
            shownNoticeIds.add(noticeId);
            
            const popup = document.createElement('div');
            popup.className = 'webbot-notice-popup';
            
            const timeStr = formatTimeForPopup(ts);
            const safeText = escapeHtmlForPopup(text);
            const safeTitle = escapeHtmlForPopup(title);
            
            popup.innerHTML = `
                <div class="notice-header">
                    <div class="notice-title">${safeTitle}</div>
                    <button class="notice-close" title="关闭">×</button>
                </div>
                <div class="notice-content">${safeText}</div>
                <div class="notice-time">${timeStr}</div>
            `;
            
            // 添加关闭事件
            const closeBtn = popup.querySelector('.notice-close');
            if (closeBtn) {
                closeBtn.addEventListener('click', () => {
                    popup.style.opacity = '0';
                    popup.style.transform = 'translateX(100px)';
                    setTimeout(() => {
                        if (popup.parentNode) {
                            popup.parentNode.removeChild(popup);
                            shownNoticeIds.delete(noticeId);
                        }
                    }, 300);
                });
            }
            
            noticePopupsContainer.appendChild(popup);
            
            // 触发动画
            setTimeout(() => {
                popup.classList.add('show');
            }, 10);
            
            // 自动关闭（10秒后）
            setTimeout(() => {
                if (popup.parentNode) {
                    popup.style.opacity = '0';
                    popup.style.transform = 'translateX(100px)';
                    setTimeout(() => {
                        if (popup.parentNode) {
                            popup.parentNode.removeChild(popup);
                            shownNoticeIds.delete(noticeId);
                        }
                    }, 300);
                }
            }, 10000);
            
            // 限制最多显示2个弹出层
            const popups = noticePopupsContainer.querySelectorAll('.webbot-notice-popup');
            if (popups.length > 2) {
                // 移除最旧的弹出层
                const oldest = popups[0];
                const oldestId = `${oldest.querySelector('.notice-content').textContent}-${oldest.querySelector('.notice-time').textContent}`;
                oldest.style.opacity = '0';
                oldest.style.transform = 'translateX(100px)';
                setTimeout(() => {
                    if (oldest.parentNode) {
                        oldest.parentNode.removeChild(oldest);
                        shownNoticeIds.delete(oldestId);
                    }
                }, 300);
            }
        }
        
        // 监听来自 iframe 的公告消息
        window.addEventListener('message', (event) => {
            // 注意：在生产环境中应该验证 event.origin
            if (event.data && event.data.type === 'webbot_notice') {
                if (hasHashNavigated) {
                    return;
                }
                const noticeData = event.data.data;
                if (noticeData && noticeData.text) {
                    showWebbotNotice(
                        noticeData.text,
                        noticeData.timestamp || Date.now(),
                        noticeData.title || '📢 系统公告'
                    );
                }
            }
        });
        
        const style=document.createElement('style');
        style.textContent=`#chat-toggle-btn{position:fixed;bottom:20px;right:20px;width:50px;height:50px;border-radius:50%;background-color:#007bff;color:white;border:none;font-size:24px;cursor:pointer;box-shadow:0 4px 8px rgba(0,0,0,0.2);z-index:9999;transition:all 0.3s ease;display:flex;align-items:center;justify-content:center;user-select:none}#chat-toggle-btn:hover{background-color:#0056b3}#chat-modal{display:none;position:fixed;z-index:10000;width:350px;height:500px;max-width:90vw;max-height:80vh;background:white;border-radius:8px;box-shadow:0 5px 15px rgba(0,0,0,0.3);flex-direction:column;overflow:hidden}.modal-header{padding:10px 15px;background:#f8f9fa;border-bottom:1px solid#ddd;display:flex;justify-content:space-between;align-items:center}.modal-header h3{margin:0;font-size:16px;color:#333}.close-btn{background:none;border:none;font-size:24px;cursor:pointer;color:#666}.iframe-container{flex:1;position:relative}#chat-frame{width:100%;height:100%;border:none}@media(max-width:850px){#chat-modal{width:90%;height:70%}}`;
        document.head.appendChild(style);
        const btn=document.createElement('button');
        btn.id='chat-toggle-btn';
        btn.title='拖动我';
        btn.innerHTML='💬';
        const modal=document.createElement('div');
        modal.id='chat-modal';
        const header=document.createElement('div');
        header.className='modal-header';
        header.innerHTML='<h3>在线客服</h3>';
        const closeBtn=document.createElement('button');
        closeBtn.className='close-btn';
        closeBtn.id='close-chat';
        closeBtn.innerHTML='&times;';
        const iframeContainer=document.createElement('div');
        iframeContainer.className='iframe-container';
        const iframe=document.createElement('iframe');
        iframe.id='chat-frame';
        iframe.allow="camera; microphone; autoplay";
        iframe.src=chatUrl;
        header.appendChild(closeBtn);
        modal.appendChild(header);
        iframeContainer.appendChild(iframe);
        modal.appendChild(iframeContainer);
        document.body.appendChild(btn);
        document.body.appendChild(modal);
        let isChatOpen=false;
        let isDragging=false;
        let startX,startY,initialLeft,initialTop;
        let hasMoved=false;
        const startDrag=(e)=>{
            isDragging=true;
            hasMoved=false;
            const clientX=e.touches?e.touches[0].clientX:e.clientX;
            const clientY=e.touches?e.touches[0].clientY:e.clientY;
            startX=clientX;
            startY=clientY;
            const rect=btn.getBoundingClientRect();
            initialLeft=rect.left;
            initialTop=rect.top;
            btn.style.transition='none'
        };
        const onDrag=(e)=>{
            if(!isDragging)return;
            const clientX=e.touches?e.touches[0].clientX:e.clientX;
            const clientY=e.touches?e.touches[0].clientY:e.clientY;
            const deltaX=clientX-startX;
            const deltaY=clientY-startY;
            if(Math.abs(deltaX)>5||Math.abs(deltaY)>5){
                hasMoved=true
            }
            let newLeft=initialLeft+deltaX;
            let newTop=initialTop+deltaY;
            const maxLeft=window.innerWidth-btn.offsetWidth;
            const maxTop=window.innerHeight-btn.offsetHeight;
            if(newLeft<0)newLeft=0;
            if(newLeft>maxLeft)newLeft=maxLeft;
            if(newTop<0)newTop=0;
            if(newTop>maxTop)newTop=maxTop;
            btn.style.left=newLeft+'px';
            btn.style.top=newTop+'px';
            btn.style.right='auto';
            btn.style.bottom='auto'
        };
        const endDrag=()=>{
            if(!isDragging)return;
            isDragging=false;
            btn.style.transition='all 0.3s ease';
            if(hasMoved){
                const rect=btn.getBoundingClientRect();
                const screenCenter=window.innerWidth/2;
                const btnCenter=rect.left+rect.width/2;
                if(btnCenter>screenCenter){
                    btn.style.left='auto';
                    btn.style.right='20px'
                }else{
                    btn.style.left='20px';
                    btn.style.right='auto'
                }
                if(rect.top>window.innerHeight-100){
                    btn.style.top='auto';
                    btn.style.bottom='20px'
                }else if(rect.top<20){
                    btn.style.top='20px';
                    btn.style.bottom='auto'
                }
            }
        };
        btn.addEventListener('mousedown',startDrag);
        btn.addEventListener('touchstart',startDrag,{passive:false});
        window.addEventListener('mousemove',onDrag);
        window.addEventListener('touchmove',onDrag,{passive:false});
        window.addEventListener('mouseup',endDrag);
        window.addEventListener('touchend',endDrag);
        btn.addEventListener('click',function(e){
            if(hasMoved){
                e.preventDefault();
                e.stopPropagation();
                hasMoved=false;
                return
            }
            toggleChat()
        });
        function toggleChat(){
            if(!isChatOpen){
                if(!iframe.src){
                    iframe.src=chatUrl
                }
                const btnRect=btn.getBoundingClientRect();
                if(window.innerWidth<=850){
                    modal.style.left='50%';
                    modal.style.right='auto';
                    modal.style.transform='translate(-50%, 40%)';
                    modal.style.minHeight='500px'
                }else{
                    if(btnRect.left<window.innerWidth/2){
                        modal.style.right='auto';
                        modal.style.left='20px';
                        modal.style.transform='none'
                    }else{
                        modal.style.left='auto';
                        modal.style.right='20px';
                        modal.style.transform='none'
                    }
                }
                modal.style.display='flex';
                btn.innerHTML='✕';
                btn.style.backgroundColor='#dc3545';
                isChatOpen=true
            }else{
                modal.style.display='none';
                btn.innerHTML='💬';
                btn.style.backgroundColor='#007bff';
                isChatOpen=false
            }
        }
        closeBtn.addEventListener('click',toggleChat);
        document.addEventListener('click',function(e){
            if(isChatOpen&&!modal.contains(e.target)&&!btn.contains(e.target)){
                toggleChat()
            }
        })
    })();
    </script>
<script>
// 接收来自 EchoDesk 的公告消息
(function(){
    if (window.__ECHODESK_NOTICE_LISTENER_INSTALLED__) {
        return;
    }
    window.__ECHODESK_NOTICE_LISTENER_INSTALLED__ = true;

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
        
        // 自动关闭（5秒后）
        setTimeout(() => {
            if (popup.parentNode) {
                popup.remove();
            }
        }, 5000);
    }
});
})();
</script>
```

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
