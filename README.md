# Kelompok-5_Sistem-Tertanam_Tugas-Besar

Smart AC Power Monitoring Berbasis Edge-AI (TinyML) & FreeRTOS
Tugas Besar Sistem Tertanam – Kel. 5 / EL-48-05
Anggota Kelompok:
1.	Gami Gonniyu Wijaksani - 101022400274
2.	Hizki Al Kindhi - 101022430012
3.	Sherly Novita Putri Gulo - 10102243009

Tautan Proyek:
•	Link GitHub: 
•	Link Youtube: 
•	Link Wokwi / Simulasi: 

Deskripsi
Smart AC Power Monitoring Berbasis Edge-AI (TinyML) & FreeRTOS merupakan proyek sistem tertanam yang dirancang untuk memantau parameter kelistrikan AC 220V serta mendeteksi anomali dan kondisi kritis pada beban motor AC secara lokal tanpa bergantung pada koneksi internet (cloud).
Sistem menggunakan ESP32-S3 dengan pendekatan dual-core asymmetric processing pada FreeRTOS untuk menjalankan beberapa task, yaitu Task_SafetyProtection (event-driven, deadline < 50 ms di Core 1), Task_SensorAcquisition (periodik 1000 ms, deadline < 250 ms di Core 1), Task_Deadlinewatchdog (periodik 500 ms, deadline < 20 ms di Core 1), Task_TinyML_Inference (event-driven, deadline < 300 ms di Core 1), Task_LocalDisplay (periodik 1000 ms, deadline < 500 ms di Core 0), dan Task_CloudTelemetry (periodik 5000 ms, deadline < 3000 ms di Core 0).
Saat terjadi kondisi kritis instan seperti overload atau tegangan ekstrem, sistem langsung memutus aliran beban melalui modul relay 1-channel (< 50 ms) dan mengaktifkan active piezo buzzer. Sistem juga menjalankan inferensi TinyML pada sliding window data arus, daya aktif, dan power factor untuk mendeteksi anomali seperti motor AC yang macet atau terbebani (stalled/dragged motor) pada kipas angin AC sebelum arus melampaui batas MCB, serta menampilkan status pada layar OLED 0,96 inci.

Komponen yang di gunakan:
•	Mikrokontroler: ESP32-S3 (Zona DC, Core 1 & Core 0)
•	Sensor: PZEM-004T v3.0 beserta split-core current transformer (CT) coil
•	Aktuator & indikator: Modul relay 1-channel (AC 250V / 10A), active piezo buzzer, dan layar OLED 0,96 inci (I2C)
•	Perangkat keras pendukung: Isolated AC-DC 5V power supply module, 4-channel logic level shifter (5V ke 3.3V), input steker AC 220V, soket output AC, boks bersekat isolator fisik (physical isolation barrier / air gap), dan kipas angin AC sebagai beban uji.

Fitur Tambahan (IoT):
•	Pengiriman telemetri JSON dan log kelistrikan secara berkala ke MQTT/dashboard melalui Task_CloudTelemetry di Core 0 dengan mekanisme reconnect di latar belakang serta dukungan offline edge mode agar pembacaan sensor, inferensi TinyML, tampilan lokal, dan proteksi relay di Core 1 tetap berjalan saat koneksi Wi-Fi terputus.

Risiko dan Rencana Cadangan:
•	Gangguan koneksi Wi-Fi dapat menghambat telemetri ke dashboard; rencana cadangannya adalah memisahkan Task_CloudTelemetry ke Core 0 dengan offline edge mode sehingga tugas real-time dan proteksi di Core 1 tetap berjalan.
•	Bercampurnya jalur tegangan tinggi AC 220V dengan rangkaian kontrol tegangan rendah atau kontak langsung saat menguji beban motor AC berisiko membahayakan komponen dan pengguna; rencana cadangannya adalah menggunakan sekat isolator fisik (air gap), isolated AC-DC 5V power supply module, 4-channel logic level shifter, serta isolator plastik atau kayu saat menahan baling-baling kipas angin AC.
•	Kondisi kritis instan dapat terjadi sebelum inferensi TinyML pada sliding window selesai; rencana cadangannya adalah melakukan pengecekan batas instan langsung di Task_SensorAcquisition yang memicu Task_SafetyProtection (< 50 ms) tanpa menunggu TinyML.
