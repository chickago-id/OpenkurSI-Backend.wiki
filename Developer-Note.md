## Catatan untuk developer OpenkurSI

1. duplicate `src/resources/application.yml.example` menjadi `src/resource/application.yml`
2. rubah datasource sesuai config database Anda
3. penambahan modul harus melalui branch baru, format nama branch modul_nama
4. setelah pengerjaan modul selesai dan selesai dites, merge dengan branch master
5. file-file migrasi database ada di branch migrations
6. penamaan file migrasi runner_keterangan_query.sql, ex: 001_init_db_openkursi.sql
7. format output json harus dengan format :

  `
  {
    "status"  : "ok"
    "data"    : [],
    "message" : "pesan sukses atau error muncul disini"
  }
 `