[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Eu-CByJh)
|    NRP     |      Name      |
| :--------: | :------------: |
| 5025241191 | Antonius Andy M |
| 5025221000 | Student 2 Name |
| 5025221000 | Student 3 Name |

# Praktikum Modul 3 _(Module 3 Lab Work)_

### Laporan Resmi Praktikum Modul 3 _(Module 3 Lab Work Report)_

Di suatu pagi hari yang cerah, Budiman salah satu mahasiswa Informatika ditugaskan oleh dosennya untuk membuat suatu sistem operasi sederhana. Akan tetapi karena Budiman memiliki keterbatasan, Ia meminta tolong kepadamu untuk membantunya dalam mengerjakan tugasnya. Bantulah Budiman untuk membuat sistem operasi sederhana!

_One sunny morning, Budiman, an Informatics student, was assigned by his lecturer to create a simple operating system. However, due to Budiman's limitations, he asks for your help to assist him in completing his assignment. Help Budiman create a simple operating system!_

### Soal 1

> Sebelum membuat sistem operasi, Budiman diberitahu dosennya bahwa Ia harus melakukan beberapa tahap terlebih dahulu. Tahap-tahapan yang dimaksud adalah untuk **mempersiapkan seluruh prasyarat** dan **melakukan instalasi-instalasi** sebelum membuat sistem operasi. Lakukan seluruh tahapan prasyarat hingga [perintah ini](https://github.com/arsitektur-jaringan-komputer/Modul-Sisop/blob/master/Modul3/README-ID.md#:~:text=sudo%20apt%20install%20%2Dy%20busybox%2Dstatic) pada modul!

> _Before creating the OS, Budiman was informed by his lecturer that he must complete several steps first. The steps include **preparing all prerequisites** and **installing** before creating the OS. Complete all the prerequisite steps up to [this command](https://github.com/arsitektur-jaringan-komputer/Modul-Sisop/blob/master/Modul3/README-ID.md#:~:text=sudo%20apt%20install%20%2Dy%20busybox%2Dstatic) in the module!_

**Answer:**
1.
- **Code:**

  `sudo apt -y update
    sudo apt -y install qemu-system build-essential bison flex libelf-dev libssl-dev bc grub-common grub-pc libncurses-dev libssl-dev mtools grub-pc-bin     xorriso tmux`

- **Explanation:**

  `Sebelum mulai, harus dipastikan sistem sudah diperbarui dan semua perangkat lunak yang dibutuhkan untuk proses ini sudah diinstall. disini akan menggunakan beberapa tools seperti qemu, build-essential, bison, flex, dan lainnya.`

- **Screenshot:**

  `-`
2.
- **Code:**

  `mkdir -p osboot
    cd osboot`

- **Explanation:**

  `Buat sebuah direktori untuk proyek ini dan pindah ke direktori tersebut. Semua proses pembuatan dan konfigurasi kernel akan dilakukan di dalam direktori ini.`

- **Screenshot:**

  ![image](https://github.com/user-attachments/assets/accba926-2a90-4373-b412-6f2f1eae9b18)

  3.
- **Code:**

  `wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.1.1.tar.xz
tar -xvf linux-6.1.1.tar.xz
cd linux-6.1.1`

- **Explanation:**

  `mengunduh kode sumber kernel Linux versi 6.1.1. Setelah mengunduhnya, kita akan mengekstraknya ke dalam direktori linux-6.1.1.`

- **Screenshot:**

  ![image](https://github.com/user-attachments/assets/759e49e8-4c25-42ad-ae78-1b47d1512038)


  `4.
- **Code:**

  `make tinyconfig
make menuconfig`

- **Explanation:**

  `64-Bit Kernel
General Setup > Configure standard kernel features > Enable support for printk
General Setup > Configure standard kernel features > Enable futex support
General Setup > Initial RAM filesystem and RAM disk (initramfs/initrd) support
General Setup > Control Group Support
Enable the block layer > Legacy autoloading support
Enable the block layer > Partition type > Advanced Partition Selection
Device Drivers > Character devices > Enable TTY
Device Drivers > Character devices > Virtio console
Device Drivers > Character devices > /dev/mem virtual device support
Device Drivers > Network device support > Virtio Network Driver
Device Drivers > Serial Ata / Paralel ATA
Device Drivers > Block Devices > Virtio block driver
Device Drivers > Block Devices > loopback device support
Device Drivers > Block Devices > RAM block device support
Device Drivers > Virtio drivers
Device Drivers > Virtualization Drivers
Device Drivers > Generic  Driver Options > Maintain a devtmpfs at filesystems
Device Drivers > Generic Driver Options > Automount devtmpfs at /dev
Executable file formats > Kernel Support for ELF binaries
Executable file formats > Kernel Support scripts starting with #!
File Systems > FUSE support
File Systems > The extended 3 filesystem
File Systems > The extended 4 filesystem
File Systems > Second extended fs support
File Systems > Virtio Filesystem
File Systems > Kernel automounter support
File Systems > Pseudo File Systems > /proc file system support
File Systems > Pseudo File Systems > sysctl support
File Systems > Pseudo File Systems > sysfs file system support
Networking Support > Networking options > Unix domain sockets
Networking Support > Networking options > TCP/IP Networking
  Konfigurasi ini akan memastikan bahwa kernel yang dihasilkan dapat bekerja dengan baik di lingkungan virtual dan mendukung operasi dasar yang diperlukan.`

- **Screenshot:**

 ![image](https://github.com/user-attachments/assets/ad16fe31-6ef3-43c7-b08d-fad7b1133f98)

 5.
- **Code:**

  `make -j$(nproc)`

- **Explanation:**

  `Perintah di atas akan mengkompilasi kernel menggunakan seluruh inti CPU yang tersedia pada sistem.`

- **Screenshot:**

'-'Perintah ini digunakan untuk masuk ke shell dengan hak akses root agar bisa membuat direktori sistem dan menambahkan user.

 6.
- **Code:**

  `cp arch/x86/boot/bzImage ..`

- **Explanation:**

  `Pindahkan file ini ke direktori osboot untuk persiapan langkah selanjutnya, yaitu pembuatan root filesystem dan emulasi menggunakan QEMU.`

- **Screenshot:**

![image](https://github.com/user-attachments/assets/9c89062c-d670-41d3-8707-8a44923ed75a)



### Soal 2

> Setelah seluruh prasyarat siap, Budiman siap untuk membuat sistem operasinya. Dosen meminta untuk sistem operasi Budiman harus memiliki directory **bin, dev, proc, sys, tmp,** dan **sisop**. Lagi-lagi Budiman meminta bantuanmu. Bantulah Ia dalam membuat directory tersebut!

> _Once all prerequisites are ready, Budiman is ready to create his OS. The lecturer asks that the OS should contain the directories **bin, dev, proc, sys, tmp,** and **sisop**. Help Budiman create these directories!_

**Answer:**
1.
- **Code:**

  `sudo apt install -y busybox-static`

- **Explanation:**

  `BusyBox adalah kumpulan alat sistem Linux yang ringan dan lengkap, digunakan di tahap awal booting melalui initramfs.
Fungsinya adalah menggantikan banyak perintah standar Linux (seperti ls, cp, mv, mount, dll) dengan versi sederhana yang cocok untuk sistem dengan sumber daya terbatas. BusyBox membantu konfigurasi perangkat dan manipulasi file selama proses booting.`

- **Screenshot:**

![image](https://github.com/user-attachments/assets/ac957f40-8b69-4efd-b912-2cbb18e501af)

2.
- **Code:**

  'mkdir rootfs
  cd rootfs'

  dan

  'mkdir -p bin dev proc sys tmp sisop'

- **Explanation:**

  `Root filesystem adalah struktur direktori utama OS yang akan diboot. Folder rootfs ini akan menjadi tempat semua file sistem dimasukkan, seperti bin/, dev/, dan init.`

- **Screenshot:**

![image](https://github.com/user-attachments/assets/845f26c9-a905-4724-a27d-f49b63d0e53c)

### Soal 3

> Budiman lupa, Ia harus membuat sistem operasi ini dengan sistem **Multi User** sesuai permintaan Dosennya. Ia meminta kembali kepadamu untuk membantunya membuat beberapa user beserta directory tiap usernya dibawah directory `home`. Buat pula password tiap user-usernya dan aplikasikan dalam sistem operasi tersebut!

> _Budiman forgot that he needs to create a **Multi User** system as requested by the lecturer. He asks your help again to create several users and their corresponding home directories under the `home` directory. Also set each user's password and apply them in the OS!_

**Format:** `user:pass`

```
root:Iniroot
Budiman:PassBudi
guest:guest
praktikan1:praktikan1
praktikan2:praktikan2
```

**Answer:**
1.
- **Code:**

  `sudo bash`

- **Explanation:**

  `Perintah ini digunakan untuk masuk ke shell dengan hak akses root agar bisa membuat direktori sistem dan menambahkan user.`

- **Screenshot:**

![image](https://github.com/user-attachments/assets/40fb9dd4-6598-4e16-abc3-130b4411e541)

2.
- **Code:**

  `
mkdir -p myramdisk/{bin,dev,etc,proc,sys,home,root}
mkdir -p myramdisk/home/{Budiman,guest,praktikan1,praktikan2}
`

- **Explanation:**

'Kita membuat struktur direktori dasar untuk root filesystem dan direktori home untuk setiap user.'
- **Screenshot:**
'-'

3.
- **Code:**
  `
cp -a /dev/{null,zero,tty,tty1,tty2,console} myramdisk/dev/

`

- **Explanation:**

'File device seperti tty, null, dan console dibutuhkan untuk login shell dan terminal'
- **Screenshot:**
![image](https://github.com/user-attachments/assets/4b4419ca-2470-4abe-9389-6a63b224e527)

4.
- **Code:**
  `
cp /usr/bin/busybox myramdisk/bin/
cd myramdisk/bin
./busybox --install .
cd ../..


`

- **Explanation:**

'BusyBox menyediakan tool seperti sh, login, getty, ls, dll dalam satu binary kecil.'

- **Screenshot:**
![image](https://github.com/user-attachments/assets/a4d0e792-465f-41bd-b532-539935358c09)

5.
- **Code:**

  `
openssl passwd -1 Iniroot

`

- **Explanation:**

'Password di /etc/passwd harus dienkripsi, dan kita menggunakan format MD5 hash (-1) seperti yang dikenali BusyBox.'
- **Screenshot:**
![image](https://github.com/user-attachments/assets/c65fc00a-9599-4dd8-8d66-9f6116019b48)

6.
- **Code:**

  `
nano myramdisk/etc/passwd

`
Lalu masukkan :

'root:$1$abc...:0:0:root:/root:/bin/sh
Budiman:$1$abc...:1000:100:Budiman:/home/Budiman:/bin/sh
guest:$1$abc...:1001:100:guest:/home/guest:/bin/sh
praktikan1:$1$abc...:1002:100:praktikan1:/home/praktikan1:/bin/sh
praktikan2:$1$abc...:1003:100:praktikan2:/home/praktikan2:/bin/sh
'

- **Explanation:**

'Buat file passwd di myramdisk/etc'
- **Screenshot:**
![image](https://github.com/user-attachments/assets/769e1952-400f-4364-9e9d-80cc4150c740)

7.
- **Code:**

  `
nano myramdisk/etc/group

`
Lalu masukkan :

'root:x:0:
users:x:100:Budiman,guest,praktikan1,praktikan2
'

- **Explanation:**

'Buat file group di myramdisk/etc'

- **Screenshot:**
![image](https://github.com/user-attachments/assets/f4fc4ee8-469d-40bc-b3ea-0467c474022f)

8.
- **Code:**

  `
nano myramdisk/init

`
Lalu masukkan :

'#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev

while true
do
  /bin/getty -L tty1 115200 vt100
  sleep 1
done

'
berikan izin :
'chmod +x myramdisk/init'

- **Explanation:**

 'Ini akan memunculkan prompt login di tty1.'
 
- **Screenshot:**
![image](https://github.com/user-attachments/assets/f241aa4c-ae81-4a65-ab03-d1bd6d6b4ca5)

9.
- **Code:**

  `
cd myramdisk
find . | cpio -oH newc | gzip > ../initramfs.cpio.gz
cd ..

`

- **Explanation:**

'buat intiramfs'

- **Screenshot:**
![image](https://github.com/user-attachments/assets/a42a82d5-7418-44d7-8f80-dcdbf5f0bcae)

10.
- **Code:**

  `
qemu-system-x86_64 -kernel bzImage -initrd initramfs.cpio.gz -nographic


`

- **Explanation:**

'masuk ke QEMU dan login masukan password'

- **Screenshot:**



### Soal 4

> Dosen meminta Budiman membuat sistem operasi ini memilki **superuser** layaknya sistem operasi pada umumnya. User root yang sudah kamu buat sebelumnya akan digunakan sebagai superuser dalam sistem operasi milik Budiman. Superuser yang dimaksud adalah user dengan otoritas penuh yang dapat mengakses seluruhnya. Akan tetapi user lain tidak boleh memiliki otoritas yang sama. Dengan begitu user-user selain root tidak boleh mengakses `./root`. Buatlah sehingga tiap user selain superuser tidak dapat mengakses `./root`!

> _The lecturer requests that the OS must have a **superuser** just like other operating systems. The root user created earlier will serve as the superuser in Budiman's OS. The superuser should have full authority to access everything. However, other users should not have the same authority. Therefore, users other than root should not be able to access `./root`. Implement this so that non-superuser accounts cannot access `./root`!_

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 5

> Setiap user rencananya akan digunakan oleh satu orang tertentu. **Privasi dan otoritas tiap user** merupakan hal penting. Oleh karena itu, Budiman ingin membuat setiap user hanya bisa mengakses dirinya sendiri dan tidak bisa mengakses user lain. Buatlah sehingga sistem operasi Budiman dalam melakukan hal tersebut!

> _Each user is intended for an individual. **Privacy and authority** for each user are important. Therefore, Budiman wants to ensure that each user can only access their own files and not those of others. Implement this in Budiman's OS!_

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 6

> Dosen Budiman menginginkan sistem operasi yang **stylish**. Budiman memiliki ide untuk membuat sistem operasinya menjadi stylish. Ia meminta kamu untuk menambahkan tampilan sebuah banner yang ditampilkan setelah suatu user login ke dalam sistem operasi Budiman. Banner yang diinginkan Budiman adalah tulisan `"Welcome to OS'25"` dalam bentuk **ASCII Art**. Buatkanlah banner tersebut supaya Budiman senang! (Hint: gunakan text to ASCII Art Generator)

> _Budiman wants a **stylish** operating system. Budiman has an idea to make his OS stylish. He asks you to add a banner that appears after a user logs in. The banner should say `"Welcome to OS'25"` in **ASCII Art**. Use a text to ASCII Art generator to make Budiman happy!_ (Hint: use a text to ASCII Art generator)

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 7

> Melihat perkembangan sistem operasi milik Budiman, Dosen kagum dengan adanya banner yang telah kamu buat sebelumnya. Kemudian Dosen juga menginginkan sistem operasi Budiman untuk dapat menampilkan **kata sambutan** dengan menyebut nama user yang login. Sambutan yang dimaksud berupa kalimat `"Helloo %USER"` dengan `%USER` merupakan nama user yang sedang menggunakan sistem operasi. Kalimat sambutan ini ditampilkan setelah user login dan setelah banner. Budiman kembali lagi meminta bantuanmu dalam menambahkan fitur ini.

> _Seeing the progress of Budiman's OS, the lecturer is impressed with the banner you created. The lecturer also wants the OS to display a **greeting message** that includes the name of the user who logs in. The greeting should say `"Helloo %USER"` where `%USER` is the name of the user currently using the OS. This greeting should be displayed after user login and after the banner. Budiman asks for your help again to add this feature._

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 8

> Dosen Budiman sudah tua sekali, sehingga beliau memiliki kesulitan untuk melihat tampilan terminal default. Budiman menginisiatif untuk membuat tampilan sistem operasi menjadi seperti terminal milikmu. Modifikasilah sistem operasi Budiman menjadi menggunakan tampilan terminal kalian.

> _Budiman's lecturer is quite old and has difficulty seeing the default terminal display. Budiman takes the initiative to make the OS look like your terminal. Modify Budiman's OS to use your terminal appearance!_

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 9

> Ketika mencoba sistem operasi buatanmu, Budiman tidak bisa mengubah text file menggunakan text editor. Budiman pun menyadari bahwa dalam sistem operasi yang kamu buat tidak memiliki text editor. Budimanpun menyuruhmu untuk menambahkan **binary** yang telah disiapkan sebelumnya ke dalam sistem operasinya. Buatlah sehingga sistem operasi Budiman memiliki **binary text editor** yang telah disiapkan!

> _When trying your OS, Budiman cannot edit text files using a text editor. He realizes that the OS you created does not have a text editor. Budiman asks you to add the prepared **binary** into his OS. Make sure Budiman's OS has the prepared **text editor binary**!_

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

### Soal 10

> Setelah seluruh fitur yang diminta Dosen dipenuhi dalam sistem operasi Budiman, sudah waktunya Budiman mengumpulkan tugasnya ini ke Dosen. Akan tetapi, Dosen Budiman tidak mau menerima pengumpulan selain dalam bentuk **.iso**. Untuk terakhir kalinya, Budiman meminta tolong kepadamu untuk mengubah seluruh konfigurasi sistem operasi yang telah kamu buat menjadi sebuah **file .iso**.

> After all the features requested by the lecturer have been implemented in Budiman's OS, it's time for Budiman to submit his assignment. However, Budiman's lecturer only accepts submissions in the form of **.iso** files. For the last time, Budiman asks for your help to convert the entire configuration of the OS you created into a **.iso file**.

**Answer:**

- **Code:**

  `put your answer here`

- **Explanation:**

  `put your answer here`

- **Screenshot:**

  `put your answer here`

---

Pada akhirnya sistem operasi Budiman yang telah kamu buat dengan susah payah dikumpulkan ke Dosen mengatasnamakan Budiman. Kamu tidak diberikan credit apapun. Budiman pun tidak memberikan kata terimakasih kepadamu. Kamupun kecewa tetapi setidaknya kamu telah belajar untuk menjadi pembuat sistem operasi sederhana yang andal. Selamat!

_At last, the OS you painstakingly created was submitted to the lecturer under Budiman's name. You received no credit. Budiman didn't even thank you. You feel disappointed, but at least you've learned to become a reliable creator of simple operating systems. Congratulations!_

