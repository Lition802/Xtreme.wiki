``` yaml
version: 1.6.7
unsafe:
  enable: false
  ptr1: 0
  ptr2: 0
  ptr3: 0
deathPunish:
  enable: false
  scoreboard: money
  count: 100
  message:
    moneyEnough: 您已死亡，扣除%money%金币
    moneyInsufficient: 您的余额不足，本次死亡惩罚已取消
autoClear:
  items:
    enable: true
    timeout: 60
    message:
      waiting: 还有%time%秒就要清理掉落物品了！！
      done: 掉落物品清理完成！
  mobs:
    enable: false
    timeout: 60
    message:
      waiting: 还有%time%秒就要清理生物了！！
      done: 生物清理完成！
    keeps:
    - cow
    - sheep
timer:
  enable: false
  cmds:
    say 114514: 30
offlineMoney:
  scoreboard: money
chat:
  enable: true
  maxLength: 20
  dirty:
    草: 0
    nmsl: 1
    操: 2
  message: 不要说脏话哦
itemdb:
  enable: true
ban:
  blackbe:
    enable: true
    messsage: 对不起，您在云端黑名单中，不能在此服务器游玩
  localBan:
    enable: true
    messsage: 对不起，您在服务器黑名单中，不能在此服务器游玩
    hackers:
    - steve
pay:
  enable: true
  rate: 5
  message:
    moneyEnough: 成功向%playername%转账%money%金币!
    moneyInsufficient: 您的余额不足!
  scoreboard: money
hitokoto:
  enable: true
  joinMessage:
  - >
    欢迎加入服务器,%playername%
  - >
    现在是%time%
  - >
    %hitokoto%
menu:
  enable: true
  itemid: 391
balance:
  enable: true
  command: mymoney
  scoreboard: money
  message: 您的余额为：%money%
sign:
  enable: true
  prize:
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
  - itemid: 1
    itemaux: 0
    count: 1
  message:
    done: 签到成功！
    already: 你今天已经签到过了哦！
    wait: 你今天还没有签到哦，用/sign来签到吧
hunter:
  enable: false
  message: 击杀奖励%money%金币！
  scoreboard: money
hideSeed:
  enable: true
  seed: 114514
tpa:
  enable: true
home:
  enable: true
  max: 5
back:
  enable: true
  cost:
    enable: false
    money: 100
    scoreboard: money
    message:
      moneyEnough: '[BACK] 成功返回死亡点!花费%money%金币'
      moneyInsufficient: '[BACK] 无法返回死亡点！您至少需要%money%金币'
tpp:
  enable: true
econadmin:
  enable: true
  scoreboard: money

```