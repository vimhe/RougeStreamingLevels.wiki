Welcome to the RougeStreamingLevels wiki!

# Early preparation for run project,There are two ways (choose one)

1. download example project and add plugin to project: https://github.com/vimhe/SpawnAI

2. Set Runtime Generation to "Dynamic"

![image](https://github.com/user-attachments/assets/a97d9a8c-2caa-4a06-8143-f99e706d718e)

# How to create a Roguelike level game content

## 1.Create a normal room level 

Create an art level with several logic levels configured as sublevels (Windows->Levels)

![image](https://github.com/user-attachments/assets/b04f1b56-d072-439c-8e94-3db478a80fbe)

![image](https://github.com/user-attachments/assets/c25e82d7-44ab-48e5-8453-5c04e0228538)

Art level : Art Content and Navigation (NavMeshBoundsVolume)
Logic level: PlayerStart, BP_GameRule(add logic component) 

![image](https://github.com/user-attachments/assets/6e4d8308-b147-4672-97ea-6cf0b09bf4d9)

### PassLevel logic component:

![image](https://github.com/user-attachments/assets/f5b7af14-9fb0-471f-8e1e-5d49a0c78a61)

Condition Type: Kill all enemies to pass the level
LevelPoint: The next level you can choose after passing the level

### EnemySpawn logic component

![image](https://github.com/user-attachments/assets/55b68f81-f564-4817-a952-667daf95470b)

https://github.com/vimhe/SpawnAI/wiki

## 2. Configure the difficulty and type of each room level

![image](https://github.com/user-attachments/assets/418eb2f0-1a0b-48fc-99f6-5732379b4882)

## 3. Configure chapter room flow

![image](https://github.com/user-attachments/assets/96a9a588-4a54-403b-bcd8-0a9fc3222249)

Enter Level : Set "BeginPlayCallStartLogic" true

![image](https://github.com/user-attachments/assets/de9d50cc-b223-44bd-92e5-6f00fb24a0d8)

* RoomPool: Room Type
* RoomNumber: Current sequence room number
* Select Room Grade : room Difficulty
* RandGroup: random sequence room
* NecessaryRoom: Necessary room type
* CheckNecessaryRoomNumber: Check necessary room type previous number 

![image](https://github.com/user-attachments/assets/6f0785d2-066b-4bed-ab13-225d589353ce)

## 4. Common level data

![image](https://github.com/user-attachments/assets/709b5991-154b-4424-997e-d8ee797093c9)


# SubSystem Documents:
  Spawn AI System: https://github.com/vimhe/SpawnAI/wiki
  Weapon System: https://github.com/vimhe/AdvancedWeaponSystem/wiki

# Version Update(2015/5/1)
  Advanced Enemy AI System: https://github.com/vimhe/AdvancedEnemyAI/wiki
  Camera System : https://github.com/vimhe/AdvancedCameraSystem/wiki
  Ability System: https://github.com/vimhe/AdvancedAbilitySystem/wiki


[Youtube](https://youtu.be/4HAdfBtjtBk)
