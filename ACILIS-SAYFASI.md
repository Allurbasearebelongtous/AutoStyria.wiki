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

Buna ek olarak, Generate dugmesi kondisyonlari oluşturacak ve bunları başlangıç ​​profilinize ekleyecektir.
Ornek veriyim, benim karakterimin başlangıç ​​profili yöneticide "DefaultParty" olarak ayarlı. Generate dugmesine bastigimda assagidaki kondisyonlari plugin  profilime yazdi. Bu kondisyonlar sizin normal bot durumunu etkilemez saat ve gunleri uymadigi surece.

![image](https://github.com/user-attachments/assets/cd1b4cfa-99d3-4636-9068-b31e4d3415d4)
![image](https://github.com/user-attachments/assets/e4a64470-1ca6-4e8d-a29e-fed5a4ecdf8b)


Sizin tarafınızdan yapılması gereken başka bir şey yok. Styria etkinliği ilerledikce, plugin gerekli olan kayit ve tamamlama gorevlerini halleder.

### EK AYARLAR

![image](https://github.com/user-attachments/assets/2d4d5f0a-96e7-45af-b25b-414b67e9c010)

- Ignore unequipping job item : Styria sona erdiğinde, eklenti iş elbisesinin çıkarılmasını görmezden gelir.
- Disable plug in : bu karakter için eklentiyi devre dışı birakir.
- disconnect after styria complete :  styria tamamlandığında, normalde baslangic profiline geri döner ve kaldığı yerden kasmaya  devam eder. Ancak, shard fatigue sürenizi yukseltmek istiyorsanız, bu secenegi kullanarak oyundan cikip geri girebilirsiniz.
- let plugin register for styrie :  eklentinin kendi başına, kayıt opkodları göndermesini istiyorsanız bunu tikli tutun. Bu şu anda yalnızca ISRO için çalışıyor çünkü diğer sro clientlarinda degilim. (eger bilen varsa soyleyin atariz onlari icine)

### BİLİNEN SORUNLAR
- Başlangıç ​​profilinizde parti eşleştirme kaydı aktifse, karakteriniz Styria'ya gidemez. Bunun nedeni, parti eşleştirmesi aktifse, iş kıyafetini giyememenizdir.
