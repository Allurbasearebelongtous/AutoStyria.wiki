AutoStyria wiki ye hosgeldiniz

### GENEL BİLGİ
* AutoStyria, phBot’a Styria kaydını otomatikleştirmek için eklenebilecek bir eklentidir. Eklenti üç temel görevden oluşur:

* Hazırlık Görevi: Botun kasmayı bırakmasını, şehre dönmesini, partiden ayrılmasını, iş elbisesini giymesini ve ardından herhangi bir kasabadaki Arena NPC’sine yürümesini sağlar.

* Kayıt Görevi: Gerekli kayıt koşulları karşılandığında, bot Styria kaydını otomatik olarak gerçekleştirir.

* Tamamlama Görevi: Styria etkinliği sona erdiğinde, eklenti botu önceki profiline geri döndürür ve tekrar başlatır. Alternatif olarak, shard fatigue barını doldurmak amacıyla karakteri oyundan çıkarabilir (DC).

### Eklentiyi Ayarlama
- AutoStyria.py dosyasını indirip ..\PhBot\Plugins klasörüne yerleştirin.
- Bot penceresinde Plugins (Eklentiler) sekmesini açın ve AutoStyria eklentisini seçin.

![image](https://github.com/user-attachments/assets/e28e5eb8-56a3-4519-818d-429477b41200)

- Kendi yerel saatinize göre, Styria kayıt saatinin başlangıcını girin. Ayrıca Styria etkinliğinin düzenlendiği günleri seçin.

![image](https://github.com/user-attachments/assets/c472507a-cfb0-4e11-ba9d-434fecd186b8)

- Generate tuşuna tıklayın. Her şey doğru şekilde çalıştıysa, botun log penceresinde aşağıdaki gibi bir kayıt görmelisiniz:

![image](https://github.com/user-attachments/assets/95ffb38a-465d-42db-9c09-2298c2da238f)


"Preparation will start at..."
Burada dikkat edilmesi gereken önemli bir nokta var: Girdiğiniz "register at" saatinin tam 10 dakika öncesi, otomatik olarak hazırlık süresi olarak ayarlanır. Bu sayede kayıtlar açılır açılmaz zaman kaybetmeden kayıt yapılabilir. Bu nedenle doğru ve SRO’ya uygun bir kayıt saati girmeniz önemlidir.

![image](https://github.com/user-attachments/assets/ef517d3d-5761-4193-ace1-8ac5a664ae6b)

Generate tuşuna bastığınız anda, eklenti ilgili kondisyonları oluşturur ve bunları başlangıç profilinize otomatik olarak ekler.
Örneğin, başlangıç profilim yöneticide “DefaultParty” olarak ayarlıysa, aşağıdaki gibi kondisyonlar otomatik şekilde eklenir:

![image](https://github.com/user-attachments/assets/cd1b4cfa-99d3-4636-9068-b31e4d3415d4)
![image](https://github.com/user-attachments/assets/e4a64470-1ca6-4e8d-a29e-fed5a4ecdf8b)


Bu işlemler sonrasında sizin manuel olarak yapmanız gereken herhangi bir işlem kalmaz. Eklenti, etkinlik süresince gerekli kayıt ve tamamlama görevlerini kendisi yürütür.
### EK AYARLAR

![image](https://github.com/user-attachments/assets/2d4d5f0a-96e7-45af-b25b-414b67e9c010)

* Ignore unequipping job item: Styria sona erdiğinde iş elbisesinin çıkarılmasını görmezden gelir.

* Disable plugin: Bu karakter için eklentiyi devre dışı bırakır.

* Disconnect after Styria complete: Normalde, Styria sonrası bot eski profiline dönüp kaldığı yerden kasmaya devam eder. Ancak shard fatigue sürenizi yenilemek istiyorsanız, bu seçeneği işaretleyerek karakterin oyundan çıkmasını sağlayabilirsiniz.

* Let plugin register for Styria: Eklentinin kendi başına kayıt işlemlerini gerçekleştirmesini isterseniz bu seçeneği açık bırakın. Bu özellik yalnızca ISRO için geçerlidir; diğer SRO clientlarda test edilmemiştir. (Bilen varsa, diğer client op-kodlarını paylaşın, ekleyelim.)

### BİLİNEN SORUNLAR
* Başlangıç profilinizde parti eşleştirme kaydı aktifse, karakter Styria’ya gidemez. Çünkü bu durumda iş kıyafeti giyilemez.

* Eklenti, phBot’un 31.0.8 sürümünde çalışmamaktadır. Bunun nedeni, botun Python fonksiyonlarını doğru şekilde çağırmamasıdır.Eklenti, 31.0.1 sürümünde geliştirilmiş olup bilinen bir sorunu bulunmamaktadır. Yeni bir düzeltme gelene kadar, Python fonksiyon çağrılarında sorun yaşamayan bir sürüm kullanmanız önerilir.