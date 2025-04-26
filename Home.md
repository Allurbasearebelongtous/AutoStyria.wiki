Welcome to the AutoStyria wiki!

### INTRO
AutoStyria is an additional plugin that can be added to phbot to automate styria registration.
The plugin has 3 tasks.
- Preperation : ensuring the bot stops botting, returns town, leaves party and equips job item than walks to Arena NPC on any one of the town.
- Registration : Once the registration conditions are met, the bot can submit stria registration.
- Completion. : Once the styria event ends, bot can return back to previous training area to continue botting or disconnect to recover some shard fatique.

### Setting up the Plugin 
- download the AutoStyria.py file and place it into ..\Phbot\Plugins folder
- On the bot window, select plugins tab. and select AutoStyria 

![image](https://github.com/user-attachments/assets/e28e5eb8-56a3-4519-818d-429477b41200)

- enter the time when the registration to styria happens on your local time. Also select which days are the styria event held by your client. Im on Sro and i am connecting from UK so the styria registration  during DTS time it start at 22:00 on friday and saturday. 

![image](https://github.com/user-attachments/assets/c472507a-cfb0-4e11-ba9d-434fecd186b8)

- Click on Generate button. If all gone well, you should see the following log  in the bot log window.

![image](https://github.com/user-attachments/assets/95ffb38a-465d-42db-9c09-2298c2da238f)


Note that "preparation will start at" now shows 10 minutes before the time you entered. 

![image](https://github.com/user-attachments/assets/ef517d3d-5761-4193-ace1-8ac5a664ae6b)

In addition to this, generate button will generate preparation conditions and add them into your starting profile. 
So for my character, my starting profile is set to "DefaultParty" in manager.

![image](https://github.com/user-attachments/assets/cd1b4cfa-99d3-4636-9068-b31e4d3415d4)

Lets go to conditions and see whats showing!

![image](https://github.com/user-attachments/assets/e4a64470-1ca6-4e8d-a29e-fed5a4ecdf8b)

Once the above conditions met, bot will kick start the preperation and proceed with the rest of the tasks as they required.

There is nothing else should be done on your end. it should do the preperation, registration and completion tasks as the styria event progresses from registration to completion stages. Please note the registration step only works for ISRO at the moment unless someone can give me the op code for other clients...

### ADDITIONAL SETTINGS
![image](https://github.com/user-attachments/assets/2d4d5f0a-96e7-45af-b25b-414b67e9c010)

- Ignore unequipping job item : once the styria ends, plugin ignores unequipping the job item. this is usefull if you started the styria without the job suit and want to continue without unequpping the job item.
- Disable plug in : Self explanatory. activating this will disable the plug in for this character.
- disconnect after styria complete :  By default once the styria is complete, bot goes back to default profile and continues botting from where it stopped. However if you want to recover your shard fatique time, its recommended that you keep this active.
- let plugin register for styrie :  if you want the plugin to send registration opcodes on its own you can activate this. This only works for ISRO at the moment as i don't have the opcodes for other clients.

### KNOWN ISSUES
- If your starting profile has party matching registration active, your char won't be able to go to styria. this is because if you have a party matching active, you cannot equip the job dress.
- plugin doesn't work on 31.0.8. The reason for this is because bot is not calling python functions correctly. the plugin is developed on 31.0.1 and has no known issues. untill a bot fix, its recommended to use a version that doesn't have this python function callback problem

### FAQ

Q1: my char just waits in npc. how can i tell if it actually doing something?

A: plugin has 3 step tasks to complete. during each step you will get a validation log in chat window.for successful preparation, look for the following validation log entry

![image](https://github.com/user-attachments/assets/1070228d-716a-45a1-8ede-b0134aba34c2)
for successful registration, look for the following validation log entry.

![image](https://github.com/user-attachments/assets/ac5936c5-d22f-471c-91b9-035c888ed488)

for successful completion after styria ends, look for the following validation log entry. please note if you did not activate disconnect, you will get a different validation log entry. 

![image](https://github.com/user-attachments/assets/280d6b00-997e-4dda-8d83-a267fedfe96a)

Q2: Im getting this warning after the char walks to arena NPC. what does it mean?

![image](https://github.com/user-attachments/assets/b0d567f7-c79f-4d33-b7f9-5e309277f420)

A: If you haven't tick the following in plugin window, you will get this warning.

![image](https://github.com/user-attachments/assets/067ece21-343f-4143-960e-1531428af295)

Currently plug in only supports ISRO for auto registration because of this an option to not let bot to register automaticly added in.
if you need to untick this option, make sure to register the styria manually via manager. this can be done by selecting all the characters in the group,
right click on them and choosing Stria option.

Q3: im getting the following error why is that?  AutoStyria-plugin: 

❌ Invalid time format: '09:x0'. Expected format is HH:MM.

A: you getting this error because you are entering wrong time format in register at field. make sure you are using correct HH:MM format.

![image](https://github.com/user-attachments/assets/1d03e67a-c249-412e-acba-8d393de697be)

   
Q4: Im getting the following error  when I press generate button on plugin gui why is that?

AutoStyria-plugin: ❌ Your training profile is same as the AutoStyria profile! This profile should only be used by the plugin!

A: Asthe error states, you are using AutoStyria profile as a training profile. this profile should only be used by the AutoStyria plugin. make sure that you selected the correct training profile you normally use in bot.

![image](https://github.com/user-attachments/assets/c2d921ce-f5fc-4251-9105-bfbf37a9256e)

The preparation conditions will be added to your normal training profile once the Generate button pressed. When the preparation step begins, plugin will first check the condition on your training profile than swap your current profile to AutoStyria before leaving party, starting bot etc. The reason for this process is because, plugin should not modify your normal training profile other than the conditions it needs, so that you can continue from where you left of, without worrying something critical changed on your training profile.

Q5: im getting the following error when I press generate button on plugin gui why is that?

AutoStyria-plugin: ❌ No valid date is selected for Syria day 1

A: you need to select a valid 2 days from the plugin gui before pressing the button. 

![image](https://github.com/user-attachments/assets/c7190bfc-08b5-4ee1-af90-3684105d3fda)

Q6: My char doesn't wear any dress.

A: make sure there is a job dress in your inventory.

Q7: Yea mr genius! ofcourse i do have a job dress in my inventory but still doesn't wear it.

A:  Make sure there are no more than 1 job dress in your inventory. Also make sure the job dress needs to be same eu/ch type as your char and the job level of the dress is not higher than your char's job level.

Q8: I can wear the job dress now! great but now it doesn't take it off after the Styria completes.

A: make sure "ignore unequpping job item" is not ticked in bot window. Also make sure there is enough space in your inventory.