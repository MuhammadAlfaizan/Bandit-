## Bandit Level 2

## Tujuan

Membaca password yang tersimpan di dalam file yang bernama `--spaces in this filename--`.

## Langkah

1. Memeriksa daftar file.

```bash
ls
```

2. Membuka petunjuk penanganan spasi yang ada pada super user.
3. Membaca file dengan menggunakan tanda `./` yang sudah dipelajari sebelumnya, disertai penanganan spasi.

```bash
cat ./--spaces\ in\ this\ filename--
```

4. Password ditemukan.

## Yang kupelajari

1. Menggunakan tanda `\` sebelum spasi jika nama file terdapat spasi, supaya spasi tersebut tidak dianggap sebagai pemisah argumen.