# Eklenti Gereksinimleri
* MyBB 1.6 veya 1.8 sürümüne sahip bir foruma ihtiyacınız var
* PluginLibrary eklentisine ihtiyacınız var. (MyBB 1.8 için uyumlu olan [PluginLibrary](https://github.com/SimurgTR/MyBB-1.8-Plugin-Library))
* [cURL](https://tr.wikipedia.org/wiki/CURL) eklentisinin sunucunuzda kurulu olması gerekiyor.[https protokolü](http://unitstep.net/blog/2009/05/05/using-curl-in-php-to-access-https-ssltls-protected-sites/) aktif ve destekliyor vaziyette olmalıdır. Sunucuzda **443** port'un **kesinlikle açık olması gerekiyor.** Çünkü, Facebook uygulamalarını sunarken * *SSL** kullanmaktadır bundan dolayı verileri doğru alabilmek için 443 portu açık olması gerekmektedir. 

# 443 Portunu Aktifliğini Kontrol Et

Eklenti gereksinimleri kısmında belirtiğimiz gibi sunucunuzda, hostinginizde 443 portunun açık olması gerekiyor aksi takdirde eklenti düzgün çalışamaz, kurulumunu yapamazsınız. 443 portunu açık olup olmadığını sunucu sağlayıcınıza sorarak öğrenebilirsiniz.

# 1. Facebook Uygulaması
Eklentimizi kurmadan önce bir adet facebook uygulaması oluşturmamız gerekiyor. Bu uygulamayı oluştururken adımları dikkatli ve eksiksiz yapmanız önem arz etmektedir.
## 1.Adım Uygulama Oluşturma
Şu [linke tıklayın](https://developers.facebook.com/apps) ve açılan pencerede **Apps** kısmına tıklayın.

![facebook-1](https://camo.githubusercontent.com/f11098d035233d752873119549cdfe62d4130997/687474703a2f2f692e696d6775722e636f6d2f39366c676664642e706e67)

**Create New App** seçeneğini seçin.

![facebook-2](https://camo.githubusercontent.com/fad2187e7673a47c5ba2b72f2c6bc3cfe4fc7220/687474703a2f2f692e696d6775722e636f6d2f7a374346416f722e706e67)

Bu kısımda display name bölümüne uygulamamızın adını yazıyoruz. Bu isim kullanıcılara gözükecek kısımdır.Dikkatli ve düzgün bir uygulama adı girmeniz önem arz etmektedir.Namespace kısmına ise uygulamanıza ikinci bir isim giriyorsunuz ve ilk isimle **aynı olmamak** kaydıyla.

Bu işlemi yaptıktan sonra Facebook sizden resim doğrulaması isteyecektir.Doğrulamayı yapıp devam edin.

![facebook-3](https://camo.githubusercontent.com/4d2e148cf3cb3f27e1abfb4c3ab4177b10acff33/687474703a2f2f692e696d6775722e636f6d2f614441415263352e706e67)

Uygulamanız yaklaşık 1-5 dakika arasında oluşturalacaktır. Oluştuğunda görüntüsü aşağıda ki gibi olacaktır.

![facebook-4](https://camo.githubusercontent.com/976b7f0a9d76a65c5230d4185b374ef9c0dc051f/687474703a2f2f692e696d6775722e636f6d2f3134394d6e516c2e706e67)

## 2.Uygulamayı Aktif Etme ve Plartform Seçimi

Uygulamamızı oluşturduk, bu uygulama için gerekli olan ayarlarımızı yapılandıracağız ve çalışabilmesi içinde bir plartform seçeceğiz. Sol tarafta yer alan **Settings**'e tıklayın. **Add Plartform** butonuna tıklayın ve açılan pencereden **Website** seçeneğini seçin.

![facebook-5](https://camo.githubusercontent.com/bc472935f1e67a87aae32c0a4acbac846caac412/687474703a2f2f692e696d6775722e636f6d2f3667714b4837632e706e67)

Bu işlemi yaptıktan sonra sizden bir takım bilgiler isteyecektir. **Site URL** kısmına site adresinizi, **without** olarak seçip kaydedin. Slash kullanmayın url adresinizde. **Mobile Site URL** adresinede var ise mobil adresinizi yazın yoksa eğer direkt site adresiniz www ve slash olmadan kaydedin. Daha sonra **Save Changes** butonuna tıklayarak bu kısmın ayarlarını kaydedin.

## 3.Basit Uygulama Ayarlarını Yapılandırma

Üst taraftaki adımları doğru yaptıysanız eğer uygulamamız için basit birkaç ayar yapılandıracağız. Sol menüde yer alan **Settings** yazısına tıklayalım ve açılan pencerede **Basic** kısmında ki verileri dolduralım.

> Display name: İstediğiniz bir isim, ne istiyorsanız onu giriniz.

> Namespace: Aynı şekilde ne istiyorsanız onu girin.

> Contact Email: Aynı şekilde.

> App Domains: Bu kısma site adresiniz yazıyorsunuz ve http:// yazısını girmenize gerek yok. Örnek (www.siteadresiniz.com)

Bu ayarları yapılandırdıktan sonra **Save Changes** butonuna tıklayın. Hemen alt kısmında yer alan **Advanced (Gelişmiş)** linkine tıklayın. Bu kısımda **OAuth** kısmını bulun ve On/Off yaparak ayarlarınızı yapın.Eklenti için gerekli olan ayarlar aşağıda ki gibidir. 

![facebook-6](https://camo.githubusercontent.com/759c1220985aeff9d79aaa4081fa5f17287cdae6/687474703a2f2f692e696d6775722e636f6d2f323053776d497a2e706e67)

Bu ayarlarınızıda yaptıktan sonra Redirect Url kısmını ayarlamanıza gerek yok, otomatik olarak uygulamanız görecektir.Ayarlarımızı kaydedip devam ediyoruz.

## 4. Uygulamayı Aktif Etme

Sol tarafta yer alan **Status & Review** yazısına tıklayın ve açılan pencerede (Do you want to make this app and all its live features available to the general public?) yazan kısımda ki yere **Yes (Evet)** diyerek uygulamanızı aktif edin.

# 2. Eklenti Dosyalarını Sitenize Yükleyin
[Buradan](https://github.com/SimurgTR/MyBB-1.8-Facebook-Ile-Baglan-Eklentisi-Turkce-v2.3/archive/master.zip) eklenti dosyalarını indirin. İndirdiğiniz rar dosyasını uygun bir yere çıkartın ve dosyaları açın.

İçinden çıkan dosyaları readme.md ve license adlı dosyalar dışında geri kalan tüm dosyaları FTP'nize ana dizine (root) bölümüne yükleyiniz. Ana dizin sizde **public_html**, **www** ya da **httpdocs** olabilir. MyBB dosyaları nerede ise oraya atın.

# 3.Eklentiyi Kurma & Aktif Etme
Sitenizin **admin** paneline giriş yapın ve **Plugin Yönetimi** bölümüne girin ve **Facebook ile Bağlan (2.3)** eklentisi Kur&Aktifleştir yazısına tıklayarak eklentiyi sitenize kurun.

![](http://i.hizliresim.com/qBpMrR.png)

# 4.Eklenti Ayarlarını Yapılandır

Eklentiyi aktif ettikten sonra **Forum Ayarları** kısmına girin açılan sayfanın en sonunda **Facebook İle Bağlan Eklenti Ayarları** bölümüne girin ve aşağıda ki resimde gösterdiğim alanı kendi uygulamanıza göre düzenleyip, kaydedin.

![](http://i.hizliresim.com/QMNBqy.png)

Bu bilgileri nereden öğrenebilirim diyorsanız **Status & Review** kısmından **APP ID** ve **APP Secret** kodlarınızı bulabilirsiniz. Eklentinin diğer ayarlarını yapılandırması size kalmıştır.

Kolay gelsin,
Simurg
https://www.huseyinkorbalta.com