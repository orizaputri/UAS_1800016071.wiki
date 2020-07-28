**Pembuatan Angular dan CRUD**
1.	Langkah pertama yaitu membuat projek baru angular dengan perintah **ng new buku-alamat**. Lalu setelah itu gunakan perintah **cd /path/to/folder** untuk masuk ke dalam projek yang sudah dibuat. Lalu tuliskan perintah **ng serve** untuk membuka pada localhost:4200. 
![image](https://user-images.githubusercontent.com/62321065/88682802-4e87c980-d11d-11ea-9021-42aad0c6c9d8.png)
2.	Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah **ng add @angular/material** lalu pilih tema yang sudah di siapkan. Apabila sudah maka masukkan komponen material desain ke dalam **app.module.ts** dan masukkan komponen desain pada **app.component.html**

![image](https://user-images.githubusercontent.com/62321065/88683335-dd94e180-d11d-11ea-8ea4-948c7e50b737.png)

3.	Lalu untuk menambahkan tombol Buku Alamat kita dapat menambahkan CSS ke **app.component.scss**, modul komponen Button pada **app.module.ts** dan tambahkan button pada **app.component.html** di dalam toolbar.

4.	Untuk membuat Card Daftar Alamat dapat memasukkan komponen Card, List, dan Icon ke dalam **app.module.ts**, membuat desain card pada **app.component.html** dengan meletakkan gambar dengan nama Avatar.png pada src/assets lalu menambahkan CSS pada **app.component.scss**  CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. Lalu membuat List Menu dapat menambahkan pada **app.module.ts** dan **app.component.html**

5.	Untuk dialog Penambahan Alamat dapat menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**, membuat Component baru untuk membuat desain dialog dengan perintah **ng generate component tambah-alamat**, lalu sistem anular dapat menambahkan secara otomatis kode baru pada **app.module.ts** dan pada bagian EntryComponents tambahkan TambahAlamatComponent, membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah-alamat.component.html**, menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**
![image](https://user-images.githubusercontent.com/62321065/88683522-1a60d880-d11e-11ea-9c04-c55c2c856b12.png)
6.	Membuat Dialog Detail Alamat dapat emmbuat komponennya terlebih dahulu dengan perintah **ng generate component detail-alamat** lalu tambahkan kode HTML pada **detail-alamat.component.html**. Untuk membuat Dialog Konfirmasi Hapus Data dengan membuat komponen dialog-konfirmasi dengan perintah **ng g c dialog-konfirmasi**, menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file **app.module.ts**, import komponen DialogKonfirmasiComponent pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog, lalu tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**, dan menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
7.	Membuat API menggunakan Codeigniter dengan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. Mengatur Koneksi HTTP Angular sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular. Pertama, kita perlu untuk memasang modul HTTP pada **app.module.ts**, membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal dengan perintah **ng g service api** selanjutnya membuat fungsi pada **api.service.ts** dan **app.component.ts**. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network.

8.	Menampilkan Data Server, langkah pertama yaitu menyediakan data pada API dengan membuka localhost/phpmyadmin lalu membuat database baru dengan nama buku_alamat. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada **application/config/database.php** dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. Berikutnya buka file **application/controllers/Api.php** yang ada pada aplikasi API Codeigniter. Untuk Menampilkan Data pada Aplikasi Angular pertama update file **api.service.ts**, **app.component.ts** lalu jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser, dan update file **app.component.html**.

9.	Menambahkan Data Baru, buka kembali file **api.service.ts** dan sesuaikan kode, buka file **tambah-alamat.component.ts**, **tambah-alamat.component.html**, lalu tambahkan modul Form pada **app.module.ts**. Membuat List Daftar Alamat Otomatis Diperbarui, setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file **app.component.ts**.

10.	Menampilkan Data, pertama sesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**, kedua buka file **app.component.ts**, **detail-alamat.component.ts** dan **detail-alamat.component.html**.


11.	Memperbarui Data, untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut: Pertama, buka file **app.component.html** dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). Kedua, sesuaikan kode pada **app.component.ts**. Ketiga, sesuaikan file **tambah-alamat.component.ts**.

12.	Menghapus Data, Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada **app.component.ts**. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.


13.	Mendistribusikan Aplikasi ke Website, semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini: **ng build –base-href ./**. Perintah tersebut akan menciptakan folder dist pada proyek Angular. File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62321065/88684485-213c1b00-d11f-11ea-9090-f102df81a633.png)!
![image](https://user-images.githubusercontent.com/62321065/88684609-40d34380-d11f-11ea-928e-9059e85859d3.png)















**Pembuatan Form Login**
1.	Membuat aplikasi angular dengan perintah ng new pada command prompt, lalu masuk ke dalam projek yang sudah dubuat dengan perintah cd. Selanjutnya untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat dapat menggunakan perintah ng s --open
![image](https://user-images.githubusercontent.com/62321065/88685517-36657980-d120-11ea-9a09-7f6e53851551.png)
![image](https://user-images.githubusercontent.com/62321065/88685753-7cbad880-d120-11ea-8e52-7f34d6c6ede7.png)

2.	Lalu selanjutnya membuat module dengan perintah ng g module

![image](https://user-images.githubusercontent.com/62321065/88686074-e4712380-d120-11ea-844c-a0d9bca9a921.png)

3.	Membuat halaman Login, Manager dan Karyawan

![image](https://user-images.githubusercontent.com/62321065/88686245-1c786680-d121-11ea-8361-cab6af2cb90a.png)
![image](https://user-images.githubusercontent.com/62321065/88686308-2bf7af80-d121-11ea-940e-82c52202a824.png)

4.	Maka selanjutnya melakukan perubahan program yang ada
![image](https://user-images.githubusercontent.com/62321065/88686648-7f69fd80-d121-11ea-9472-28cf1b36c215.png)
![image](https://user-images.githubusercontent.com/62321065/88686682-8729a200-d121-11ea-8419-dfc688c3663e.png)
![image](https://user-images.githubusercontent.com/62321065/88686710-8db81980-d121-11ea-92d4-7afe81c784cf.png)
![image](https://user-images.githubusercontent.com/62321065/88686795-a6c0ca80-d121-11ea-80c8-2bcc3192453e.png)
![image](https://user-images.githubusercontent.com/62321065/88686810-acb6ab80-d121-11ea-9c90-9f0df0a1cdfc.png)
![image](https://user-images.githubusercontent.com/62321065/88686830-b17b5f80-d121-11ea-8f74-e10963ac4130.png)
![image](https://user-images.githubusercontent.com/62321065/88686846-b6401380-d121-11ea-8b92-4c423a891bb7.png)
![image](https://user-images.githubusercontent.com/62321065/88686870-ba6c3100-d121-11ea-9d6f-b29b3b6e0d09.png)
![image](https://user-images.githubusercontent.com/62321065/88686892-bfc97b80-d121-11ea-81bb-b11e30bbd824.png)
![image](https://user-images.githubusercontent.com/62321065/88686913-c526c600-d121-11ea-90f9-b1fc852d94a1.png)
![image](https://user-images.githubusercontent.com/62321065/88686929-cb1ca700-d121-11ea-97a5-a7be6ec8e9aa.png)
![image](https://user-images.githubusercontent.com/62321065/88686937-cfe15b00-d121-11ea-9254-9f97409bbb87.png)

5.	Maka hasilnya :

![image](https://user-images.githubusercontent.com/62321065/88688429-84c84780-d123-11ea-8b0b-0b9cda5be097.png)

