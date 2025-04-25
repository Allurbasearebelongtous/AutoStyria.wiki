AutoStyria wiki ye hosgeldiniz

### GENEL BILGI
AutoStyria, phbot'a styria kaydını otomatikleştirmek için eklenebilecek ek bir eklentidir.
Eklentinin 3 görevi vardır.
- Hazırlık gorevi: botun botlamayı bırakmasını, kasabaya dönmesini, partiden ayrılmasını ve iş eşyasını donatmasını ve ardından kasabalardan herhangi birindeki Arena NPC'sine yürümesini saglar.
- Kayıt: Kayıt koşulları karşılandığında, bot styria kaydını gönderebilir.
- Tamamlama: Styria etkinliği sona erdiğinde, plugin kasmaya devam etmek için önceki Profil e doner ve botu tekrar baslatir yada shard fatique barini doldurmak icin chari dc yapar.

### Eklentiyi Ayarlama
- AutoStyria.py dosyasını indirin ve ..\Phbot\Plugins klasörüne yerleştirin
- Bot penceresinde, eklentiler sekmesini seçin. ve AutoStyria'yı seçin

![image](https://github.com/user-attachments/assets/e28e5eb8-56a3-4519-818d-429477b41200)

- Styria'ya , yerel saatinize göre kayit saatinin basladigi zamani girin. Ayrıca styria etkinliğinin hangi günlerde düzenlendiğini seçin.

![image](https://github.com/user-attachments/assets/c472507a-cfb0-4e11-ba9d-434fecd186b8)

- Generate butonuna tıklayın. Her şey yolunda giderse, bot log penceresinde aşağıdaki logu görmelisiniz.

![image](https://github.com/user-attachments/assets/95ffb38a-465d-42db-9c09-2298c2da238f)


Eger "preparation will start at" denen yere  bakarsaniz, dikkat ettiyseniz, girdiginiz kayit (register at) saatinin 10 dakika oncesini gosteriyor. Bu sureyi hazirlik saati olarak plugin kendi ayarliyor. Bunun sebebi fazla zaman kaybetmeden, nezaman kayitlar acilirsa kayit olabilmen. Bu yuzden
 girdiginiz kayit (register at) saati cok onemli. kayit saatinin SRO ya uymasi gerek ki sorun cikmasin.

![image](https://github.com/user-attachments/assets/ef517d3d-5761-4193-ace1-8ac5a664ae6b)

Buna ek olarak, Generate butonu Conditionlari oluşturacak ve bunları başlangıç ​​profilinize ekleyecektir.
ornek veriyim, benim karakterimin başlangıç ​​profili yöneticide "DefaultParty" olarak ayarlı.Generate dugmesine bastigimda assagidaki conditionlar profilime yazildi.
![image](https://github.com/user-attachments/assets/cd1b4cfa-99d3-4636-9068-b31e4d3415d4)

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
