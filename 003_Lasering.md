1. Siapkan PCB yang sudah dipilok hitam
2. Jika sudah, buka software FlatCAM, klik File -> Open -> Open gerber (atau klik Ctrl + G), pilih file Outline board dan layer top atau bottom.
![choosing-gerber-file](images/choosing-gerber-file.png)
3. Join object semua file tadi dengan cara Klik tab Edit -> Join Objects -> Join Gerber
4. Lalu disable semua file sebelumnya selain file Combo_Gerber (optional)
4. Klik tab 'Tools' -> Invert Gerber tool -> Invert Gerber. Akan tercipta file baru bernama Combo_Gerber_inverted
![invert-gerber](images/invert-gerber.png)
5. Jika gerber yang anda pilih saat ini untuk layer bottom, maka perlu di Mirror terlebih dahulu. Caranya Klik tab "Options" -> Flip on X axis.
![mirroring-gerber](images/Mirroring-gerber.png)
6. Setelah itu Klik File -> Export -> Export SVG. Simpan
7. Jika pcb anda terdapat 2 layer, lakukan cara yang sama untuk layer top/bottom. Jika layer top, tidak perlu melakukan langkah ke 5 (mirroring).
8. Langkah selanjutnya, nyalakan mesin fiber laser, tekan tombol di bagian atas laser untuk menyalakan sinar merah, colokkan dongle/usb mesin laser ke laptop kalian sebelum membuka software EZCAD2. Letakkan PCB di field laser, dan jika titik sinar merah belum fokus alias masih memecah menjadi 2 titik, fokuskan dulu dengan cara memutar wheel yang ada pada mesin laser.
9. Buka software EZCAD2, klik File -> Import Vector File -> pilih file SVG yang sudah dibuat sebelumnya.
10. Setelah file tersebut muncul, klik file/objek, lalu klik icon put to origin untuk menempatkan objek tepat di tengah field laser
![center-the-object](images/center-the-object.png)
11. Selanjutnya, hatching objek terlebih dahulu dengan cara klik icon 'H' berwarna merah, lalu atur parameter nya seperti pada gambar di bawah ini, setelah itu klik Ok dan tunggu sampai objek berwarna hitam
![hatching](images/hatching.png)
12. Sebelum lanjut, klik Param/F3, dan checklist bagian 'use correction file' dan klik ">>" untuk memilih file, dan pilih file '200F.cor' yang sudah di download -> Open. Jika belum, download terlebih dahulu file tersebut, bisa dicari di repo github ini.
![use-cor-file](images/use-cor-file.png)
13. Okay, jika sudah, di bagian bawah, atur parameternya seperti pada gambar di bawah ini, lalu klik Red/tekan F1. Akan muncul sinar merah berbentuk kotak/persegi panjang di laser yang adalah outline PCB kita dan sesuaikan setiap sudut sinar merah persegi tersebut dengan 4 lubang pada PCB yang menjadi tanda untuk laser. (pastikan peletakkan pcb nya sama dengan saat anda melubangi pcb dengan CNC Router jika top layer, jika bottom layer, balik pcb nya/mirror berdasarkan sumbu X/horizontal)
![red-ligt-preview](images/red-light-preview.png)
14. Jika sudut-sudut kotak persegi sudah pas dengan keempat lubang pada ujung pcb, tekan ESC. Kemudian checklist bagian 'Show Contour', dan tekan Red/F1 lagi, lihat apakah preview jalur yang muncul sudah pas dengan semua lubang yang ada pada pcb kita. Jika dirasa sudah sesuai dan tepat, Tekan Esc
![show-contour](images/show-contour.png)
15. Sebelum marking, pastikan parameter laser yang ada di sebelah kanan, seperti pada gambar ini:
![use-default-param](images/use-default-param.png)
16. Terakhir, klik objek, dan tekan Mark/F2 untuk melaser PCB.
![marking-pcb](images/mark-f2.png)

Ulangi prosesnya untuk layer bottom atau lain nya.
