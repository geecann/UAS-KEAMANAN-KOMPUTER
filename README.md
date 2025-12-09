NAMA ANGGOTA KELOMPOK:
1. GHEA KHAIRUNNISA : 09030282327034
2. KERRY WULAN ASIH : 09030282327037
3. NOVI RAHMAWATI : 09030282327070


Judul : **Arduino Smart Door: Deteksi Ultrasonik dan Pengaruh Serangan Sensor Spoofing terhadap Kinerja Sistem** 

Deskripsi Projek :
sistem Arduino Smart Door bekerja sepenuhnya dalam kondisi normal berdasarkan pembacaan sensor ultrasonik. Proyek ini dirancang sebagai pintu otomatis yang dapat membuka dan menutup sendiri berdasarkan jarak objek di depannya. Sensor ultrasonik HC-SR04 berfungsi sebagai pendeteksi keberadaan manusia; ketika seseorang berada pada jarak kurang dari 20 cm, servo akan bergerak membuka pintu pada sudut 90°, dan ketika tidak ada objek terdeteksi, servo akan kembali ke posisi 0° untuk menutup pintu. Arduino terus membaca jarak secara real-time, kemudian memprosesnya dan menggerakkan servo dengan tepat sesuai kondisi lingkungan. Semua data jarak ditampilkan pada Serial Monitor dalam bentuk nilai jarak asli yang diukur sensor

1. **Serangan yang digunakan adalah:**
Sensor Spoofing Attack (Random Data Injection ke Sensor Ultrasonik)

Serangan ini memanipulasi nilai jarak yang diterima Arduino agar pintu terbuka meskipun tidak ada objek di depan sensor. Pada proyek Arduino Smart Door ini, serangan spoofing akan ditampilkan melalui kode Arduino dengan memberikan nilai jarak palsu secara acak (5–40 cm) yang menggantikan hasil pembacaan asli HC-SR04.

Serangan ini sangat kritis, karena meskipun tidak mematikan sistem, dapat membuat pintu membuka atau menutup secara tidak wajar, bahkan ketika tidak ada objek sama sekali.

**Peran Perangkat**
- **Arduino Uno** (Serangan) : Menjalankan Smart Door (ultrasonik + servo). Nilai sensor dimanipulasi.
- **Sensor Ultrasonik** (Target Serangan) : Data jarak dipalsukan → sistem menerima jarak tidak sesuai.
- **Attacker (Software dari dalam Arduino)** (Penyerang) : Variabel distance dipalsukan menggunakan random spoofing.

**2. Langkah Serangan dari Awal**
**Tahap I** : Persiapan Sistem dan Pengaktifan Spoofing

Langkah 1: Menyiapkan Arduino Smart Door (Perangkat Korban)

Pada tahap ini seluruh hardware harus dipasang lengkap, mulai dari Arduino Uno, Sensor Ultrasonik HC-SR04, Servo Motor, Kabel jumper

Sensor HC-SR04 dipasang ke pin TRIG = 9, ECHO = 8, dan servo dipasang pada pin 10 sesuai konfigurasi kode.

Setelah wiring selesai, kode Arduino yang memuat fungsi Smart Door dan fungsi Spoofing diunggah. Di dalam kode, variabel:

<img width="470" height="41" alt="Image" src="https://github.com/user-attachments/assets/cbea9fc5-bc69-4eef-9fe6-52e9cba4e4a9" />

diaktifkan untuk mensimulasikan bahwa Arduino sedang terinfeksi dan berada dalam kondisi diserang.

Arduino akan menampilkan teks:
"Sistem Otomatis dengan Random Spoofing Aktif!"
pada Serial Monitor sebagai tanda bahwa sistem korban sudah siap.

**Tahap II** : Eksekusi Serangan Sensor Spoofing

Langkah 2: Verifikasi Pembacaan Sensor Normal (Jika Spoofing Dimatikan)
Pada kondisi normal (tanpa spoofing), Arduino mengukur jarak asli menggunakan durasi pulsa TRIG–ECHO. Nilai jarak asli terlihat pada Serial Monitor sebagai:
_Jarak (Asli): [angka] cm_

Namun pada proyek ini, mode spoofing sengaja diaktifkan sehingga data asli tidak pernah digunakan.

Langkah 3 : Logika Serangan Spoofing Dijalankan
Ketika spoofing aktif, bagian kode berikut bekerja:

<img width="390" height="33" alt="Image" src="https://github.com/user-attachments/assets/1bb1b20e-2a8b-4f86-893a-14392206208f" />

Kode ini memaksa Arduino MENGABAIKAN data sensor sebenarnya, dan menggantikannya dengan data palsu acak antara 5–40 cm. Artinya meskipun tidak ada objek di depan sensor, Arduino percaya bahwa ada benda yang sangat dekat.

Arduino mencetak data sebagai:
_Jarak (Spoofed Random): 18 cm | Asli: 210 cm_

yang menunjukkan bahwa:
- Nilai spoofed digunakan untuk logika pintu
- Nilai asli hanya ditampilkan, tetapi tidak dipakai

Langkah 4: Dampak Langsung terhadap Sistem Smart Door
Karena Arduino menggunakan nilai spoofed, pintu otomatis akan membuka secara tidak wajar. Kondisi yang terjadi:

- Pintu terbuka sendiri, padahal tidak ada objek
- Servo bergerak acak karena nilai spoofing berubah setiap loop
- Pengguna tidak bisa memprediksi kapan pintu membuka/menutup

Ini menunjukkan keberhasilan serangan sensor spoofing.

**3. Dampak Serangan Sensor Spoofing Terhadap Sistem**

Selama serangan aktif, terdapat beberapa dampak nyata:

a. Dampak pada GUI / Serial Monitor

- Serial Monitor menampilkan dua jenis nilai:
- Jarak palsu (dipakai untuk kontrol pintu)
- Nilai asli sensor (diabaikan Arduino)
- Log Serial Monitor terlihat kacau dan tidak stabil.

b. Dampak Fisik pada Servo, servo akan :

- Membuka pada sudut 90° tanpa alasan
- Menutup pada 0° walaupun ada orang
- Bergerak cepat karena jarak palsu berubah terus
- Ini merupakan dampak fisik yang paling terlihat.

c. Dampak pada Logika Keamanan

- Dalam lingkungan nyata, spoofing dapat menyebabkan:
- Pintu fasilitas terbuka tanpa izin
- Sistem keamanan mudah dibodohi
- Aktivitas lalu-lintas pintu tidak akurat
- Sebagai contoh, pintu dapat terbuka ketika tidak ada orang, memicu potensi pencurian atau akses ilegal.

4. **Tahap III** : Pemulihan Setelah Serangan

Langkah 5: Mematikan Mode Spoofing
Untuk memulihkan sistem, cukup mengubah:

_is_spoofing_active = false;_ (true > false)
Arduino akan kembali membaca sensor ultrasonik secara normal.

Langkah 6: Melihat Perbedaan Setelah Pemulihan

Setelah spoofing dimatikan:

- Jarak asli kembali stabil
- Servo bergerak sesuai kondisi nyata
- Pintu tidak lagi terbuka secara acak
- Serial Monitor menampilkan satu jenis jarak saja (jarak asli)
Ini menunjukkan bahwa serangan spoofing berhasil dihentikan.

GAMBAR SERIAL MONITOR YANG SUDAH DI SPOOFING: 

<img width="1366" height="768" alt="Image" src="https://github.com/user-attachments/assets/3f4c8a2c-6f96-414a-bd5b-fde5915eded1" />

KODE Arduino Smart Door dengan Sensor Spoofing
#include <Servo.h>

#define TRIG_PIN 9
#define ECHO_PIN 8
#define SERVO_PIN 10

// --- Variabel untuk Spoofing ---
bool is_spoofing_active = true;   // aktifkan spoofing
int spoof_min = 5;                // batas bawah jarak palsu
int spoof_max = 40;               // batas atas jarak palsu
// -------------------------------

Servo myservo;

long duration;
int distance;

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  myservo.attach(SERVO_PIN);
  myservo.write(0); // pintu tertutup

  randomSeed(analogRead(0)); // agar nilai random benar-benar acak

  Serial.println("Sistem Otomatis dengan Random Spoofing Aktif!");
}

void loop() {
  // Trigger ultrasonic
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH);
  int actual_distance = duration * 0.034 / 2;

  // --- LOGIKA RANDOM SPOOFING ---
  if (is_spoofing_active) {
    // Nilai palsu acak (misal antara 5–40 cm)
    distance = random(spoof_min, spoof_max);

    Serial.print("Jarak (Spoofed Random): ");
    Serial.print(distance);
    Serial.print(" cm  | Asli: ");
    Serial.print(actual_distance);
    Serial.println(" cm");
  } else {
    distance = actual_distance;

    Serial.print("Jarak (Asli): ");
    Serial.print(distance);
    Serial.println(" cm");
  }
  // ------------------------------

  // Logika pintu otomatis berdasarkan nilai distance
  if (distance <= 20) {
    myservo.write(90);  // buka pintu
  } else {
    myservo.write(0);   // tutup pintu
  }

  delay(500);
}

**Kesimpulan :** 
Melalui demonstrasi serangan Sensor Spoofing pada sistem Arduino Smart Door, dapat disimpulkan bahwa perangkat IoT yang bergantung sepenuhnya pada data sensor sangat rentan terhadap manipulasi. Spoofing terbukti dapat:

- Membuat perangkat mengambil keputusan yang salah
- Mengganggu fungsi fisik (servo bergerak tanpa kontrol)
- Merusak sistem keamanan pintu otomatis
- Menunjukkan betapa berbahayanya malware yang mengubah logika sensor

Meskipun tidak menyerang jaringan atau merusak perangkat secara fisik, serangan spoofing tetap menjadi ancaman serius pada sistem IoT modern.



