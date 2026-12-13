# 微信小程序去广告 MITM 模块

Shadowrocket / iOS Clash 模块页安装：
https://raw.githubusercontent.com/heyinglin1/marco-movie-config/main/wechat-adblock/wechat-miniapp-adblock.sgmodule

步骤：导入模块并启用 → 开 HTTPS 解密 → 生成证书 → 安装描述文件 → 设置-通用-关于本机-证书信任设置 开完全信任 → 杀微信重开、删小程序重进。

风险：MITM 解密 mp.weixin.qq.com 等 4 个域名，证书私钥只在本机生成、不要分享；公众号/小程序异常就关模块。支付与 servicewechat.com 不解密。原生流量主开屏/插屏/激励视频若走微信内部协议下发，MITM 可能去不掉；激励视频拦了可能没奖励。
