## Experiment 1.2: Understanding how it works.  

![alt text](image.png)    
Saat `spawner.spawn` dipanggil, blok kode `async` tidak langsung dieksekusi melainkan hanya dibungkus menjadi sebuah objek tugas `Arc<Task>`. Tugas tersebut kemudian dimasukkan ke dalam antrean channel (ready_queue) agar bisa diproses nanti. Proses memasukkan tugas ke antrean ini bersifat non-blocking, sehingga thread utama langsung melanjutkan eksekusi ke baris berikutnya. Karena program langsung lanjut, baris `println!("Farrel's Komputer: hey hey");` yang berada di thread utama langsung dieksekusi terlebih dahulu.  
Setelah mencetak "Farrel's Komputer: hey hey" dan menghapus spawner dengan `drop(spawner);`, program baru mengeksekusi fungsi `executor.run()`. Fungsi `executor.run()1 inilah yang bertugas mengambil tugas dari antrean dan mulai memproses (poll) isi blok `async` tersebut. Ketika fungsi executor mulai memproses tugas itulah baris "Farrel's Komputer: howdy!" baru bisa dicetak ke layar. Setelah itu, executor mendeteksi adanya timer yang belum selesai, sehingga harus menunggu dua detik sebelum akhirnya mencetak kata "Farrel's Komputer: done!".  
  
## Experiment 1.3: Multiple Spawn and removing drop  
![alt text](image-1.png)    
![alt text](image-2.png)  
![alt text](image-3.png)  
  
### Efek Dari Multispawner    
Saat memanggil `spawner.spawn` sebanyak 3 kali, ada 3 task yang masuk secara terpisah ke antrean `ready_queue`. Hal tersebut membuat ketiga tugas hidup di dalam sistem sacara bersamaan (COncurrency). Begitu executor.run() dimulai, ia akan mengambil tugas pertama (howdy), menjalankannya sampai bertemu .await (menunggu timer), lalu beralih mengambil tugas kedua (howdy2), dan seterusnya. Executor tidak menunggu tugas pertama selesai total selama 2 detik baru mengambil tugas kedua. Itulah mengapa di semua hasil run kamu, urutan awalnya selalu kompak: hey hey, howdy, howdy2, howdy3.  
Lalu, urutan print done bisa berbeda beda di ketiga run karena pada implementasi `TimerFuture`, setiap kali `TimerFuture::new` dipanggil, Rust akan membuat OS thread baru di latar belakang yang bertugas tidur selama 2 detik. Meskipun ketiga thread tersebut sama-sama tidur selama 2 detik, OS mengatur eksekusi thread menggunakan scheduler yang  tidak pasti dalam level milidetik. Oleh karena itu, urutan done akan selalu acak setiap kali kamu menjalankan program (non deterministik).  
  
### Yang Terjadi Ketika Tidak Menggunakan `drop(spawner)`  
Ketika Tidak Menggunakan `drop(spawner)`, program tersebut tidak akan pernah selesai/keluar sampai kita klik `Ctrl + C` di terminal. Hal itu terjadi karena pada `Executor::run` terdapat while loop yang akan terus berjalan selama channel masih terbuka. Channel (`ready_queue`) hanya akan menutup dan mengembalikan `Err` jika semua `Spawner` (sender) yang mengarah ke channel tersebut sudah di-drop (dihapus dari memori), dalam hal ini di-drop menggunakan drop(spawner).