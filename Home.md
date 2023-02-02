原地址：https://github.com/Paneedah/VMW-Balance-Packs/wiki

本WIKI是对维克的现代战争模组平衡包功能的基本阐释，但是平衡包所能做到的功能非常有限

---
可用参数调整内容：
- `enabled`：使用启用此武器
- `recoil`：枪械后坐力
- `damage`：枪械的伤害

而像开火速率、子弹下坠、每发子弹弹丸数、最大射击数等等只能使用VWM 2.0及拓展模组PWEM进行调整

---
所以，我们开始吧！

首先确保你生成了演示模板。启动游戏后进入单人游戏，然后使用指令 `/balancepack`就会在路径`%appdata%/.minecraft/balancepacks/default_pack.json`中生成默认模板文件。

---

**模板文件解析如下：**

```
{
  "packName": "default", //包名
  "version": "1.0",
  "packManagerVersion": "1.0",
  "globalParameters": {
    "damageMultiplier": 1.0, //伤害倍率
    "recoilMultiplier": 1.0 //后座率倍率
  },
  "gunConfigurations": [
    {
      "name": "exampleWeapon", //示例武器
      "enabled": true, //是否启用此武器
      "damage": 8.0, //伤害
      "recoil": 1.0 //后坐力
    }
  ],
  "categoryConfigurations": [
    {
      "group": "LONG_RANGE_RIFLES",  //远程步枪
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "SHOTGUN", //霰弹枪
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "HEAVY", //重型武器
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "RIFLES", //步枪
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "NONE", //无
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "SIDEARM", //随身武器
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    }
  ]
}
```