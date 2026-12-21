## Bandit Level 15

## Tujuan

Memasukkan password yang didapat pada level sebelumnya ke dalam port 30001 menggunakan enkripsi TLS/SSL pada localhost.

## Langkah

1. Masuk ke port 30001 menggunakan enkripsi TLS/SSL sebagai client.

```bash
openssl s_client -connect localhost:30001
```

2. Masukkan password yang didapat pada level sebelumnya.
3. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Masuk ke server menggunakan `openssl` sebagai client dari localhost.
