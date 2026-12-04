# AzusaImp

梓的用户印象插件

v0.0.9-beta1


正在开发中

## 0.0.9-beta1 变更

- 新增 `update_user_impression` 工具，模型可以直接调用工具写入称呼/关系/印象/态度/爱好
- 该工具支持更新群里的其他成员（QQ 号必须是本群已经记录过的成员），补齐了群成员信息只能读不能写的缺口
- 放宽状态块解析：兼容全角方括号、中文键名、拆成多个方括号、逐行列表；解析失败会打 warning
- 写入改为原子写 + 异步锁，避免并发覆盖与写坏文件；数据损坏时自动备份
- 动态状态改走 `extra_user_content_parts`，静态规则追加到 system_prompt 末尾
- 请求前清理会话历史里残留的状态块，避免模型看到自己以前输出的块
- 数据目录改用官方 API `get_astrbot_data_path()`，启动时打印绝对路径

指令侧不变：`set_relation`、`set_impression`、`set_attitude`、`set_interest`、`user_info`、`reset_info` 仍然是仅管理员可用。

# 支持

[帮助文档](https://astrbot.app)
