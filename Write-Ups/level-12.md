## Bandit Level 12

## Tujuan

Mencari password dalam file yang sudah di compressed berkali kali

## Langkah

1. Membuat temp untuk menyimpan salinan file yang ingin didecompressed supaya jika salah bisa menyalin ulang file aslinya

```bash
mktemp -d
```

2. Salin file ke dalam direktori temp yang sudah dibuat

```bash
cp 
```

3. Masuk ke dalam direktori temp 

cd

baca isi file 

cat

Karena isi file merupakan hexdump maka decompressed file memakai perintah decompressed hex

xxd -r 

Periksa ulang format file yang sudah didekompressed

file

Lakukan dekompresi ulang sesuai dengan format file

xxd -r

bzip2 -d

gunzip 

tar -xf

## Yang kupelajari

1. Dekompresi file dalam format tar,hex,bzip2,gzip
2. Membuat dir temp 
3. Mengganti nama file
4. Memindahkan dan menyalin file