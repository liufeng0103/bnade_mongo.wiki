## 说明
战网开放了各类游戏的相关api，有星际2，魔兽世界，暗黑3等。通过这些api开发这么可以开发出相关有意思的应用，这里主要介绍国服魔兽世界的相关api

## 使用
1. api的使用都需要用到一个apikey, 可以到[战网开发者官网](https://dev.battle.net/)注册以及创建应用获取
2. 国服的api调用主页 https://api.battlenet.com.cn/  
查看安苏拍卖行数据的例子: https://api.battlenet.com.cn/wow/auction/data/安苏?apikey=xxxx
3. 下面是我总结的所有魔兽世界相关的api：

- 拍卖行数据文件地址和更新日期  
/wow/auction/data/{server}
- 物品信息  
/wow/item/{itemId}
- 物品分类  
/wow/data/item/classes
- 成就查询  
/wow/achievement/{achievementId}
- 服务器玩家的挑战排行  
/wow/challenge/{server}
- 所有服务器玩家的挑战排行  
/wow/challenge/region
/wow/arena/{server}/{size}/{name}
- 服务器玩家信息  
/wow/character/{server}/{player}
- 不知道跟物品啥有关  
/wow/item/set/{id}
- 服务器公会查询  
/wow/guild/{server}/{name}
/wow/leaderboard/{size}
- 估计跟地图探索有关  
/wow/quest/{id}
- 服务器状态  
/wow/realm/status
- 配方  
/wow/recipe/{spellId}
- 物品的描述  
/wow/spell/{spellid}
- 战场组  
/wow/data/battlegroups/
- 种族  
/wow/data/character/races
- 职业  
/wow/data/character/classes
- 玩家成就  
/wow/data/character/achievements
- 公会商人卖的东西  
/wow/data/guild/rewards
- 公会福利  
/wow/data/guild/perks
- 公会成就  
/wow/data/guild/achievements
- 所有雕文  
/wow/data/talents
- 宠物相关api  
/wow/data/pet/types
/wow/pet/
- 宠物技能  
/wow/pet/ability/{abilityid}
/wow/pet/species/{speciesId}
- 宠物属性值  
/wow/pet/stats/{speciesId} 
/pet/stats/848?breedId=5&level=25
- 获取所有坐骑信息  
/wow/mount/