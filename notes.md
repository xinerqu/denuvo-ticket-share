# v1.6.9

## 中文

这一版主要是把界面和几个细节磨了一遍。

- 界面中英双语，右上角切换，默认跟系统语言走。
- 窗口能适应小屏了，低分辨率下按钮和列表不会被挤出去。
- 自动续期改成原地更新：每 20 分钟把你自己那条的时间往后推，不再新增条目，列表里显示「持续分享中」。退出前补续一次。
- 口令分享的暴力尝试锁定按机器隔离。别人输错口令，不会连累你这条被锁。
- 定向交换：分享时填一个想换的 AppID，只有能拿出那个游戏票据的人能取走，双向成交。
- 加了名额统计。24 小时内被 5 台不同机器导入并启动过，标「名额已满」，只是提示，不删条目，每个名额各自 24 小时后释放。
- 自动更新的强制校验补全了。服务端要求强制更新时按钮置灰并弹窗，SHA256 校验不通过不会替换。

## English

Mostly interface polish and a few details that had been bugging me.

- Bilingual UI with a language switch in the top right, following the system locale by default.
- The window now fits small screens; buttons and lists no longer get clipped on low resolutions.
- Auto-renewal updates your own entry in place every 20 minutes instead of posting a new one, so it reads as "sharing continuously." One last renewal on exit.
- Passphrase lockouts are now per machine. Someone else's failed guesses won't lock out your share.
- Swap mode: name an AppID you want, and only people who can offer that game's ticket can take yours. Both directions have to complete.
- Slot counting: 5 different machines importing and launching within 24 hours marks the entry "slots full." Informational only, nothing is deleted, and each slot frees up 24 hours after it was taken.
- Forced updates now enforce properly — greying out the update button with a dialog, and refusing to swap the exe if the SHA256 check fails.
