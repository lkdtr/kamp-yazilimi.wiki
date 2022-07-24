# Abkayit / kamp yazılımı ilk kurulum aşamasında dikkat edilmesi gerekenler:


## Admin panelden yapılması gerekenler:

- Sites bölümünden yeni bir site eklemek aktifleştirmek. Siteyi eklerken etkinliğin adı, yılı, url'i,is_active=True, başvuru başlangıç bitiş, etkinlik başlangıç bitiş tarihleri belirtilmeli.
Ayrıca yine site eklerken tercih limiti kadar Kabul tarihi eklemek gerekiyor.
Kabul tarihi eklerken başlangıç ve bitiş tarihi, tercih sırası, For instuctor = True olursa eğitmenler için kabul tarihi, For Trainess =True olursa katılımcılardan geleceklerine dair teyit alınma tarihidir
REQUIRE_TRAINESS_APPROVE = False ise For Trainess =True olan bir Kabul tarihi olmamalı.
- Menüler kısmında solda navigation bar'da listelenecek butonlar belirlenir ve bu menülerin içerikleri. Her bir menü için sırayı belirtmek gerekiyor Menülerin html içerikleri "Contents" kısmında kaynak butonuna tıklanarak yapılır.
Sadece bir view's yönlendirme yapılacaksa: Örneğin katılım kayit için şöyle bir html olmalı: 


## Sistem bazlı yapılması gerekenler:

Projeyi çalıştırırken ABKURSKAYITDEBUG ortam değişkenini boş olmayan bir değere tanımlarsanız proje DEBUG ayarı True olarak çalışacaktır. DEBUG ayarının açık olması geliştirme ortamında projenin kullanıcıve statik dosyaların sunulmasını, hataları açıklayıcı şekilde gösterilmesini ve sql sorgularının istendiğinde takip edilebilmesini sağlamaktadır.

## Yapılandırma dosyasında yapılması gerekenler:

Login yetkisi olan bir kullanıcı ile db oluşurulmalı ve DB bölümünde bu bilgiler belirtilmeli

    [DB]
    host: 127.0.0.1
    port: 5432
    database: veritabaninin_adi 
    dbuser: veritabaninin_owner'ı (login yetkisi olmalı)
    pass: db_parola

\[DJANGO] sekmesi altında random karakterlerden oluşan uygulamanın güvenliği için kullanılan secret_key parametresi

    [DJANGO]
    secret_key: rastgele oluşturulmuş karakterler

settings.py içerisinde:

    COMMON_CONFIG_FILE: Yapilandirma dosyasının yolu
    EMAIL_FROM_ADDRESS: Sistemden gönderilecek maillerin hangi from adresinden gönderileceği
    PREFERENCE_LIMIT: Kurs tercih limiti
    ADDITION_PREFERENCE_LIMIT: Ek tercih limiti (ek tercih hakkı verilmeyecekse 0 olmalı.)
    ACCOMODATION_PREFERENCE_LIMIT: Konaklama tercih limiti
    TRANSPORTATION: Bu değişken eğitmenlerin ek bilgilerinde kullanılıyor. etkinliğe ulaşım seçenekleri
    REQUIRE_TRAINESS_APPROVE: Katılımcılar kabul edildikten sonra tekrar geleceği teyit ettirilecek mi? true: katılımcı onayı gerekiyor false: gerekmiyor

## Admin panelden yapılması gerekenler:

Sites bölümünden yeni bir site eklemek aktifleştirmek.
Siteyi eklerken etkinliğin adı, yılı, url'i,is_active=True, başvuru başlangıç bitiş, etkinlik başlangıç bitiş tarihleri belirtilmeli. Ayrıca yine site eklerken tercih limiti kadar Kabul tarihi eklemek gerekiyor.

Kabul tarihi eklerken başlangıç ve bitiş tarihi, tercih sırası, For instuctor = True olursa eğitmenler için kabul tarihi, For Trainess =True olursa katılımcılardan geleceklerine dair teyit alınma tarihidir REQUIRE_TRAINESS_APPROVE = False ise For Trainess =True olan bir Kabul tarihi olmamalı.

Menüler kısmında solda navigation bar'da listelenecek butonlar belirlenir ve bu menülerin içerikleri. Her bir menü için sırayı belirtmek gerekiyor Menülerin html içerikleri "Contents" kısmında kaynak butonuna tıklanarak yapılır. Sadece bir view's yönlendirme yapılacaksa: Örneğin katılım kayit için şöyle bir html olmalı:

   <script type="text/javascript">window.location.href="/accounts/kayit"</script>


# Yaşadığınız Şehir  Yapılandırılması : 
Profil ayarlarında **Yaşadığınız Şehir** Adlı bölümde, şehirlerin ülkeye göre listelenmesi için yapılması gerekenler : 

`python manage.py cities_light` adlı komutu çalıştırmanız gerekiyor.
