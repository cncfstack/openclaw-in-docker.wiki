如果使用自签名证书在互联网上运行时，可能会收到如下提示。这是浏览器限制的

<img width="156" height="115" alt="openclaw-hsts" src="https://github.com/user-attachments/assets/a2bb2dce-5242-4c04-ac9b-98405a5531fa" />

您必须手动清除浏览器的 HSTS 缓存：
- 在浏览器地址栏输入：chrome://net-internals/#hsts (Edge 浏览器也是这个地址)。
- 找到页面底部的 "Delete domain security policies"。
- 在输入框中输入您的域名：openclaw.cncfstack.com。
- 点击 "Delete" 按钮。
完成这一步后，重新访问网站即可生效。

<img width="743" height="390" alt="image" src="https://github.com/user-attachments/assets/6791152d-5418-4791-a989-395f21834574" />
