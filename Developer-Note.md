## Catatan untuk developer OpenkurSI

1. penambahan modul harus melalui branch baru, format nama branch modul_nama
2. setelah pengerjaan modul selesai dan selesai dites, merge dengan branch master
3. file-file migrasi database ada di branch migrations
4. penamaan file migrasi runner_keterangan_query.sql, ex: 001_init_db_openkursi.sql
5. format output json harus dengan format :

  `
  {
    "status"  : "ok"
    "data"    : [],
    "message" : "pesan sukses atau error muncul disini"
  }
 `