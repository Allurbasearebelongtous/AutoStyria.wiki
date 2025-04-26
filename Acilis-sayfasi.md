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


### FAQ

S1: Karakterim sadece NPC'nin yanında bekliyor. Gerçekten bir şey yapıp yapmadığını nasıl anlayabilirim?

Cevap:
Eklenti, tamamlanması gereken 3 adımlı bir görev süreci yürütür. Her adımda, log penceresinde bir doğrulama mesajı göreceksiniz.
hazırlığın doğru bi şekilde yapıldığını doğrulamak için aşağıdaki mesajı gözleyin:

![image](https://github.com/user-attachments/assets/1070228d-716a-45a1-8ede-b0134aba34c2)

Kayıt aşamasının doğru bi şekilde yapıldığını doğrulamak için aşağıdaki mesajı gözleyin:

![image](https://github.com/user-attachments/assets/ac5936c5-d22f-471c-91b9-035c888ed488)

Styria tamamlandıktan sonra başarılı bir şekilde bitirdiğini doğrulamak için aşağıdaki mesajı gözleyin
Not: Eğer "disconnect" özelliğini aktif etmediyseniz farklı bir doğrulama mesajı göreceksiniz.

![image](https://github.com/user-attachments/assets/280d6b00-997e-4dda-8d83-a267fedfe96a)

S2: Karakterim arena NPC'sine yürüdükten sonra şu uyarıyı alıyorum. Ne anlama geliyor?

![image](https://github.com/user-attachments/assets/b0d567f7-c79f-4d33-b7f9-5e309277f420)

Cevap:
Eklenti penceresinde aşağıdaki seçeneği işaretlemediysen bu uyarıyı alırsın:

![image](https://github.com/user-attachments/assets/067ece21-343f-4143-960e-1531428af295)

Şu anda eklenti sadece iSRO sunucularında otomatik kayıt destekliyor.
Bu yüzden eklentiye otomatik kayıt yaptırmamak için bu seçenek eklendi.
Eğer bu seçeneği kaldırmak istiyorsanız, kayıt işlemini manager üzerinden elle yapmanız gerekiyor.
Bunun için grup içindeki tüm karakterleri seçip, sağ tıklayıp "Styria" seçeneğini kullanabilirsiniz.

S3: Şu hatayı alıyorum, neden?

AutoStyria-plugin: ❌ Invalid time format: '09:x0'. Expected format is HH:MM.

Cevap:
Bu hatayı alma sebebiniz "register at" kısmına yanlış zaman formatı girmiş olmanızdan dolayı.

![image](https://github.com/user-attachments/assets/1d03e67a-c249-412e-acba-8d393de697be)

   
Q4: Eklentide "Generate" butonuna bastığımda şu hatayı alıyorum, neden?

AutoStyria-plugin: ❌ Your training profile is same as the AutoStyria profile! This profile should only be used by the plugin!

Cevap:
Hata mesajında söylendiği gibi, AutoStyria profilini normal training profili olarak kullanıyorsunuz.
Bu profil sadece AutoStyria eklentisi tarafından kullanılmalıdır.
Botta, normalde kullandığınız profili seçtiğinizden emin ol.

![image](https://github.com/user-attachments/assets/c2d921ce-f5fc-4251-9105-bfbf37a9256e)

"Generate" tuşuna bastığınızda, eklenti bazı kondisyonları normal kullandığınız profile ekleyecektir.
Hazırlık başladığında eklenti, önce mevcut normal profiline attiğı kondisyonlara bakar, sonrada karakteri partiden çıkarma ve botu başlatma gibi işlemleri yapmadan önce profili "AutoStyria" profiline geçirir.
Bunun nedeni, normal profilinide kritik bir değişiklik yapmamak ve işlemler bittiğinde eskisi gibi kasılmanıza devam edebilmenizi sağlamaktır.

Q5: "Generate" tuşuna bastığımda şu hatayı alıyorum, neden?

AutoStyria-plugin: ❌ No valid date is selected for Syria day 1

Cevap:
tuşa basmadan önce eklenti de geçerli 2 gün seçmeniz gerekiyor

![image](https://github.com/user-attachments/assets/c7190bfc-08b5-4ee1-af90-3684105d3fda)

S6: Karakterim hiçbir kıyafet giymiyor.

Cevap:
Envanterinde bir job kıyafeti olduğundan emin ol.

S7: Tabii ki var bir job kıyafeti envanterimde, ama yine de giymiyor!

Cevap:
Envanterinde birden fazla job kıyafeti olmadığından emin ol.
Ayrıca kıyafetin karakterinin Avrupa/Çin (EU/CH) türüne uygun olduğundan ve kıyafet seviyesinin karakterinin meslek seviyesinden yüksek olmadığından emin ol.

S8: Artık kıyafeti giyiyor! Süper, ama Styria bitince çıkarmıyor.

Cevap:
Bot penceresinde "ignore unequipping job item" seçeneğinin işaretli olmadığından emin ol.
Ayrıca envanterinde boş yer olduğundan da emin ol.

