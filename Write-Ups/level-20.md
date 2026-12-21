## Bandit Level 20

## Tujuan

Menggunakan setuid dengan menyambungkannya ke koneksi dengan port apa pun untuk mendapatkan password selanjutnya.

## Langkah

1. Cek apakah file setuid-nya ada.

```bash
ls -la
```

2. Buka terminal baru dan masuk ke `bandit20`.

```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220
```

3. Buat server lokal dalam mode listening.

```bash
nc -l -p 1234
```

4. Paste password yang didapat di level sebelumnya.
5. Kembali ke terminal lama, lalu gunakan setuid untuk menyambungkan ke server lokal yang sudah dibuat.

```bash
./suconnect 1234
```

6. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Membuat server lokal dengan `nc` dalam mode listening.
