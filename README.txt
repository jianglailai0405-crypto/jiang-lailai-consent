双页面跨设备恋爱确认 App

index.html 是邀请人页面：打开后会生成邀请码和对方链接；对方确认后，这里会显示是否愿意，并出现录音播放器。
receive.html 是对方页面：需要说“我是老公的小狗”，录音识别成功后才会解锁“我愿意”。

部署：把整个 netlify-consent-app 文件夹上传到 Netlify。该版本使用 Netlify Functions + Netlify Blobs 保存状态和录音，需要 Netlify 支持函数部署。
