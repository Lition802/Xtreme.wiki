``` yaml
version: 1.6.7  #配置文件版本，请勿更改
unsafe:
  enable: false  #不安全模式，非必要不推荐开启
  ptr1: 0
  ptr2: 0
deathPunish:
  enable: false  #死亡惩罚是否开启
  scoreboard: money  #扣除的计分板
  count: 100  #每次扣除的金额
  message:
    moneyEnough: 您已死亡，扣除%money%金币
    moneyInsufficient: 您的余额不足，本次死亡惩罚已取消
autoClear:
  items:
    enable: true  #是否自动清理掉落物品
    timeout: 60   #清理间隔
    message:
      waiting: 还有%time%秒就要清理掉落物品了！！
      done: 掉落物品清理完成！
  mobs:
    enable: false  #是否自动清理生物
    timeout: 60   #清理间隔
    message:
      waiting: 还有%time%秒就要清理生物了！！
      done: 生物清理完成！
    keeps:  #保留的生物
    - cow
    - sheep
timer:
  enable: false  #定时任务是否开启
  cmds:
    say 114514: 30
offlineMoney:
  scoreboard: money  #离线储存的计分板
chat:
  enable: true    #聊天管理是否开启
  maxLength: 20   #聊天最大字数
  dirty:   #屏蔽词
    草: 0
    nmsl: 1
    操: 2
  message: 不要说脏话哦
itemdb:
  enable: true  #查看手中物品信息
ban:
  blackbe:
    enable: true   #云黑功能是否开启
    messsage: 对不起，您在云端黑名单中，不能在此服务器游玩
  localBan:
    enable: true   #本地Ban功能是否开启
    messsage: 对不起，您在服务器黑名单中，不能在此服务器游玩
    hackers:  #黑名单列表
    - steve
pay:
  enable: true   #转账功能是否开启
  rate: 5   #汇率(已废弃)
  message:
    moneyEnough: 成功向%playername%转账%money%金币!
    moneyInsufficient: 您的余额不足!
  scoreboard: money   #转账的计分板
hitokoto:
  enable: true   #进服欢迎是否开启
  joinMessage:
  - >
    欢迎加入服务器,%playername%
  - >
    现在是%time%
  - >
    %hitokoto%
menu:
  enable: true  #菜单功能是否开启
  itemid: 391   #打开菜单的物品id，可以使用/itemdb查看
balance:
  enable: true  #是否开启余额查询
  command: mymoney  #查询命令
  scoreboard: money  #查询的计分板
  message: 您的余额为：%money%
sign:
  enable: true
  prize:
  - itemid: 1  #物品id，可以使用/itemdb查看
    itemaux: 0  #物品特殊值，暂时没有办法获取
    count: 1  #物品个数
  - itemid: 1
    itemaux: 0
    count: 1
  - itemid: 1
    itemaux: 0
    count: 1
  - itemid: 1
    itemaux: 0
    count: 1
  - itemid: 1
    itemaux: 0
    count: 1
  - itemid: 1
    itemaux: 0
    count: 1
  - itemid: 1
    itemaux: 0
    count: 1
  message:
    done: 签到成功！
    already: 你今天已经签到过了哦！
    wait: 你今天还没有签到哦，用/sign来签到吧
hunter:
  enable: false   #赏金猎人是否开启
  message: 击杀奖励%money%金币！
  scoreboard: money  #添加的计分板
tpa:
  enable: true   #tpa功能是否开启
home:
  enable: true   #home功能是否开启
  max: 5
back:
  enable: true   #back功能是否开启
  cost:
    enable: false   #back指令是否花费计分板数值
    money: 100    #每次扣除的数量
    scoreboard: money    #扣除的计分板
    message:
      moneyEnough: '[BACK] 成功返回死亡点!花费%money%金币'
      moneyInsufficient: '[BACK] 无法返回死亡点！您至少需要%money%金币'
tpp:
  enable: true
econadmin:
  enable: true     #快捷经济管理是否开启
  scoreboard: money     #管理的计分板

```