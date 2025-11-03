
## 插件说明

### manifest.json
扩展的配置文件，定义了：
- **权限**：`activeTab`、`scripting`、`declarativeNetRequest`
- **快捷键**：`Alt+Q` 用于切换伪装
- **内容脚本**：在所有网页中注入 `disguise.js`
- **网络规则**：使用 `rules.json` 处理跨域问题

### background.js
后台服务工作者，功能包括：
- 监听 `Alt+Q` 快捷键
- 向当前活动标签页发送切换消息

### disguise.js
核心功能脚本，实现：
- **伪装配置**：默认伪装为百度首页
- **标题修改**：将页面标题改为"百度一下"
- **图标替换**：使用百度的 favicon
- **iframe 覆盖**：创建全屏 iframe 显示伪装页面
- **错误处理**：当 iframe 被阻止时显示 404 页面
- **状态切换**：支持开启/关闭伪装模式

### rules.json
声明式网络请求规则：
- 移除 `X-Frame-Options` 响应头
- 移除 `Content-Security-Policy` 响应头
- 允许在 iframe 中加载被保护的网站

## 使用方法

### 安装扩展
1. 打开 Chrome 浏览器
2. 进入 `chrome://extensions/`
3. 开启"开发者模式"
4. 点击"加载已解压的扩展程序"
5. 选择 `disguise-extension` 文件夹

### 使用伪装功能
1. 在任意网页按下 `Alt+Q`
2. 页面将立即伪装成百度首页
3. 再次按下 `Alt+Q` 恢复原始页面

## 技术实现

### 伪装机制
```javascript
// 修改页面标题和图标
document.title = config.title;
changeFavicon(`${config.url}/favicon.ico`);

// 创建全屏 iframe 覆盖原页面
iframe = document.createElement('iframe');
iframe.src = config.url;
// 设置为最高层级，完全覆盖原页面
iframe.style.zIndex = '2147483647';
```

### 跨域处理
通过 `declarativeNetRequest` API 移除阻止 iframe 嵌入的响应头：
```json
{
  "action": {
    "type": "modifyHeaders",
    "responseHeaders": [
      {"header": "X-Frame-Options", "operation": "remove"},
      {"header": "Content-Security-Policy", "operation": "remove"}
    ]
  }
}
```

### 错误回退
当目标网站无法在 iframe 中加载时，显示自定义的 404 页面：
```javascript
iframe.onerror = () => {
  showFallbackMessage(iframe);
};
```

## 自定义配置

可以修改 `disguise.js` 中的配置来更改伪装目标：

```javascript
const config = {
  url: 'https://www.baidu.com/',    // 伪装目标网址
  title: '百度一下',                // 伪装标题
};
```

## 注意事项

1. **权限要求**：需要访问所有网站的权限
2. **跨域限制**：某些网站可能仍然无法在 iframe 中加载
3. **快捷键冲突**：确保 `Alt+Q` 不与其他应用冲突
4. **隐私提醒**：请合理使用，遵守相关法律法规

## 适用场景

- 工作时间浏览其他网站需要快速切换
- 演示或录屏时需要隐藏敏感内容
- 临时需要伪装浏览器标签页标题


## 许可证

本项目仅供学习和个人使用，请遵守相关法律法规。
