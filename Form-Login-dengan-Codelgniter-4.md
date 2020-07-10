## ASSALAMUALAIKUM WR.WB
### Berikut Pembuatan Form Login Menggunakan Codelgniter 4
1. Pertama kita download Codeligniter 4 di google lalu kita ekstrak dan kita pindahkan ke dalam folder XAMPP dan kita letakkan di kembali di folder htdocs dan kita berikan nama projecknya. di sini saya memberikan namanya dengan Login_Form.
![image](https://user-images.githubusercontent.com/62327341/87150906-2276e680-c2dd-11ea-8e71-5dfbf95a12f9.png)

2. Lalu kita buat Database untuk penggunaan codeligniternya yang berfungsi nantinya untuk membuat atau menampung user/nama emailnya dan password pada login form, disini saya membuat databasenya dengan nama PRAKTIKUM  
![database](https://user-images.githubusercontent.com/62327341/87151483-20615780-c2de-11ea-8cfc-2a9edc3ed10a.png)
3. Sesudah Membuat database seperti diatas lalu kita membuat usernamenya atau emailnya dan password pada tabel databasenya untuk bisa login

![isi table](https://user-images.githubusercontent.com/62327341/87152240-8d292180-c2df-11ea-98dd-63aa72324ff4.png)

4. Ketika sesudah membuat databasenya kita koneksikan ke codeligniternya dengan membuka file app terus config dan cari file database.php lalu kita masukan nama file databasenya ke file untuk membuka file tersebut di sini saya menggunakan Visul Studio Code untuk menulis atau mengedit scrip pada program.

![db](https://user-images.githubusercontent.com/62327341/87152907-c1511200-c2e0-11ea-80ee-438c9f73d488.png)

5. Setelah itu kita buka file controllers lalu kita buat file baru dengan nama login.php dan user.php yang berguna untuk mengontrol tampilan login tersebut tersebut.

      Kemudian kita tulisakan scrip seperti di bawah pada file login.php untuk mengontrol apakah ada kesalan pada username/password pada login.
![login php](https://user-images.githubusercontent.com/62327341/87153812-42f56f80-c2e2-11ea-9245-d28a4f5640a6.png)
     
      Setelah itu kita buka file user.php dan kita tuliskan scrip ini untuk mengontrol pada login kalau belom memasukan email dan password

![user php](https://user-images.githubusercontent.com/62327341/87154518-94522e80-c2e3-11ea-9a2b-6c7a91b79655.png)

6. Setelah kita membuat controllernya kita buka folder view untuk tampilan pada loginnya sekrang kita buat file baru dalam view dengan nama user_form.php dan user_view.php yang nantinya berguna untuk membuat tampilan tersebut.

      Pertama kita buat file user_form.php untuk tampilan pada loginnya
![user form 1](https://user-images.githubusercontent.com/62327341/87155364-08410680-c2e5-11ea-811e-c7a66aa9a318.png)
![user form 2](https://user-images.githubusercontent.com/62327341/87155481-39213b80-c2e5-11ea-9be2-22e047a56a2a.png)

      Setelah itu kita buat file user_view.php untuk tampilan pada Home setelah melakukan login
![user view](https://user-images.githubusercontent.com/62327341/87155948-0fb4df80-c2e6-11ea-9f66-473f42c84b6e.png)

7. Selanjutnya buka folder models dan buat file M_user untuk membuat modelling pada email dan password pada login form nanti.
![m_user](https://user-images.githubusercontent.com/62327341/87156249-95388f80-c2e6-11ea-8ad7-80c83726c9ab.png)

8. Setelah semua komponen sudah terbuat kita kita coba jalankan tetapi sebelum di jalankan jangan lupa untuk mengaktifkan XAMPP, setelah XAMPP sudah berjalan kita buka folder project tersebut lalu kita mengaktifkan servernya terlebih dahulu dengan menggunakan CMD dan masuk ke direktory project tersebut.

       dengan perintah CMD c:/xampp/php/php spark serve lalu akan muncul localhost project tersebut

![cmd](https://user-images.githubusercontent.com/62327341/87157345-54417a80-c2e8-11ea-9227-65ce6282ecfc.png)

9. Setelah itu kita copy aj ya locallhostya ke crome lalu kita buka dengan menambahkan /login pada locallhost tersebut yang nantinya akan langsung muncul tampilan login seperti gambar di bawah.

![image](https://user-images.githubusercontent.com/62327341/87157573-abdfe600-c2e8-11ea-8f29-8ad2c61293f9.png)

10. Setelah itu kita coba langsung login dengan menggunkan tabel user yang telah kita buat tadi dengan menggunakan salah satu username/email dan password, sebagai contoh saya memasukan email teddy@gmail.com dan password tdy sesuai dengan tabel user yang telash di buat.

       langsung saja saya memasukan email dan password
![image](https://user-images.githubusercontent.com/62327341/87158065-5bb55380-c2e9-11ea-901d-203cf6d0471d.png)

       setelah kita memasukan username/email dan password kita klik login  lalu akan menghasilkan tampilan baru
![image](https://user-images.githubusercontent.com/62327341/87158163-81425d00-c2e9-11ea-8662-9bd197d4cc81.png)

berikut gambar di atas adalah tampilan baru setelah melakukan login dan nantinya ketika kita klik Logout akan kembali ke tampilan login semula.

11. Dan berikut ini apa bila kita melakukan kesalahn pada login.
     
        pertama ketika kita login tetapi belum memasukan email dan password maka akan keluar keterangan memasukan email dan password

![image](https://user-images.githubusercontent.com/62327341/87158593-2eb57080-c2ea-11ea-8643-5f76c2a3aeac.png)

        kedua ketika kita melakukan kesalahan dalam penulisan username/email dan password pada saat login maka akan muncul keterangan Warning username/email dan password anda salah
![image](https://user-images.githubusercontent.com/62327341/87159718-fadb4a80-c2eb-11ea-8c5d-c3a7b2be4742.png)



**DEMIKIAN LAPORAN CODELIGNITER 4 DARI SAYA TEDDY SATRIA NIM 1800016001 BILA ADA KESALAHAN MOHON MAAF PADA ALLAH SAYA MOHON AMPUN WASALLAMUALAIKUM WR.WB**
