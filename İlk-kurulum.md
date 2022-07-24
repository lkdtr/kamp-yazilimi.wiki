[kampyazilim.conf.example](https://github.com/lkdtr/kamp-yazilimi/blob/master/kampyazilim.conf.example) /opt/kampyazilim.conf altında kopyalanıp düzenlenir.

postgresql bağlantısı yapılır.

super user oluşturulur. 
`python manage.py createsuperuser`

statik dosyalar oluşturulur.
`python manage.py collectstatic`

proje çalışıtırılır
`python manage.py runserver`