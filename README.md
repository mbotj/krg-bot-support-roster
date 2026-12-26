# KRG BOT 全能机器人｜全能客服排班表

安排 Telegram 客服值班时，除了看人数，还要知道谁负责接手。选择日期和班次，填入 1 至 3 人的需求，表格会计算已排人数和缺口，提醒你检查主值缺失、重复排人和重复班次。

**[下载 Excel 表格](https://github.com/mbotj/krg-bot-support-roster/raw/refs/heads/main/roster.xlsx)**　[查看全能机器人功能与套餐](https://krgbot.com/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=roster)　[打开操作指南](https://krgbot.com/bots/support/guide)

## 排一周的班

1. 先约定统一时区和每个班次的起止时间。跨午夜按开始日期记。例如夜班从周一 22:00 到周二 06:00，登记在周一。
2. 每个日期、班次占一行。在 A 至 F 列依次填日期、班次、需到人数、主值和最多两名协同人员。请选择早班、中班、晚班、夜班或机动班。
3. 先处理「班次重复」和「人员重复」，再按「需补班」筛选。人员使用一致的内部代号。G 至 I 列自动计算。

| 示例 | 需求 | 主值 | 协同一 | 结果 | 应如何调整 |
| --- | ---: | --- | --- | --- | --- |
| 周一早班 | 2 | 甲 | 空白 | 需补班 | 补 1 人 |
| 周一中班 | 2 | 乙 | 乙 | 人员重复 | 改成两名不同的客服 |
| 周一晚班 | 1 | 空白 | 丙 | 需补班 | 人数已够，把丙改为主值 |

表内预留 42 行，检查同一行是否重复排人、同一日期是否重复建班。不同班次的时段重叠和休息间隔需要排班人另外核对。

## 接手前核对三件事

- 主值能否进入当前机器人的客服收件箱？由所有者核对已启用模块和岗位权限。
- 上一班未结事项有没有工单短号、下次回复时间和当前负责人？
- 接班人能否按短号找到正确会话并复述下一步？不要通过可能转发给客户的消息传递内部交接记录。

排班表不会给成员授权或发送通知。只在团队内部保存填写后的文件。

## 跨班客服交接示例

甲班 18:00 下班，乙班 18:00 开始。一位测试客户在 17:58 发来追问。把“谁回复”与“谁兜底”分开记录。

| 时间 | 主责 | 动作 |
| --- | --- | --- |
| 17:58 | 甲 | 记录已答内容、待查问题和约定回复时间 |
| 18:00 | 乙 | 定位原会话，确认接手后再答复 |
| 18:05 | 替补 | 若乙尚未确认，先与甲核对，再指定一人回复 |

复盘时检查客户收到几次答复、待办是否仍有负责人。排班表只保存内部会话代号。

[打开 KRG BOT 全能机器人上线自查](https://krgbot.com/bots/support/guide#self-check)

## 结合 KRG BOT 操作指南复核

[核对客服日常操作](https://krgbot.com/bots/support/guide#support-daily-guide)　·　[查看客服接待说明](https://krgbot.com/bots/support/guide#docs-support)

## 相关入口

[在 KRG BOT 开始创建全能机器人](https://krgbot.com/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=roster#clone)　[16 种语言的产品手册](https://github.com/mbotj/telegram-all-in-one-bot-guide)
