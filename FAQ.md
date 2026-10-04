# 常见问题

这里汇总使用社团网站时最常被问到的问题；每条末尾给出进一步阅读的方向。若你的问题不在其中，欢迎通过站内「意见反馈」或仓库 Issues 告诉我们（见下方「发现 bug」一条）。

## 注册之后为什么不能马上用？

注册只是创建了登录账号；新账号默认是「访客」，需要再通过任一验证通道（人工审批 / 邮箱验证 / 认证码 / 后台委任）后，才成为正式「用户」，开放任务认领、活动参与等功能。未验证也可以正常登录和浏览，只是写操作受限。

下一步：见[成员指南](Guide-Members)的账号验证部分。

## 验证大概要多久？

邮箱通道点开邮件链接即通过；认证码兑换即时通过；人工审批由信息组人工处理，没有固定的时限（被驳回后可以在验证面板重新提交材料）。管理员 / 超级管理员由后台委任时自动通过，无需自助申请。

下一步：见[成员指南](Guide-Members)。

## 忘记密码怎么办？

在登录弹窗里点「忘记密码」，输入已绑定的邮箱，重置链接会发往该邮箱（链接 7 天内有效）。没有绑定邮箱的账号，请联系信息组人工处理。

下一步：见[成员指南](Guide-Members)。

## 为什么消息不是实时推送的？通知可以关吗？

打开着站内页面时是实时的：评论 / 私信 / 通知会通过长连接即时刷新（长连接只做「去刷新」提示，数据仍以正常的网页请求为准）；但它不是手机系统级推送——页面关闭后就不会再提醒。通知可以关：在「个人中心 → 通知」里按来源开关，关闭某来源的站内通道后就不再接收该来源的通知。

下一步：见[成员指南](Guide-Members)。

## 活动投票怎么算？

投票按身份计：登录成员一人一张选票，投出后不可更改；全部成员投完时自动结算，也可以由发起人提前结算。受众为「公开」的活动，未登录游客也能投——按设备标识去重（一设备一票），游客票只作留痕、不参与结算。

下一步：见[功能一览](Features)。

## 问卷可以重复答吗？

调研问卷同一身份只能提交一次（登录按账号、访客按浏览器设备标识）；「加入社团」的自我介绍问卷每人最多可提交 5 次。重复提交会被系统拒绝。

下一步：见[成员指南](Guide-Members)。

## 管理员在哪里审核？

站点提供专门的「审核队列」页面（登录后从用户菜单进入），按权限划分为身份 / 发布审核 / 意见反馈 / 举报案几张桌，一屏处理一条、处理完自动前进；Django 后台的「审核」模块也能完成同样的处理，适合批量操作。

下一步：见[管理指南](Guide-Admins)。

## 站点为什么偶尔短暂显示「维护中」？

站点支持自动更新：新版本会在夜间窗口（默认北京时间 01:00–03:00）下载并应用；应用过程会先短暂切入维护页（备份数据库 → 替换代码 → 迁移与收集静态文件 → 重载服务），通常几分钟内自动结束。更新失败会自动回滚，无需人工干预。

下一步：见[部署与运维](Operations)。

## 数据有备份吗？

有：每次系统更新前都会自动生成数据库快照（默认保留最近 5 份）。图片等媒体文件不在自动快照范围内，由运维定期另行归档；发现数据异常请尽快联系信息组或运维。

下一步：见[部署与运维](Operations)。

## 发现 bug 或想提建议，怎么反馈？

两条路都行：到代码仓库的 Issues 页提 Issue（适合问题追踪与功能建议）；或用站内的「意见反馈」（匿名可提交；署名反馈可以附图片 / 视频作证据，处理完了会收到通知）。

下一步：[代码仓库](https://github.com/nanhui-no1-media/club-management-website) · [成员指南](Guide-Members)。

## 手机版从哪里进？

用手机浏览器打开站点地址会自动进入手机版；也可以手动访问 `/#/m`。手机版有首页、新闻、活动、「我的」四个主入口，快捷宫格还提供教程与加入入口。

下一步：见[功能一览](Features)。

## 延伸阅读

- 仓库内指南：[访问控制](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/guides/access-control.md) · [身份验证](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/guides/verification.md) · [审核系统](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/guides/moderation.md) · [问卷系统](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/guides/surveys.md)
- 运维相关：[部署与运维（仓库版）](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/operations/deployment.md) · [后台管理手册](https://github.com/nanhui-no1-media/club-management-website/blob/main/docs/operations/admin-guide.md)
- 同 Wiki：[架构总览](Architecture) · [部署与运维](Operations) · [管理指南](Guide-Admins)
