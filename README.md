## 🌐 Tampilan Web Interface
<img width="1920" height="1080" alt="Screenshot 2026-03-14 232019" src="https://github.com/user-attachments/assets/ac03930e-2db1-47ae-96bf-d1e0da1fa7dd" />


### 1️⃣ Create

**Method:** `POST`  
**Endpoint:** `/ktp`

**Request Body:**
```json
{
  "nomorKtp": "20230140210",
  "namaLengkap": "Muhammad Rafa Pramudhita",
  "alamat": "Jalan ngawi, Desa joemokerto",
  "tanggalLahir": "2005-08-13",
  "jenisKelamin": "Laki-Laki"
}

```
Response Body (success):
```json
{
    "alamat": "Jalan ngawi, Desa joemokerto",
    "id": 1,
    "jenisKelamin": "Laki-Laki",
    "namaLengkap": "Muhammad Rafa Pramudhita",
    "nomorKtp": "20230140210",
    "tanggalLahir": "2005-08-13T00:00:00.000Z"
}

```
### 2️⃣ Update 

**Method:** `PUT`  
**Endpoint:** `/ktp/{id}`

**Request Body:**
```json
{
  "nomorKtp": "20230140210",
  "namaLengkap": "Muhammad Rafa Pramudhita",
  "alamat": "Serang (UPDATE)",
  "tanggalLahir": "2005-08-13",
  "jenisKelamin": "Laki-Laki"
}
```
Response Body (success):
```json
{
    "alamat": "Serang (UPDATE)",
    "id": 1,
    "jenisKelamin": "Laki-Laki",
    "namaLengkap": "Muhammad Rafa Pramudhita",
    "nomorKtp": "20230140210",
    "tanggalLahir": "2005-08-13T00:00:00.000Z"
}
```

### 3️⃣ Get

**Method:** `GET`

**Endpoint:** `/ktp`

**Response Body (success):**
```json
[
    {
        "alamat": "Serang",
        "id": 1,
        "jenisKelamin": "Laki-Laki",
        "namaLengkap": "Muhammad Rafa Pramudhita",
        "nomorKtp": "20230140233",
        "tanggalLahir": "2005-08-13"
    },
    {
        "alamat": "NTB (UPDATE)",
        "id": 1,
        "jenisKelamin": "Laki-Laki",
        "namaLengkap": "Muhammad Rafa Pramudhita",
        "nomorKtp": "20230140233",
        "tanggalLahir": "2005-08-13T00:00:00.000Z"
    }
]
```
### 4️⃣ Delete

**Method:** `DELETE`

**Endpoint:** `/ktp/{id}`

**Response Body (success):**
```json
Data berhasil dihapus
```
DATABASE
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/41065ccd-f2ba-4b22-9605-20bb6591133c" />

