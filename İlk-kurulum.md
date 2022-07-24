[kampyazilim.conf.example](https://github.com/lkdtr/kamp-yazilimi/blob/master/kampyazilim.conf.example) /opt/kampyazilim.conf altında kopyalanıp düzenlenir.

postgresql bağlantısı yapılır.

mevcut sürüm bağımlılıkları python3.7 kullandığı için [pyenv](https://github.com/pyenv/pyenv-installer) ile python3.7 kurulur.

super user oluşturulur. 
`python manage.py createsuperuser`

statik dosyalar oluşturulur.
`python manage.py collectstatic`

mevcut versiyon için migration a eklenmemiş tablo düzenlemeleri çalıştırılır
* `ALTER TABLE mudur_site ADD COLUMN update_accommodation_end_date TIMESTAMPTZ;`
* `ALTER TABLE mudur_textboxquestions ADD COLUMN is_visible BOOLEAN;`
* `ALTER TABLE userprofile_accommodation ADD COLUMN is_full BOOLEAN;`

Ülke ve şehir veritabanının içi doldurulur
`python manage.py cities_light`

proje çalışıtırılır
`python manage.py runserver`

geliştirme aşamasında çalıştırmak için
`python manage.py runserver --insecure`

