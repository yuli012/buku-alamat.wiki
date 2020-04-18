Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Aplikasi Buku Alamat tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP.
(Yang belum ada ditambahkan)
1. Pembuatan desain UI seperti tampilan adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.
2. aktifin terlebih dahulu cmd kalian, bisa di cek di controll panel
![WhatsApp Image 2020-04-06 at 02 45 43](https://user-images.githubusercontent.com/62318770/79413872-007bfb00-7f5e-11ea-96e3-6dc3691db818.jpeg)
3. Memulai Angular
![WhatsApp Image 2020-04-06 at 04 36 37](https://user-images.githubusercontent.com/62318770/79415038-21921b00-7f61-11ea-8fdc-d2e72010fbfc.jpeg)
4. Tampilan Angular
![WhatsApp Image 2020-04-06 at 04 37 45](https://user-images.githubusercontent.com/62318770/79415157-6e75f180-7f61-11ea-83c2-01d14572b953.jpeg)
5. Memasang Template
![WhatsApp Image 2020-04-06 at 04 57 00](https://user-images.githubusercontent.com/62318770/79418170-c5cb9000-7f68-11ea-8afe-ffb1e3db7d64.jpeg)
6. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
![1 1](https://user-images.githubusercontent.com/62318770/79446760-a433ce00-7f93-11ea-88a7-2ae745e2671c.PNG)
7. Memasukkan komponen desain pada app.component.html
![2 1](https://user-images.githubusercontent.com/62318770/79447910-6f287b00-7f95-11ea-93c3-5b838c8ca403.PNG)
8. Membuat desain UI
![3](https://user-images.githubusercontent.com/62318770/79523189-6c1fa000-8012-11ea-9671-31673c1e844b.PNG)
9. Membuat Toolbar
   > Tambahkan CSS pada file app.component.css 
     ![4 1](https://user-images.githubusercontent.com/62318770/79523888-0502eb00-8014-11ea-9820-b51c62b2616c.PNG)
   > Tambahkan modul komponen Button pada app.module.ts
     ![4 2](https://user-images.githubusercontent.com/62318770/79523890-06341800-8014-11ea-8ba4-5b92d0e2b717.PNG)
   > Tambahkan button pada app.component.html didalam Toolbar
     ![4 3](https://user-images.githubusercontent.com/62318770/79523892-06ccae80-8014-11ea-81f2-41384ccd8fd4.PNG)
10. Membuat Card Daftar alamat
   > Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
     ![4 2](https://user-images.githubusercontent.com/62318770/79524503-8eff8380-8015-11ea-8fbf-49638a82f60c.PNG)
   > Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
    ![5 1](https://user-images.githubusercontent.com/62318770/79524504-9030b080-8015-11ea-967b-4788ad6e3071.PNG)
   > Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
     ![5 2](https://user-images.githubusercontent.com/62318770/79524506-90c94700-8015-11ea-8c2a-3c89958485ea.PNG)
Membuat List Menu
![5 3](https://user-images.githubusercontent.com/62318770/79524681-00d7cd00-8016-11ea-9fb2-6027b782fe75.PNG)
11. Dialog penambahan alamat
   > Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
     ![6 2](https://user-images.githubusercontent.com/62318770/79526864-1996b180-801b-11ea-9276-eeef8775466f.PNG)
   > Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.(gitbash)
     ![6 3](https://user-images.githubusercontent.com/62318770/79526868-1ac7de80-801b-11ea-888f-614a12d09abe.PNG)
   > Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
   > Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
     ![6 4](https://user-images.githubusercontent.com/62318770/79526869-1b607500-801b-11ea-919d-f5faead1ee69.PNG)
   > Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
     ![6 5](https://user-images.githubusercontent.com/62318770/79526870-1bf90b80-801b-11ea-873e-d96d77c6f9ee.PNG)
   > Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
     ![6 6](https://user-images.githubusercontent.com/62318770/79526872-1c91a200-801b-11ea-890e-19ad7f36534f.PNG)
   > Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
   > Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
     ![6 7](https://user-images.githubusercontent.com/62318770/79526876-1d2a3880-801b-11ea-9af3-775eff236314.PNG)
   > Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html. Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.
     ![6 8](https://user-images.githubusercontent.com/62318770/79527196-d0932d00-801b-11ea-85b2-b4ca87576199.PNG)
12. Dialog detail alamat
![7 1](https://user-images.githubusercontent.com/62318770/79531756-1eae2d80-8028-11ea-88c1-39f506da67a8.PNG)
   > Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
     ![WhatsApp Image 2020-04-09 at 08 42 18](https://user-images.githubusercontent.com/62318770/79531780-2ec60d00-8028-11ea-8abd-c1d7a99d5b3b.jpeg)
   > Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
     ![7 2](https://user-images.githubusercontent.com/62318770/79532373-c11ae080-8029-11ea-97ef-464215508bf3.PNG)
   > Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
     ![7 3](https://user-images.githubusercontent.com/62318770/79532375-c24c0d80-8029-11ea-9a3d-3f4780d14933.PNG)
   > Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
     ![7 5](https://user-images.githubusercontent.com/62318770/79532377-c2e4a400-8029-11ea-97d8-a9a555991194.PNG)
Membuat Dialog Konfirmasi Hapus Data
![8 1](https://user-images.githubusercontent.com/62318770/79533326-6fc02080-802c-11ea-98f8-3ae1366673a5.PNG)
   > membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
     ![WhatsApp Image 2020-04-09 at 08 42 18](https://user-images.githubusercontent.com/62318770/79625437-16182e80-80de-11ea-8ea3-7ff37c6d12b3.jpeg)
     ![8 1](https://user-images.githubusercontent.com/62318770/79533326-6fc02080-802c-11ea-98f8-3ae1366673a5.PNG)
   > Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
     ![8 2](https://user-images.githubusercontent.com/62318770/79533328-70f14d80-802c-11ea-9bc1-9156e5a37128.PNG)
   > menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.
     ![8 4](https://user-images.githubusercontent.com/62318770/79533329-7189e400-802c-11ea-9ea9-e1a029d924c4.PNG)
   > tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
     ![8 5](https://user-images.githubusercontent.com/62318770/79533332-72bb1100-802c-11ea-9d9b-cbb5c66a8a38.PNG)
13. Membuat Dialog Edit Data
14. Komunikasi Angular dengan Server
15. Membuat API menggunakan Codeigniter
Pada tahab ini anda sudah mempunya xampp untuk mengaktifkan Apache dan MySQL
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.
   > Instalasi Codeigniter
     Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.
     Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![9 1](https://user-images.githubusercontent.com/62318770/79626949-37324c80-80e9-11ea-87d8-35da01e5d03f.PNG)
Pastikan isi folder rest-api adalah seperti berikut ini:
![9 2](https://user-images.githubusercontent.com/62318770/79626953-38fc1000-80e9-11ea-812c-e2718a7180de.PNG)
Mengatur koneksi HTTP Angular
   > memasang modul HTTP pada app.module.ts
     ![9 3](https://user-images.githubusercontent.com/62318770/79626960-3dc0c400-80e9-11ea-8f2d-ba823925b26f.PNG)
   > Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
     ![9 4](https://user-images.githubusercontent.com/62318770/79626961-3e595a80-80e9-11ea-91a0-69d4945c32f8.PNG)
   > Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
     ![9 5](https://user-images.githubusercontent.com/62318770/79626965-4b764980-80e9-11ea-844a-81f00b40c4b9.PNG)
   > membuat fungsi pada api.service.ts
     ![9 6](https://user-images.githubusercontent.com/62318770/79626968-4d400d00-80e9-11ea-81fd-4919ec88d3f0.PNG)
   > memanggil data pada server melalui komponen app.component.ts
     ![9 7](https://user-images.githubusercontent.com/62318770/79626971-4e713a00-80e9-11ea-9800-4c2da1d658c3.PNG)
   > Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
Gambar tersebut menunjukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
![WhatsApp Image 2020-04-09 at 02 49 45](https://user-images.githubusercontent.com/62318770/79627160-ec193900-80ea-11ea-9fd5-747957faec1f.jpeg)
16. Menampilkan Data Server
> Menyediakan Data pada API
embuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![10 1](https://user-images.githubusercontent.com/62318770/79627476-68148080-80ed-11ea-9170-62a5abcd9ade.PNG)
> Membuat data
![10 4](https://user-images.githubusercontent.com/62318770/79627518-ce999e80-80ed-11ea-9658-9d69d08d7a93.PNG)
> Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![10 2](https://user-images.githubusercontent.com/62318770/79627478-6ba80780-80ed-11ea-9bbe-7163f4b110f0.PNG)
> Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
Contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.
![10 3](https://user-images.githubusercontent.com/62318770/79627479-6c409e00-80ed-11ea-8c45-9cd5b9c8d430.PNG)
Menampilkan Data pada Aplikasi Angular
> update file api.service.ts
![11 1](https://user-images.githubusercontent.com/62318770/79627832-921b7200-80f0-11ea-9429-5db869f00e6e.PNG)
> Update file app.component.ts.
![11 2](https://user-images.githubusercontent.com/62318770/79627833-95166280-80f0-11ea-8fcb-bad0577cfe84.PNG)
> Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![11 3](https://user-images.githubusercontent.com/62318770/79627834-95aef900-80f0-11ea-9204-dd013ccad4b7.PNG)
> update file app.component.html
![11 4](https://user-images.githubusercontent.com/62318770/79627836-96478f80-80f0-11ea-96e8-b85211a6f580.PNG)
> Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
![11 5](https://user-images.githubusercontent.com/62318770/79627837-96e02600-80f0-11ea-83bd-3d4021f9a108.PNG)
17. Menambahkan Data Baru
>  buka kembali file api.service.ts
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
![12 1](https://user-images.githubusercontent.com/62318770/79628114-0eaf5000-80f3-11ea-9d95-844532b63896.PNG)
> buka file app.component.ts
![12 2](https://user-images.githubusercontent.com/62318770/79628115-12db6d80-80f3-11ea-8b14-bfa1bd133a01.PNG)
> buka file detail-alamat.component.ts dan sesuaikan kode
![12 3](https://user-images.githubusercontent.com/62318770/79628116-13740400-80f3-11ea-86e9-5f8939868648.PNG)
> buka file detail-alamat.component.html dan sesuaikan kode
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
![12 4](https://user-images.githubusercontent.com/62318770/79628117-140c9a80-80f3-11ea-9f17-32933b95f6df.PNG)
18. Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:
> buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![13 1](https://user-images.githubusercontent.com/62318770/79628484-394ed800-80f6-11ea-8a31-b65c81a60aa6.PNG)
> sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.
![13 2](https://user-images.githubusercontent.com/62318770/79628486-3d7af580-80f6-11ea-8fd8-9b5c4c1a7ea4.PNG)
> sesuaikan file tambah-alamat.component.ts
![13 3](https://user-images.githubusercontent.com/62318770/79628487-3e138c00-80f6-11ea-9bb4-0d6fe9e03fd4.PNG)
> Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts. Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
![13 4](https://user-images.githubusercontent.com/62318770/79628488-3eac2280-80f6-11ea-987b-43ac1148f944.PNG)
19. Menghapus Data
> Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![14 2](https://user-images.githubusercontent.com/62318770/79628563-d7db3900-80f6-11ea-95aa-3062aa27b80f.PNG)
> Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![14 1](https://user-images.githubusercontent.com/62318770/79628559-d3af1b80-80f6-11ea-868b-b9fa1de958f9.PNG)
20. Mendistribusikan Aplikasi ke Website
> Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![15 1](https://user-images.githubusercontent.com/62318770/79628648-b038a080-80f7-11ea-9866-c52ce837b791.PNG)
> Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![15 2](https://user-images.githubusercontent.com/62318770/79628650-b29afa80-80f7-11ea-8cc4-f3874edd41b1.PNG)
> File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![15 3](https://user-images.githubusercontent.com/62318770/79628651-b3339100-80f7-11ea-9806-72e6df641b33.PNG)
File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.

Banyak kendala dalam pembuatan project buku alamat ini :
![WhatsApp Image 2020-04-14 at 07 08 35](https://user-images.githubusercontent.com/62318770/79635303-0b34bc80-8125-11ea-9319-af06be69e122.jpeg)
👍 
![WhatsApp Image 2020-04-14 at 07 06 45](https://user-images.githubusercontent.com/62318770/79635306-11c33400-8125-11ea-838b-8342be73d8a8.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 04 31 16](https://user-images.githubusercontent.com/62318770/79635309-14be2480-8125-11ea-9b5d-64d980c2f25f.jpeg)
👍 
![WhatsApp Image 2020-04-14 at 05 33 57](https://user-images.githubusercontent.com/62318770/79635313-17207e80-8125-11ea-8587-71c12fa00347.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 10 07 55](https://user-images.githubusercontent.com/62318770/79635318-18ea4200-8125-11ea-9a34-900a4bc51c2a.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 09 48 35](https://user-images.githubusercontent.com/62318770/79635320-1ab40580-8125-11ea-84fd-319713628565.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 04 03 35](https://user-images.githubusercontent.com/62318770/79635322-1be53280-8125-11ea-864e-564f5fa5ee80.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 03 59 02](https://user-images.githubusercontent.com/62318770/79635339-2bfd1200-8125-11ea-86c5-a3a457d80880.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 02 09 52](https://user-images.githubusercontent.com/62318770/79635344-30c1c600-8125-11ea-9a30-f8764e64f4e1.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 11 20 42](https://user-images.githubusercontent.com/62318770/79635365-4fc05800-8125-11ea-8f5c-59ebbd0982a6.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 11 06 38](https://user-images.githubusercontent.com/62318770/79635366-50f18500-8125-11ea-9502-93b88ec1bbfe.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 10 51 08](https://user-images.githubusercontent.com/62318770/79635368-518a1b80-8125-11ea-8a6e-ce6e5719ce14.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 10 41 42](https://user-images.githubusercontent.com/62318770/79635369-5222b200-8125-11ea-92d4-d7a6be58db8d.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 10 35 49](https://user-images.githubusercontent.com/62318770/79635370-53ec7580-8125-11ea-82cf-5ad5609f2e2b.jpeg)
👍 
![WhatsApp Image 2020-04-13 at 08 24 30](https://user-images.githubusercontent.com/62318770/79635375-58b12980-8125-11ea-9b3d-80e6f59d9708.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 09 26 35](https://user-images.githubusercontent.com/62318770/79635377-5a7aed00-8125-11ea-8f55-c148902be5ad.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 09 05 32](https://user-images.githubusercontent.com/62318770/79635379-5b138380-8125-11ea-8942-6d77169038b1.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 08 42 16](https://user-images.githubusercontent.com/62318770/79635380-5bac1a00-8125-11ea-91cb-e12ee1b4ba4f.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 08 38 28](https://user-images.githubusercontent.com/62318770/79635382-5bac1a00-8125-11ea-80f6-0f57b224c5bb.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 08 26 52](https://user-images.githubusercontent.com/62318770/79635385-5d75dd80-8125-11ea-8b2b-13e69c0799c1.jpeg)
👍 
![WhatsApp Image 2020-04-12 at 08 25 01](https://user-images.githubusercontent.com/62318770/79635403-85654100-8125-11ea-8e39-27b3cd585c33.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 23 30 26](https://user-images.githubusercontent.com/62318770/79635404-86966e00-8125-11ea-8f4a-343a2a73526b.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 19 35 50](https://user-images.githubusercontent.com/62318770/79635405-86966e00-8125-11ea-913e-351ea8e484b8.jpeg)
👍 
![WhatsApp Image 2020-04-08 at 19 26 33](https://user-images.githubusercontent.com/62318770/79635406-872f0480-8125-11ea-89f0-14faf96f8cac.jpeg)

