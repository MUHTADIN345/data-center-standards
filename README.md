# data-center-standards

### 1. Uptime Institute Tier I–IV
Uptime Institute Tier I–IV adalah standar yang digunakan untuk mengklasifikasikan tingkat keandalan sebuah data center berdasarkan ketersediaan layanan (uptime) dan tingkat redundansi infrastruktur.  

- Tier I *Basic Capacity*, yaitu data center sederhana yang tidak memiliki komponen redundansi, sehingga akan mengalami downtime saat dilakukan maintenance dengan tingkat ketersediaan sekitar 99,67% per tahun atau setara 28 jam downtime.  

- Tier II *Redundant Capacity*, di mana sudah ada komponen penting yang redundan seperti UPS dan generator cadangan, namun masih memiliki *single point of failure*, dengan uptime sekitar 99,75% atau 22 jam downtime per tahun.  

- Tier III *Concurrently Maintainable*, artinya semua sistem dapat dilakukan perawatan tanpa harus mematikan operasi karena sudah dilengkapi dengan jalur daya ganda (primary dan backup), sehingga uptime meningkat hingga 99,98% atau hanya sekitar 1,6 jam downtime per tahun.  

- Tier IV adalah tingkat tertinggi yang disebut *Fault Tolerant*, yaitu sistem sepenuhnya redundan dan tahan terhadap kegagalan, tanpa ada *single point of failure*, dengan uptime mencapai 99,99% atau sekitar 26 menit downtime per tahun. Semakin tinggi level tier, maka semakin tinggi pula biaya yang dibutuhkan, namun memberikan keandalan yang sangat tinggi sehingga cocok untuk bisnis kritikal seperti perbankan, e-commerce, maupun fintech.  

---

### 2. TIA-942
**TIA-942** atau nama lengkapnya *ANSI/TIA-942 Telecommunications Infrastructure Standard for Data Centers* adalah standar yang diterbitkan oleh **Telecommunications Industry Association (TIA)** yang berfokus pada infrastruktur fisik sebuah data center.  

Standar ini tidak hanya membahas uptime seperti pada Uptime Institute, tetapi jauh lebih luas karena mencakup aspek desain dan praktik terbaik dalam pembangunan serta pengelolaan data center. Beberapa elemen penting dalam TIA-942 antara lain topologi jaringan, penggunaan kabel fiber dan tembaga, sistem power supply dan pendingin (cooling), keamanan fisik, hingga perencanaan *disaster recovery* untuk menjamin keberlangsungan operasional ketika terjadi gangguan besar.  

Perbedaan utamanya dengan standar Uptime Institute adalah jika Uptime lebih menekankan pada klasifikasi tingkat ketersediaan layanan (Tier I–IV), maka TIA-942 memberikan panduan detail mengenai bagaimana data center harus dirancang, dibangun, dan dikelola dari sisi teknis maupun infrastruktur agar dapat mencapai tingkat performa dan keandalan yang diharapkan.  

---

### 3. ISO/IEC 27001
**ISO/IEC 27001** adalah standar internasional yang mengatur tentang *Information Security Management System (ISMS)* yang diterbitkan oleh **ISO (International Organization for Standardization)** dan **IEC (International Electrotechnical Commission)**.  

Standar ini berfokus pada manajemen keamanan informasi secara menyeluruh, bukan hanya dari sisi teknologi, melainkan juga kebijakan, prosedur, dan kontrol organisasi. Prinsip utama dari ISO/IEC 27001 didasarkan pada konsep *CIA Triad*, yaitu:  
- **Confidentiality** → memastikan hanya pihak berhak yang dapat mengakses data.  
- **Integrity** → menjamin data tetap akurat dan tidak dimodifikasi secara sembarangan.  
- **Availability** → memastikan data selalu tersedia saat dibutuhkan.  

Organisasi yang menerapkan ISO/IEC 27001 diwajibkan memiliki kebijakan keamanan informasi yang jelas, melakukan *risk assessment* serta *risk treatment*, menerapkan kontrol keamanan baik teknis maupun non-teknis, serta menjalani audit berkala oleh auditor eksternal.  

Manfaat penerapan standar ini antara lain diakui secara global sebagai bukti komitmen terhadap keamanan informasi, meningkatkan kepercayaan pelanggan maupun mitra bisnis, serta membantu organisasi memenuhi kepatuhan regulasi seperti **GDPR** atau **Undang-Undang Perlindungan Data Pribadi (UU PDP)**.  

---

### 4. Kesimpulan
Ketiga standar di atas memiliki fokus yang berbeda namun saling melengkapi. **Uptime Institute Tier I–IV** berfokus pada tingkat keandalan dan ketersediaan layanan data center, **TIA-942** memberikan panduan detail mengenai desain dan infrastruktur fisik data center, sedangkan **ISO/IEC 27001** mengatur sistem manajemen keamanan informasi secara menyeluruh. Dengan menggabungkan ketiganya, sebuah organisasi dapat membangun dan mengelola data center yang tidak hanya andal dan efisien, tetapi juga aman serta sesuai standar internasional.  
