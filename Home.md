<h1><b>NESNE TAKİP ALGORTİMALARININ KIYASLANMASI</b></h1>
<b>1- NESNE TAKİP(OBJECT TRACKING) </b>
<br></br>

<p>Nesne takibi, bir dizi video karesi boyunca hareket eden nesneleri izlemeyi amaçlayan bilgisayar görüşü içindeki bir disiplindir. Nesneler genellikle insanlardır, ancak aynı zamanda hayvanlar, araçlar veya futbol maçındaki top gibi diğer ilgi çekici nesneler de olabilir[1].</p>
<img src="https://camo.githubusercontent.com/44eb7ce6d8881eef99e266e414b83aefb4ab7cca/68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f526779717670734a456265674843566230382f67697068792e676966">
<br></br>
<p>Nesne
takibi yöntemleri temel olarak 3 kategoriye ayrılır. Bunlar
sırasıyla nokta tabanlı, çekirdek tabanlı ve siluet tabanlı
yöntemlerdir[2].  </p>
<p>Nokta takip yönteminde takip edilecek nesne noktalar ile
ifade edilir. Bu noktaların bir sonraki imgedeki konumları ve
birbirlerine olan uzaklıkları gibi verilerin sonraki gelen
video çerçevesinde de birbirine paralel olması beklenir. Bu
bilgilerden yola çıkılarak nesne takibi sağlanır. Bu yöntemde
temel amaç nesnenin video çerçevesi içinde tespit edilmesi
ve bir önceki çerçevede kullanılan nokta benzerliklerin
hesaplamasıdır. Bu yöntem deterministik ve istatistiksel
yöntemler olarak ta kendi içinde alt sınıflandırmalar
içermektedir. Nokta takibi yöntemlerinde en yaygın kullanılan
yöntemlerden birisi kalman filtresidir. Bu yöntem nesnenin
Gaussian dağılıma sahip durum değişkenleri yardımıyla
videodaki bir sonraki gelen çerçevede nesne konumunu
tahmin etmektedir. Kalman filtresi basit ve hızlı olma
açısından gerçek zamanlı nesne takip uygulamalarında
kullanıma uygundur. Durum değişkenleri Gaussian
dağılımına sahip olmayan sistemlerde kalman filtresi
başarısız olabilmektedir. Bu tür problemlerin giderilmesi
için parçacık filtresi yöntemi geliştirilmiştir. Parçacık filtresi
olasılıksal yönteme dayanmaktadır. Bu yöntemin en büyük
avantajı doğrusal olmayan ve çoklu dağılıma sahip
sistemlerde çalışabilmesidir[2].</p>
<p>Çekirdek tabanlı yöntemlerde bir geometrik şekil
yardımıyla takip edilecek nesne çerçevelenir. Bu çerçeve
içerisinde bulunan nesne parçasının anlamlı bilgileri
hesaplanarak başlangıçtaki şekil yardımıyla nesne takip
edilir. Bu yöntemde nesnenin şeklinden ziyade kullanılan
geometrik şeklin içerisinde bulunan nesne bilgilerinin
çıkarılması yeterli olabilmektedir. Bu şekil içinde bulunan
piksellerin hesaplanan olasılık yoğunluk bilgileri veya
histogram özellikleri gibi bilgileri sonraki video
çerçevelerinde takip edilebilmektedir[2].</p>
<p>Siluet tabanlı yöntemler genellikle takip edilen nesnenin
insan ya da hayvan gibi belli bir geometrik şekille ifade
edilemediği durumlarda kullanılır. Bu yöntemin temel amacı
nesneyi tanımlayacak kenar bilgisi ya da şekil bilgisi
çıkartılarak sonraki imgelerde bu bilgiyi aramaktır. Bu
yöntem şekil değişikliğine karşı oldukça hassas olmaktadır[2].</p>
<p>Çekirdek ve siluet tabanlı yöntemler kıyaslandığında,
çekirdek tabanlı yöntemlerin daha düşük işlem zamanına ve
daha yüksek başarı oranlarına sahip oldukları görülmektedir.
Bu sebepten dolayı çalışmalarda çekirdek tabanı yöntemler
geniş bir kullanım alanına sahiptir. Nokta tabanlı yöntemler
diğer yöntemlere oranla daha düşük işlem zamanına sahip
olmakla birlikte daha düşük başarı oranına sahiptirler. Literatürde nesne takibi için yaygın olarak kullanılan
yöntemler aşağıdaki tabloda gösterilmiştir [2].</p>
<img src="https://github.com/MERVEAKCAKAYA/MosseImages/blob/main/1.PNG?raw=true"></img>
<br></br>
<p>Aşağıda Nesne Takip Algoritmalarının çeşitleri verilmiştir.</p>
<p><b>1- Yoğun Optik Akış :</b> Bu algoritmalar, bir video karesindeki her pikselin hareket vektörünü tahmin etmeye yardımcı olur[3].</p>
<p><b>2- Seyrek Optik Akış :</b> Kanade-Lucas-Tomashi (KLT) özellik izleyicisi gibi bu algoritmalar, bir görüntüdeki birkaç özellik noktasının konumunu izler[3].</p>
<p><b>3- Kalman Filtreleme :</b> Önceki hareket bilgilerine dayalı olarak hareketli bir nesnenin konumunu tahmin etmek için kullanılan çok popüler bir sinyal işleme algoritması[3].</p>
<p><b>4- Meanshift ve Camshift :</b> Bunlar, bir yoğunluk fonksiyonunun maksimumlarını bulmak için kullanılan algoritmalardır. İzleme için de kullanılırlar[3].</p>
<p><b>5- Tek Nesne İzleyiciler :</b> Bu izleyici sınıfında, ilk kare, izlemek istediğimiz nesnenin konumunu belirtmek için bir dikdörtgen kullanılarak işaretlenir. Nesne daha sonra izleme algoritması kullanılarak sonraki karelerde izlenir. Çoğu gerçek yaşam uygulamasında, bu izleyiciler bir nesne detektörü ile birlikte kullanılır.[3].</p>
<p><b>6- Çoklu Nesne İzleyiciler :</b> Hızlı bir nesne algılayıcımız olduğu durumlarda, her çerçevede birden çok nesneyi algılamak ve ardından bir çerçevedeki hangi dikdörtgenin sonraki çerçevedeki bir dikdörtgene karşılık geldiğini belirleyen bir izleme algoritması çalıştırmak mantıklıdır[3].</p>
<b>2- NESNE TAKİP(OBJECT TRACKING) VE NESNE TESPİT(OBJECT DETECTION) KARŞILAŞTIRILMASI</b>
<br></br>
<p><b>1- Takip, Tespitten Daha Hızlıdır : </b>Genellikle izleme algoritmaları, algılama algoritmalarından daha hızlıdır. Nedeni basit. Önceki karede tespit edilen bir nesneyi izlerken, nesnenin görünümü hakkında çok şey bilirsiniz. Ayrıca önceki karedeki konumu ve hareketinin yönünü ve hızını da biliyorsunuz. Böylece, bir sonraki karede, nesnenin sonraki karedeki konumunu tahmin etmek için tüm bu bilgileri kullanabilir ve nesneyi doğru bir şekilde bulmak için nesnenin beklenen konumu etrafında küçük bir arama yapabilirsiniz.  Neden nesneyi ilk karede algılayıp daha sonra izlemiyoruz? İzlemenin sahip olduğu ekstra bilgilerden faydalandığı doğrudur, ancak bir nesnenin uzun bir süre boyunca bir engelin arkasına geçtiklerinde veya izleme algoritmasının yetişemeyeceği kadar hızlı hareket ettiklerinde de izini kaybedebilirsiniz. İzleme algoritmalarının hataları biriktirmesi de yaygındır ve nesneyi izleyen sınırlayıcı kutu, izlediği nesneden yavaşça uzaklaşır. İzleme algoritmalarıyla bu sorunları çözmek için, sık sık bir algılama algoritması çalıştırılır. Algılama algoritmaları, nesnenin çok sayıda örneği üzerinde eğitilir. Bu nedenle, nesnenin genel sınıfı hakkında daha fazla bilgiye sahipler[3].</p>

<p><b>2- Tespit Hata Verdiğinde Takip Yardımcı Olur : </b>Bir videoda bir yüz dedektörü çalıştırıyorsanız ve kişinin yüzü bir nesne tarafından tıkanırsa, yüz dedektörü büyük olasılıkla başarısız olacaktır. Öte yandan, iyi bir izleme algoritması, bazı düzeydeki tıkanmaları idare edecektir[3].</p>

<b>3- NESNE TAKİP(OBJECT TRACKING) ALGORİTMALARI</b>
<br></br>
<p>Bu bölümde farklı Nesne Takip Algoritmalarını inceleyip, artıları ve eksiklerini belirteceğiz.</p>
<p><b>BOOSTING TAKİP ALGORİTMASI : </b>Bu takip algoritması, HAAR kademeli yüz dedektörünün dahili olarak kullandığı AdaBoost'un çevrimiçi bir sürümüne dayanmaktadır. Bu sınıflandırıcı, nesnenin olumlu ve olumsuz örnekleriyle çalışma zamanında eğitilmelidir. Kullanıcı (veya başka bir nesne algılama algoritması tarafından) tarafından sağlanan ilk sınırlayıcı kutu, nesne için olumlu bir örnek olarak alınır ve sınırlayıcı kutunun dışındaki birçok görüntü yaması arka plan olarak kabul edilir. Yeni bir çerçeve verildiğinde, sınıflandırıcı, önceki konumun mahallesindeki her pikselde çalıştırılır ve sınıflandırıcının puanı kaydedilir. Nesnenin yeni konumu, puanın maksimum olduğu yerdir. Şimdi sınıflandırıcı için bir pozitif örneğimiz daha var. Daha fazla çerçeve geldikçe, sınıflandırıcı bu ek verilerle güncellenir[3].</p>

<p><b>Artıları :</b> Bu algoritmanın artılarını bulmak oldukça zordur. Eski bir algoritma olduğundan pek fazla tercih edilmez.</p>

<p><b>Eksileri :</b> İzleme performansı çok kötüdür. İzlemenin ne zaman başarısız olduğunu güvenilir bir şekilde bilinemez.</p>

<p><b>MIL TAKİP ALGORİTMASI : </b>Bu takip algoritması, fikir olarak  BOOSTING algoritmasına benzer. En büyük fark, nesnenin yalnızca mevcut konumunu olumlu bir örnek olarak değerlendirmek yerine, birkaç potansiyel olumlu örnek oluşturmak için mevcut konumun etrafındaki küçük bir alana bakmasıdır. Bu kötü bir fikirdir çünkü bu “olumlu” örneklerin çoğunda nesne merkezde değildir.MIL algoritması burada devreye girer. MIL'de, olumlu ve olumsuz örnekler değil, olumlu ve olumsuz "bags" belirtirsiniz. Pozitif bag'teki görüntülerin toplanması tüm olumlu örnekler değildir. Bunun yerine, pozitif çantadaki yalnızca bir görüntünün olumlu bir örnek olması gerekir. Örneğimizde, pozitif bir torba nesnenin mevcut konumuna ortalanmış yamayı ve ayrıca etrafındaki küçük bir alan yamaları içerir. İzlenen nesnenin mevcut konumu doğru olmasa bile, mevcut konumun çevresinden alınan numuneler pozitif çantaya konduğunda, bu çantanın nesnenin güzel bir şekilde ortalandığı en az bir görüntü içermesi iyi bir olasılıktır[3].</p>

<p><b>Artıları :</b>Performansı oldukça iyi. BOOSTING takip algoritması kadar sürüklenmez ve kısmi tıkanma altında makul bir iş çıkarır. OpenCV 3.0 kullanıyorsanız, bu sizin için mevcut en iyi izleyici olabilir. Ancak daha yüksek bir sürüm kullanıyorsanız, KCF'yi düşünün[3].</p>

<p><b>Eksileri :</b> İzleme hatası güvenilir bir şekilde rapor edilmiyor. Tam oklüzyondan kurtulmaz[3]. </p>

<p><b>KFC TAKİP ALGORİTMASI : </b>Bu takip algoritması,Boosting ve MIL algoritmasında sunulan fikirlere dayanmaktadır.KCF, MIL algoritmasında kullanılan çoklu pozitif numunelerin büyük örtüşen bölgelere sahip olduğu gerçeğini kullanır. Bu örtüşen veriler, izlemeyi aynı anda daha hızlı ve daha doğru hale getirmek için bu izleyici tarafından kullanılan bazı güzel matematiksel özelliklere yol açar[3].</p>

<p><b>Artıları :</b>Doğruluk ve hız hem MIL'den daha iyidir hem de izleme arızasını BOOSTING ve MIL'den daha iyi rapor eder. OpenCV 3.1 ve üstünü kullanıyorsanız, çoğu uygulama için bunu kullanmanızı tavsiye edilir[3].</p>

<p><b>Eksileri :</b>Tam oklüzyondan kurtulmaz[3]. </p>

<p><b>TLD TAKİP ALGORİTMASI : </b>TLD, İzleme, öğrenme ve algılama anlamına gelir. Adından da anlaşılacağı gibi, bu izleyici uzun vadeli izleme görevini üç bileşene ayırır - (kısa vadeli) izleme, öğrenme ve algılama.Bu algoritmanın biraz etrafta atlama eğilimindedir. Örneğin, bir yayayı izliyorsanız ve olay yerinde başka yayalar varsa, bu izleyici bazen, izlemeyi planladığınızdan farklı bir yayayı geçici olarak izleyebilir. Olumlu tarafta, bu iz bir nesneyi daha büyük bir ölçekte, harekette ve kapanmada izliyor gibi görünüyor[3].</p>

<p><b>Artıları :</b>Birden çok çerçevede kapanma altında en iyi şekilde çalışır. Ayrıca, ölçek üzerindeki değişiklikleri en iyi şekilde izler[3].</p>

<p><b>Eksileri :</b>Pek çok yanlış pozitif, neredeyse kullanılamaz hale getiriyor[3]. </p>

<p><b>MEDIANFLOW TAKİP ALGORİTMASI : </b>Dahili olarak, bu algoritma nesneyi zamanda hem ileri hem de geri yönde izler ve bu iki yörünge arasındaki tutarsızlıkları ölçer. Bu ForwardBackward hatasını en aza indirmeyi, izleme hatalarını güvenilir bir şekilde tespit etmelerini ve video dizilerinde güvenilir yörüngeleri seçmelerini sağlar.

Yapılan testlerde, bu izleyicinin hareket öngörülebilir ve küçük olduğunda en iyi şekilde çalıştığını görülmüştür. Takip açıkça başarısız olduğunda bile devam eden diğer takip algoritmalarından farklı olarak, bu algoritma takibin ne zaman başarısız olduğunu bilir.[3].</p>

<p><b>Artıları :</b>Mükemmel izleme hatası raporlama. Hareket öngörülebilir olduğunda ve tıkanma olmadığında çok iyi çalışır[3].</p>

<p><b>Eksileri :</b>Büyük hareket halinde başarısız olur[3]. </p>

<p><b>MOSSE TAKİP ALGORİTMASI : </b>Tek bir çerçeve kullanılarak başlatıldığında kararlı korelasyon filtreleri üreten, nesne izleme için uyarlanabilir bir korelasyon kullanır. MOSSE takip algoritması; aydınlatma, ölçek, poz ve sert olmayan deformasyonlardaki değişikliklere karşı dayanıklıdır. Ayrıca, izleyicinin nesne yeniden göründüğünde kaldığı yerden duraklamasını ve kaldığı yerden devam etmesini sağlayan tepe-yan lob oranına dayalı olarak tıkanmayı da tespit eder. MOSSE algoritması ayrıca daha yüksek bir fps'de (450 fps ve hatta daha fazlası) çalışır. Olumlu yönlere eklemek için, uygulanması da çok kolaydır, diğer karmaşık izleyiciler kadar doğru ve çok daha hızlıdır. Ancak performans ölçeğinde derin öğrenmeye dayalı algortimaların gerisinde kalıyor[3].</p>

<p><b>CSRT TAKİP ALGORİTMASI : </b>Kanal ve Uzamsal Güvenilirlik (DCF-CSR) ile Ayrımcı Korelasyon Filtresinde, takip için çerçeveden seçilen bölgenin bir kısmına filtre desteğini ayarlamak için uzamsal güvenilirlik haritasını kullanıyoruz. Bu, seçilen bölgenin genişletilmesini ve yerelleştirilmesini ve dikdörtgen olmayan bölgelerin veya nesnelerin daha iyi izlenmesini sağlar. Yalnızca 2 standart özellik kullanır (HoG'ler ve Colornames). Aynı zamanda nispeten daha düşük bir fps'de (25 fps) çalışır, ancak nesne izleme için daha yüksek doğruluk sağlar[3].</p>
<b>3- NESNE TAKİP(OBJECT TRACKING) ALGORİTMALARININ KIYASLANMASI</b>
<br></br>
<p>Aşağıda Nesne Takip Algoritmalarının kıyaslanmasının daha net anlaşılması için bir örnek verilmiştir. Bu örnekte bir kameradan alınan görüntülerde algoritmalar çalıştırılmış ve birbirleri üzerindeki artı-eksileri tablolar halinde verilmiştir.</p>
<p>Figure 4. ve Figure 5.'te hareket halindeki bir motosiklet tarafından çekilmiştir. Bu görsellerden elde edilen veriye göre MEDIANFLOW algoritması izleme hedefini diğerleriyle karıştırdı.</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/b.PNG?raw=true"></img>
<p>Figure 6. ve Figure 7.'de hareket halindeki bir drone tarafından çekilmiştir. Takip hedefi göl kenarında kırmızı çatılı bir binaydı. Binanın ölçeği zamanla yavaşça değiştiği için MedianFlow algoritması oldukça iyi performans gösterdi.[4]</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/c.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/d.PNG?raw=true"></img>
<p>Figure 8.'de hareket halindeki bir drone tarafından çekilmiştir. Takip hedefi göl üzerindeki hızlı hareket eden teknedir. GOTURN harika sonuçlar elde etmiştir. Buna karşılık KCF ve Mosse hedefini çok erken kaybetmiştir.[4]</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/e.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/f.PNG?raw=true"></img>
<p>Aşağıdaki görseller hareket halindeki bisikletten elde edimiştir. Figure 10.'da hedef olan binayı yalnızca BOOSTING algoritması takip edebilmiştir.[4]</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/g.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/h.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/j.PNG?raw=true"></img>
<p>Alınan görüntüler neticesinde oluşturulmuş tablo verileri aşağıda gösterilmiştir. Dikey eksen, izleme doğruluğunu gösterir ve yatay eksen, tolere edilen eşiğin önceden tanımlanmış değerini temsil eder[4].</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a1.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a2.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a3.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a4.PNG?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/a5.PNG?raw=true"></img>
<p>Aşağıdaki tabloda görüntülerden elde edilen FPS(saniyedeki kare sayısı) oranları verilmiştir. Bu tabloya göre
ortalama 3776 FPS ile MOSSE, en hızlı izleyicidir. KCF, ortalama 175 FPS ile bir sonraki verimli izleyicidir. MedianFlow izleyici ayrıca 63 FPS'ye ulaşabilir. Sekiz izleyicinin tümü arasında, TLD en yavaş izleyicidir[4].  </p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/c1.PNG?raw=true"></img>
<p>İzleme kalitesi açısından, Tablo 3'teki sekiz algoritmanın tamamının doğruluk karşılaştırmasını özetlemektedir[4].
</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/c2.PNG?raw=true"></img>
<p>Sekiz algortimanın tümünün güçlü ve zayıf yönleri Tablo 4'te özetlenmiştir[4].</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/c3.PNG?raw=true"></img>
<p>Yukarıdaki örneği baz alarak bir özet yaparsak;</p>
<p>MedianFlow algoritması tutarlı ve yavaş değişen videoda iyi performans gösterir
diziler. Bununla birlikte, ara sıra tıkanma, çift yönlü bir anlaşma yapmasını engeller[4].</p>
<p>TLD, yüksek yanlış tespit oranına sahip yavaş bir algoritmadır, ancak arıza kurtarma durumunda iyi çalışır.
Özellikle TLD izleyici, tek bir yerden kaybolan bir hedefi izlemek için iyi bir seçimdir[4].</p>
<p>KCF algoritması, sıradan videolarda iyi performans gösterir(sabit boyutlu filtreler). 360 derecelik videoların ölçek değişikliği, bakış açısı değişikliği gibi özellikleri ve
deformasyon, KCF izleyiciyi kolayca iz kaybına götürür. Bu nedenle, yalnızca düz hedefleri izlemek için kullanılabilir[4].</p>
<p>Boost algoritması, izlemeyi algılamasa da 360 derecelik videolarda adil bir doğruluk elde eder.
Video dizisinde gösterildiği gibi yanlış bir hedefi izlemeye devam etti ve başarısız oldu[4].</p>
<p>CSRT algoritması, hedefi algıladığı için 360 derecelik videoları izlemek için iyi bir seçimdir. Yanı sıra hedef pencere boyutunu dinamik olarak ayarlayabilir. Bununla birlikte, geçici olarak ortadan kaybolan bir hedeften kurtulmakta hala zorlanıyor. Örnekte gösterildiği gibi hızlı hareket eden bir hedefi izler[4].</p>
<p>MIL algoritması, 360 derecelik videolardaki vakaların çoğunu düzgün bir şekilde ele alabilir. Zayıflığı
bakış açılarının değişmesinden kaynaklanan tıkanma sorunu. MIL algoritması, kurtarma konusunda başarısız olma eğilimindedir[4].</p>
<p>Yüksek hızlı talep veya büyük hareket içeren uygulamalar için MOSSE algoritması en iyi seçimdir.
İzleme hızı diğer algoritmalardan önemli ölçüde daha yüksek olduğundan, sabit boyutlu izleme penceresi
büyük ölçekli değişikliklere sahip video dizileri için bir sorun olabilir[4].</p>

<b>4- NESNE TAKİP(OBJECT TRACKING) ALGORİTMALARININ RASPBERRY Pİ4 ÜZERİNDE ÇALIŞTIRILMASI</b>
<br></br>
<p>Opencv-contrib kurulu Raspbian işletim sisteminde yukarıda bahsedilen algoritmaları çalıştırmadan önce kameranızın Raspberry Pİ4'e takılı olduğundan emin olunuz. track.py veya track2.py kodlarını istediğiniz dosya dizininin içerisine atınız. Kodların yer aldığı dosya dizinine giriniz ve terminali açınız</p>

<p><b>workon cv</b> komutunu girip opencv'yi aktif hale getiriniz.</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/2020-11-05-164903_1600x900_scrot.png?raw=true"></img>

<br></br>

<p><b>python track2.py</b> komutunu girip kodu Python2'de çalıştırınız.Açılan kamerada takip edilecek nesneyi dikdörtgen içerisine alıp space tuşuna basın. Takip işlemi başlamıştır.</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/2020-11-05-164927_1600x900_scrot.png?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/2020-11-05-164935_1600x900_scrot.png?raw=true"></img>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/2020-11-05-164956_1600x900_scrot.png?raw=true"></img>

<br></br>

<p>Kodu Python3'te çalıştırmayı da deneyebilirsiniz. Bunun için <b>python3 track2.py</b> komutunu girmeniz yeterli olacaktır.</p>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/2020-11-05-165033_1600x900_scrot.png?raw=true"></img>

<br></br>

<b>5- KAYNAKÇA</b>
<p>[1] https://missinglink.ai/guides/computer-vision/object-tracking-deep-learning/</p>
<p>[2] https://dergipark.org.tr/tr/download/article-file/384735</p>
<p>[3] https://www.learnopencv.com/object-tracking-using-opencv-cpp-python/</p>
<p>[4] file:///C:/Users/merve/Downloads/applsci-09-03336.pdf</p>



