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
8. Langkah selanjutnya, nyalakan mesin fiber laser, dan colokkan dongle/usb mesin laser ke laptop kalian sebelum membuka software EZCAD2.
9. Buka software EZCAD2, klik File -> Import Vector File -> pilih file SVG yang sudah dibuat sebelumnya.
