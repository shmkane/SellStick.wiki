# Why Sell Stick?

This plugin is a must have for **Factions**/**Drug**/**Skyblock** servers! With sell stick, players can quickly sell all the loot inside their chests!

### These can also be used as _**voting or donating rewards**_!

# What is Sell Stick?
Sell stick allows players to quickly **sell items inside a chest with just one click**! You can **fully customize everything!** 
* The Item Used
* The Amount of Uses / Infinite Uses
* The Display Name
* The Lores
* The Selling Price
* And Much More!

_Currently supporting all major versions of Factions: **FactionsUUID**, **MCore Factions**, **Legacy Factions**_

### [Click here for an example](https://i.gyazo.com/de58ebf2cfc296e3b10d7515527a02b8.mp4)

![](https://image.prntscr.com/image/cQ3WdReqRGur-DQS0k4Pxg.png)
![](https://image.prntscr.com/image/6mGwaXYbT6m6nIk3wgllOw.png)
![](https://image.prntscr.com/image/w1UWdaHnRbiFL14F0-rkFQ.png)


***

# The Setup

Here's how to get SellStick onto your server

1. **Stop** the server
2. Download **SellStick**!
3. Complain that it's not working, then realize you need [**Vault**](https://www.spigotmc.org/resources/vault.41918/)!
4. Download **FactionsUUID**/**MCore Factions**/**Legacy Factions**/**ASkyBlock**!
5. **Start** the server
6. Edit the **config.yml** to your liking _(See the next section for more info)_
7. Edit the **prices.yml** or your **essentials worth.yml** to your liking
8. Execute the command **/sellstick reload**
9. **That's it**. You're done. Do a happy dance or something now.


***

# The Config

This has been broken up and separated to make everything really easy to read and figure out.
```
####Sell Stick by shmkane###

#The name of the item - displayname. 
DisplayName: '&cSellStick'


#-----------------------------------------
#For any Materials, use https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html as a reference
#YES IT MATTERS HOW YOU TYPE IT IN
#PLEASE GO TO THAT LINK
#-----------------------------------------
#Use the above link to change this item from a stick to anything else
ItemType: STICK


#FACTIONS ONLY - Ignore if you dont use factions
#Do you only want people to be able to use the sellstick
#In their faction territory and wilderness?
#If true, only their territory and wilderness
#If false, they will be allowed to use it everywhere(Including safezone/warzone)
Only_In_Own_Territory: true


#The lore on the stick
#When they hover over it, what do they see
#Line 2 will always be the Finite or Infinite Lore
StickLore:
- '&c&lLeft&c click on a chest to sell items inside!' #line 1
#The Finite or Infinite lore will go here.
- '&cSellStick by &oshmkane'
#- '&cAdd more lines'
#- '&aLike this'


#If they have a Finite stick(non-infinite)
#Please try not to include any other numbers
#in this lore
FiniteLore: '&c%remaining% &fremaining uses'
#If they have an infinite stick, the lore
#This will be the 2nd line
InfiniteLore: '&4Infinite &cuses!'


#Messages sent to the palyer will be prefixed with this
MessagePrefix: '&6[&eSellStick&6] &e'


#When they sell the items what message should be displayed
#Use %price% for how much they gained
#use %balance% to show new balance
#use /n to make a new line
SellMessage: '&cYou sold items for &f%price% &cand now have &f%balance%'


#If they don't have permission to do something
NoPermissionMessage: '&cSorry, you don''t have permission for this!'


#If they try using the stick in an invalid territory. FACTIONS ONLY
InvalidTerritoryMessage: '&cYou can''t use sell stick outside your territory!'


#If the chest chest didnt have anything they could sell
#Meaning, if the items in the chest didnt appear in the Price.yml
NotWorthMessage: '&cNothing worth selling inside'


#What message is sent if they run out of uses?
BrokenStick: '&cYour sellstick broke!(Ran out of uses)'


#Do you want to use essentials worth.yml for your prices
#instead of my prices.yml?
#if so, enable this
UseEssentialsWorth: true


#That's it! If you have questions, ask on Spigot or GitHub.
#I typically respond faster on GitHub
#https://github.com/shmkane/SellStick
#https://www.spigotmc.org/resources/sell-stick.38119/
#You can also email me, shmkane@gmail.com (but I prefer you don't)
#just let me know in the subject it's regarding
#Sellstick or I may not repond :P

```

# The Prices

Here's an example prices.yml. I suggest changing these numbers up.
As you can see, you can either type the material name, or the item ID.
You can also add the item meta.
Example, STONE is NOT the same as STONE:1 but IS the same as '1' and IS the same as '1:0'
Use this yml to help you setup your file. There's a bunch of examples so it's really not too difficult to figure out
```
prices:
  SULPHUR: 1.02
  RED_ROSE: 0.76
  LEATHER: 2.13
  COOKED_BEEF: 0.01
  BONE: 5.0
  '1': 0.42
  STONE:2: 0.22
  STONE:3: 0.02
  '1:4': 0.01
  '1:5': 0.07
  '46': 1.08
```


***

# FAQ
> How do I change [whatever] of the sell stick?
**Go to the config.yml and change the [whatever] there**

> I'm getting an error when I click on the chest
**Do you have Factions/ASkyBlock installed? Do you have Vault installed?**

> Can you add [whatever] feature to the plugin?
****






