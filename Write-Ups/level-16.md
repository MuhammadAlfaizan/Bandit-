## Bandit Level 16

## Tujuan

Submit password yang didapat pada level sebelumnya ke dalam port di localhost antara 31000-32000.

## Langkah

1. Periksa port apa saja yang terbuka dalam rentang 31000-32000 di host.

```bash
nmap -sT -p 31000-32000 127.0.0.1
```

2. Periksa satu-satu port yang tersedia, lalu masukkan password jika berhasil connect.

```bash
openssl s_client -connect localhost:31790
```

3. Jika muncul KeyUpdate saat submit password, tambahkan `-nocommands` saat connect supaya password tidak dibaca sebagai perintah.

```bash
openssl s_client -connect localhost:31790 -nocommands
```

4. Salin kode private key yang ditemukan.
5. Buat file baru, masukkan kodenya ke dalam file tersebut.
6. Keluar dari `bandit16`.

```bash
exit
```

7. Masuk ke `bandit17` menggunakan key yang sudah dibuat.

```bash
ssh -i <nama-file-key> bandit17@bandit.labs.overthewire.org -p 2220
```

## Yang kupelajari

1. Mencari port yang mendukung SSL/TLS dalam rentang tertentu.
2. Menggunakan `-nocommands` untuk mengatasi password yang dibaca sebagai perintah.
