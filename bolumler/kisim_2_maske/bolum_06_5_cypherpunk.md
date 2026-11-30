# BÖLÜM 6.5: CYPHERPUNK YAZIŞMALARI VE GÖLGE MİMAR

**Zaman:** Ağustos - Ekim 2008  
**Mekân:** Londra / San Francisco / E-Posta Şifreleme Koridorları

---

Doğu Londra’daki çatı katında saat gecenin üçüydü. Dışarıda Thames nehrinden yükselen sis, pencerelere yapışmış gri bir perde gibi duruyordu.

Julian masasının üzerindeki iki ekranlı eski bilgisayarın başındaydı. İnternet bağlantısı üç ayrı kıtadaki anonim Tor köprülerinden geçiyor, her paket 2048-bit PGP anahtarıyla zırhlanıyordu. 

Julian artık Julian değildi. Bu ekranın karşısına geçtiğinde o bir hayaletti: **Satoshi Nakamoto**.

Forumda ve gizli kriptografi posta listesinde (*Cryptography Mailing List*) dünya çapında bir avuç anarşist matematikçi, şifreleme uzmanı ve siberpunk birikmişti. Onlar 1990'lardan beri aynı kutsal kâsenin peşindeydi: *Merkezi olmayan, devletlerin el koyamayacağı dijital nakit.*

Ama hepsi bir yerde duvara toslamıştı.  
David Chaum'un *DigiCash*'i bir şirkete bağlı olduğu için batmıştı.  
Adam Back'in *Hashcash*'i enflasyonu çözememişti.  
Nick Szabo'nun *Bit Gold*'u çift harcama (double-spending) sorununu merkezi bir hakem olmadan aşamamıştı.

Julian klavyeye uzandı. İlk e-postayı doğrudan İngiltere’deki Adam Back’e gönderdi:

```text
From: Satoshi Nakamoto <satoshin@gmx.com>
To: Adam Back <adam@cypherspace.org>
Date: Wed, 20 Aug 2008 16:33:09 +0100
Subject: Hashcash based P2P cash paper

Sayın Back,

Makalenizde bahsettiğiniz Hashcash mekanizmasını, merkezi bir zaman damgası 
sunucusuna ihtiyaç duymayan dağıtık bir P2P elektronik nakit sistemine 
entegre ettim. Ralph Merkle'ın ağaç yapıları ve iş kanıtı (proof-of-work) 
zinciri sayesinde çift harcama sorunu matematiksel olarak çözüldü. 

Sistem hiçbir üçüncü tarafa güven gerektirmiyor. 
Taslağı ekte incelemenize sunuyorum.

Saygılarımla,
Satoshi Nakamoto
```

Cevaplar günlerce gecikmeyle geliyordu. Çoğu akademisyen bu anonim Japon takma adlı yabancıyı ciddiye almamıştı. "Çift harcama merkeziyetsiz çözülemez" diyerek burun kıvırıyorlardı.

Ama tek bir adam farklıydı: **Hal Finney**.

Kaliforniya’da yaşayan, PGP şifreleme yazılımının kurucularından olan dahi mühendis Hal Finney, Julian’ın gönderdiği C++ kodunu açıp satır satır inceleyen ilk insandı.

Ekim ayının son günlerinde Hal’dan gelen şifreli mesaj ekranda belirdi:

```text
From: Hal Finney <hal@finney.org>
To: Satoshi Nakamoto <satoshin@gmx.com>
Subject: Re: Bitcoin P2P e-cash paper

Satoshi,

Bunu günlerdir inceliyorum. Çoğu insan ne yaptığını henüz anlamadı. 
Sen sadece bir ödeme sistemi tasarlamamışsın. Sen güveni, insanların 
tarih boyunca en çok suistimal ettiği o soyut kavramı, saf bir 
hesaplama gücü demokrasisine devretmişsin.

Eğer bu kod çalışırsa... Bankaların ve devletlerin bin yıllık 
para basma tekeli tarihe karışır. 

Ama sana bir dost tavsiyesi: Bu kodu başlattığın an, dünyanın 
en güçlü adamlarının hedef tahtasına oturacaksın. Kimliğini ne pahasına 
olursa olsun koru. Çünkü sistemi deviremezlerse, sistemin yaratıcısını 
ezmek için her şeyi yapacaklardır.

Ben seninle ilk düğümü çalıştırmaya hazırım.
```

Julian ekrandaki mesaja baktı. Hal Finney, Julian'ın arkasındaki hanedan savaşını bilmiyordu. Philip von Walburg'u, Lex Pecuniae anayasasını, 1444 köle kayıtlarını bilmiyordu. Hal saf bir idealistti.

Julian klavyeye dokundu, tek bir cümleyle yanıt verdi:

```text
Hal,

Kodu yazdım çünkü başka seçeneğim yoktu. 
Kimliğimi arayacaklar, biliyorum. Ama bulamayacaklar. 
Çünkü karşılarında bir insan değil, bir matematik bulacaklar. 
Ve hiç kimse bir matematik formülünü hapse atamaz.

31 Ekim'de listeye duyuruyorum.
```

Julian parmağını 'Gönder' tuşundan çekti. 

Gözleri masanın kenarındaki küçük aynaya kaydı. Gözlerinin altı uykusuzluktan morarmıştı. Artık geri dönüş yoktu. Hal Finney ile kurduğu bu gizli köprü, tarihin en büyük parasal isyanının ilk açık kıvılcımı olacaktı.
