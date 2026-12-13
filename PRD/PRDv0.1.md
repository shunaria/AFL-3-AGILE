<style>
.prd {
  max-width: 1500px;
  margin: 0 auto;
  padding: 32px 42px 56px;
  color: #f7f9ff;
  background: #0d1731;
  font-family: "Segoe UI", Arial, sans-serif;
  line-height: 1.55;
}
.prd h1 {
  margin: 0 0 24px;
  font-size: 38px;
  line-height: 1.2;
  color: #ffffff;
}
.prd h2 {
  margin: 32px 0 14px;
  padding-bottom: 12px;
  font-size: 30px;
  line-height: 1.2;
  border-bottom: 1px solid #40506c;
  color: #ffffff;
}
.prd h2.section-with-icon::before {
  content: "🔗";
  display: inline-block;
  margin-right: 12px;
  font-size: 20px;
  vertical-align: 3px;
}
.prd a {
  color: #5d96ff;
  text-decoration: underline;
}
.prd ul {
  margin: 0;
  padding-left: 28px;
}
.prd li {
  margin: 8px 0;
  font-size: 18px;
}
.overview, .objectives, .out-of-scope {
  margin: 16px 0;
  padding: 18px 24px;
  border: 1px solid #2d3a55;
  border-radius: 3px;
  background: #111d3a;
}
.objective, .out-of-scope p {
  margin: 0;
  color: #ffaaa9;
  font-size: 20px;
}
.prd table {
  width: 100%;
  margin: 16px 0 28px;
  border-collapse: collapse;
  table-layout: fixed;
  background: #111d3a;
  border: 1px solid #40506c;
  font-size: 17px;
}
.prd th, .prd td {
  border: 1px solid #40506c;
  padding: 16px 18px;
  text-align: left;
  vertical-align: top;
}
.prd th {
  color: #ffffff;
  background: #101a34;
  font-weight: 700;
}
.prd tbody tr:nth-child(even) {
  background: #15213f;
}
.success-table th:first-child, .success-table td:first-child {
  width: 34%;
}
.requirements-table th:nth-child(1) { width: 25%; }
.requirements-table th:nth-child(2) { width: 42%; }
.requirements-table th:nth-child(3) { width: 11%; }
.requirements-table th:nth-child(4) { width: 10%; }
.requirements-table th:nth-child(5) { width: 12%; }
.requirements-table td:first-child {
  font-weight: 600;
}
.assumptions-table th:first-child { width: 18%; }
.open-questions-table th:nth-child(1) { width: 34%; }
.open-questions-table th:nth-child(2) { width: 34%; }
.open-questions-table th:nth-child(3) { width: 32%; }
.milestone-link {
  margin: 14px 0 0 18px;
}
.high { color: #ffb6b6; font-weight: 700; }
.medium { color: #ffd59a; font-weight: 700; }
.low { color: #bfe0ff; font-weight: 700; }
</style>

<div class="prd" markdown="1">

# Product Requirements Document (PRD)

## <span aria-hidden="true">🔗</span> Product Overview

<div class="overview">

- **Product Owner:** Arnold Nasir
- **Target Date:** 17 May 2027
- **Document Status:** DRAFT V0.1
- **Team Members:** Arsya Aulia Amira &amp; Keihan Pradika Muzaki
- **Quick Links:**
  - Repository: https://github.com/arsyaaulia/AFL-3-AGile.git
  - Designs: [Figma](https://www.figma.com/design/tFubgM0lb7W5ZcnQqvyTIu/AFL3_Agile?node-id=0-1&amp;t=wdDyvlAXOiq7HvQp-1)
  - Loom Demo: TBD
  - Work Tracker: [Jira Backlog](https://student-team-k075u5bc.atlassian.net/jira/software/projects/AK/boards/2/backlog?atlOrigin=eyJpIjoiNzU1MOGUZNWlmMDA4NGExYjhMMDc2MDViZjZiMTNhNWJfYzI4)

</div>

## Objective

<div class="objectives">

<p class="objective">Untuk mempermudah pencarian informasi dalam platform CEdX Ciputra.</p>

</div>

## Success Metrics

<table class="success-table">
  <thead>
    <tr><th>Goal</th><th>Metric</th></tr>
  </thead>
  <tbody>
    <tr><td>Meningkatkan konsistensi tampilan UI pada berbagai halaman.</td><td>Persentase komponen UI yang memenuhi standar konsistensi warna, tipografi, tata letak, dan navigasi pada halaman yang dievaluasi.</td></tr>
    <tr><td>Mempermudah pengguna menemukan dan mengakses fitur melalui navigasi yang jelas.</td><td>Persentase pengguna yang berhasil menemukan dan mengakses fitur yang dituju tanpa bantuan.</td></tr>
    <tr><td>Memastikan elemen interaktif mudah dikenali dan dibedakan dari elemen informasi biasa.</td><td>Persentase pengguna yang berhasil membedakan elemen interaktif dan noninteraktif pada Dashboard.</td></tr>
    <tr><td>Mempermudah pengguna menemukan jalur akses menuju layanan yang dibutuhkan.</td><td>Persentase pengguna yang berhasil menemukan akses menuju E-Learning melalui jalur navigasi yang sesuai tanpa bantuan.</td></tr>
    <tr><td>Meningkatkan kemampuan chatbot dalam membantu pengguna menemukan informasi pada portal.</td><td>Persentase pertanyaan pengujian yang dijawab chatbot dengan informasi atau rujukan yang sesuai dengan fitur dan dokumen yang tersedia pada portal.</td></tr>
    <tr><td>Meningkatkan kemudahan pengguna dalam menemukan dan memahami panduan penggunaan.</td><td>Lebih dari 50% pengguna berhasil menemukan panduan yang dibutuhkan serta memahami dan menjelaskan fungsi menu setelah membaca User Guides.</td></tr>
  </tbody>
</table>

## Assumptions

<table class="assumptions-table">
  <thead>
    <tr><th>Category</th><th>Assumption</th></tr>
  </thead>
  <tbody>
    <tr><td>Users</td><td>Mahasiswa mungkin masih mengalami kesulitan memahami navigasi yang panjang, istilah menu yang kurang familier, serta jalur akses menuju fitur tertentu meskipun struktur navigasi telah disederhanakan.</td></tr>
    <tr><td>Users</td><td>Mahasiswa mungkin masih mengalami kesulitan membedakan elemen interaktif dengan elemen informasi biasa meskipun desain dan penanda visual pada Dashboard telah diperbarui.</td></tr>
    <tr><td>Users</td><td>Penyeragaman warna, tipografi, tata letak, dan komponen navigasi mungkin tidak selalu meningkatkan kenyamanan mahasiswa apabila perubahan desain belum sesuai dengan kebutuhan dan kebiasaan pengguna.</td></tr>
    <tr><td>Users</td><td>Mahasiswa mungkin masih mengalami kebingungan dalam menemukan panduan yang dibutuhkan apabila terdapat beberapa akses User Guides dengan isi dan penyajian yang berbeda, meskipun cakupan panduan telah diperluas.</td></tr>
    <tr><td>Technical Constraint</td><td>Peningkatan kemampuan chatbot dalam menemukan informasi mungkin bergantung pada ketersediaan, kelengkapan, dan keterhubungan data portal sehingga tidak semua pertanyaan dapat dijawab secara tepat.</td></tr>
  </tbody>
</table>

## Milestones

- <a class="milestone-link" href="#">Roadmap Link</a>

## Requirements

<table class="requirements-table">
  <thead>
    <tr><th>Requirement</th><th>User Story</th><th>Importance</th><th>Jira Issue</th><th>Notes</th></tr>
  </thead>
  <tbody>
    <tr><td>R-01: Consistent Color Scheme</td><td>Sebagai pengguna, saya ingin mendapatkan keseragaman warna antara Dashboard dan My Learning supaya tampilan lebih nyaman dilihat.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-02: Unified Typography</td><td>Sebagai pengguna, saya ingin tulisan memiliki hierarki visual yang jelas supaya saya dapat membedakan judul dan isi dengan mudah.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-03: Consistent Navigation</td><td>Sebagai pengguna, saya ingin tombol navigasi tetap berada pada posisi yang konsisten meskipun berpindah halaman.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-04: Consistent Buttons &amp; Icons</td><td>Sebagai pengguna, saya ingin tombol dan ikon memiliki tampilan yang jelas dan konsisten supaya mudah dikenali sebagai elemen yang dapat dipilih.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-05: Consistent Layout &amp; Spacing</td><td>Sebagai pengguna, saya ingin tata letak dan jarak antarelemen disusun secara teratur supaya mata tidak bingung saat menemukan tombol atau informasi.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-06: Consistent Interactive States</td><td>Sebagai pengguna, saya ingin menerima umpan balik visual ketika mengarahkan kursor atau berinteraksi dengan elemen supaya saya mengetahui kondisi tindakan yang sedang dilakukan.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-01</td></tr>
    <tr><td>R-07: Clickable Card Indicators</td><td>Sebagai pengguna, saya ingin kartu yang dapat diklik memiliki tanda visual sehingga saya dapat membedakannya dari kartu yang hanya menampilkan informasi.</td><td><span class="high">HIGH</span></td><td>TBD</td><td>E-02</td></tr>
    <tr><td>R-08: Clear Action Labels</td><td>Sebagai pengguna, saya ingin setiap kartu memiliki label atau petunjuk tindakan yang jelas agar saya memahami fungsi kartu dan tindakan setelah mengkliknya.</td><td><span class="high">HIGH</span></td><td>TBD</td><td>E-02</td></tr>
    <tr><td>R-09: Interactive Card Feedback</td><td>Sebagai pengguna, saya ingin kartu atau tombol yang dapat diinteraksi memberikan umpan balik saat disentuh atau diarahkan kursor.</td><td><span class="high">HIGH</span></td><td>TBD</td><td>E-02</td></tr>
    <tr><td>R-10: Clear Card Navigation</td><td>Sebagai pengguna, saya ingin mengetahui tujuan halaman sebelum mengklik kartu supaya saya tidak kesulitan mencari halaman yang dituju.</td><td><span class="high">HIGH</span></td><td>TBD</td><td>E-02</td></tr>
    <tr><td>R-11: Categorized My Activity Menu</td><td>Sebagai mahasiswa, saya ingin opsi My Activity dikelompokkan ke dalam kategori yang jelas supaya saya dapat menemukan fitur yang dibutuhkan lebih mudah.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-03</td></tr>
    <tr><td>R-12: Clear My Activity Submenu Labels</td><td>Sebagai mahasiswa, saya ingin setiap submenu memiliki label deskriptif supaya saya memahami tujuannya sebelum memilihnya.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-03</td></tr>
    <tr><td>R-13: Visual Menu Hierarchy</td><td>Sebagai mahasiswa, saya ingin membedakan menu utama dan submenu secara visual supaya saya memahami hierarki menu.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-03</td></tr>
    <tr><td>R-14: Complete User Guides</td><td>Sebagai mahasiswa, saya ingin User Guides mencakup instruksi untuk semua menu utama supaya saya dapat memahami cara menggunakan fitur portal.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-04</td></tr>
    <tr><td>R-15: Step-by-Step Instructions</td><td>Sebagai mahasiswa, saya ingin setiap panduan menyediakan instruksi langkah demi langkah supaya dapat mengikuti proses penggunaan fitur dengan mudah.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-04</td></tr>
    <tr><td>R-16: Visual Illustrations in Guides</td><td>Sebagai mahasiswa, saya ingin setiap panduan menyertakan tangkapan layar atau ilustrasi visual saat diperlukan supaya instruksi lebih mudah dipahami.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-04</td></tr>
    <tr><td>R-17: Accessible Guide Navigation</td><td>Sebagai mahasiswa, saya ingin dapat kembali ke daftar panduan atau berpindah antarpanduan dengan mudah tanpa mengulang pencarian dari awal.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-04</td></tr>
    <tr><td>R-18: Improved Chatbot Information Accessibility</td><td>Sebagai pengguna, saya ingin chatbot memberikan informasi yang lebih lengkap dan mudah dipahami melalui portal.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-04</td></tr>
    <tr><td>R-19: Consistent Online Catalog Interface</td><td>Sebagai pengguna, saya ingin tampilan Online Catalog memiliki desain yang konsisten agar dapat digunakan dan dipahami dengan nyaman.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-05</td></tr>
    <tr><td>R-20: Consistent User Guides Across Access Points</td><td>Sebagai pengguna, saya ingin isi dan tampilan User Guides konsisten pada seluruh titik akses agar mendapatkan informasi panduan yang sama tanpa kebingungan.</td><td><span class="low">LOW</span></td><td>TBD</td><td>E-03</td></tr>
  </tbody>
</table>

## Out of Scope

<div class="out-of-scope">

<p>Pengembangan proyek ini hanya berfokus pada perbaikan tampilan antarmuka pengguna (UI) dengan tetap mempertahankan fungsi sistem yang sudah tersedia. Perombakan sistem, perubahan pada backend dan database, serta penambahan atau penghapusan fitur tidak termasuk dalam ruang lingkup pengembangan.</p>

</div>

## Design

- [Figma](https://www.figma.com/design/tFubgM0lb7W5ZcnQqvyTIu/AFL3_Agile?node-id=0-1&amp;t=wdDyvlAXOiq7HvQp-1)

## Open Questions

<table class="open-questions-table">
  <thead>
    <tr><th>Question</th><th>Answer</th><th>Date Answered</th></tr>
  </thead>
  <tbody>
    <tr><td>Bagian mana yang dirasa paling sulit dinavigasi oleh pengguna?</td><td>Akan diberikan jawaban setelah testing.</td><td>TBA</td></tr>
    <tr><td>Bagaimana UI yang baru dapat diukur kualitasnya?</td><td>Melalui user testing, pengujian konsistensi UI, dan pencocokan hasil terhadap success metrics.</td><td>TBA</td></tr>
  </tbody>
</table>

</div>