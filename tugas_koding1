import streamlit as st
import pandas as pd
import random

# Konfigurasi Halaman
st.set_page_config(
    page_title="Media Pembelajaran Berpikir Komputasional",
    page_icon="🤖",
    layout="wide",
    initial_sidebar_state="expanded"
)

# --- CSS Custom untuk Styling ---
st.markdown("""
    <style>
    .main-header {
        font-size: 2.5rem;
        color: #1f77b4;
        font-weight: bold;
        text-align: center;
        margin-bottom: 20px;
    }
    .sub-header {
        font-size: 1.5rem;
        color: #2ca02c;
        font-weight: bold;
        margin-top: 20px;
    }
    .card {
        padding: 20px;
        border-radius: 10px;
        background-color: #f8f9fa;
        border: 1px solid #dee2e6;
        margin-bottom: 15px;
    }
    </style>
""", unsafe_allow_html=True)

# --- Sidebar Navigasi ---
st.sidebar.title("🧭 Navigasi Menu")
menu = st.sidebar.radio("Pilih Menu:", [
    "🏠 Beranda & Tujuan",
    "📚 Materi Pembelajaran",
    "🎮 Simulasi Interaktif",
    "📝 LKPD Digital",
    "❓ Quiz Evaluasi"
])

# ==========================================
# 1. BERANDA & TUJUAN PEMBELAJARAN
# ==========================================
if menu == "🏠 Beranda & Tujuan":
    st.markdown('<div class="main-header">🤖 Media Pembelajaran Berpikir Komputasional</div>', unsafe_allow_html=True)
    st.markdown("""
    Selamat datang di media pembelajaran interaktif! Media ini dirancang untuk membantu Anda memahami dan menerapkan konsep **Berpikir Komputasional** dalam memecahkan berbagai permasalahan sehari-hari yang kompleks secara sistematis dan efisien.
    """)
    
    st.image("https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&q=80", use_container_width=True)
    
    col1, col2 = st.columns(2)
    with col1:
        st.markdown("""
        ### 🎯 Tujuan Pembelajaran
        > **"Siswa mampu menerapkan cara berpikir komputasional guna memecahkan masalah sehari-hari yang rumit."**
        """)
    with col2:
        st.markdown("""
        ### 📌 Peta Materi
        1. **Dekomposisi:** Memecah masalah besar menjadi bagian kecil.
        2. **Pengenalan Pola:** Mencari kesamaan atau tren.
        3. **Abstraksi:** Menyederhanakan informasi dan mengabaikan detail tidak penting.
        4. **Algoritma:** Menyusun langkah-langkah solusi logis.
        """)

# ==========================================
# 2. MATERI PEMBELAJARAN
# ==========================================
elif menu == "📚 Materi Pembelajaran":
    st.markdown('<div class="main-header">📚 Konsep Dasar Berpikir Komputasional</div>', unsafe_allow_html=True)
    
    tab1, tab2, tab3, tab4 = st.tabs(["1. Dekomposisi", "2. Pengenalan Pola", "3. Abstraksi", "4. Algoritma"])
    
    with tab1:
        st.subheader("Dekomposisi (Decomposition)")
        st.write("Proses memecah masalah yang rumit atau besar menjadi bagian-bagian yang lebih kecil, lebih mudah dikelola, dan lebih mudah diselesaikan satu per satu.")
        st.info("💡 **Contoh Sehari-hari:** Mempersiapkan acara pementasan seni sekolah dibagi menjadi divisi-divisi: konsumsi, dekorasi, panggung, dan perizinan.")
        
    with tab2:
        st.subheader("Pengenalan Pola (Pattern Recognition)")
        st.write("Kemampuan untuk mengenali persamaan, tren, atau keteraturan dalam data maupun masalah yang sedang diselesaikan.")
        st.info("💡 **Contoh Sehari-hari:** Memperkirakan waktu kemacetan jalan raya berdasarkan hari dan jam tertentu yang polanya selalu berulang.")

    with tab3:
        st.subheader("Abstraksi (Abstraction)")
        st.write("Memfokuskan diri pada informasi yang penting saja dan mengabaikan detail kecil yang tidak relevan.")
        st.info("💡 **Contoh Sehari-hari:** Saat melihat peta Google Maps, kita fokus pada rute dan waktu tempuh, tanpa harus memikirkan jumlah daun di pohon sepanjang jalan.")

    with tab4:
        st.subheader("Algoritma (Algorithm Design)")
        st.write("Menyusun langkah-langkah atau aturan instruksi yang berurutan, logis, dan pasti untuk menyelesaikan suatu masalah.")
        st.info("💡 **Contoh Sehari-hari:** Langkah-langkah membuat secangkir kopi secara urut mulai dari menyiapkan cangkir, air panas, hingga mengaduk.")

    st.markdown("---")
    st.subheader("📊 Tabel Perbandingan Pilar Berpikir Komputasional")
    
    data_pilar = {
        "Pilar Utama": ["Dekomposisi", "Pengenalan Pola", "Abstraksi", "Algoritma"],
        "Fokus Utama": ["Memecah Masalah", "Mencari Tren/Pola", "Menyaring Informasi", "Langkah Penyelesaian"],
        "Pertanyaan Kunci": ["Bagian apa saja?", "Adakah kesamaan?", "Apa yang penting?", "Bagaimana urutannya?"]
    }
    df_pilar = pd.DataFrame(data_pilar)
    st.table(df_pilar)

# ==========================================
# 3. SIMULASI INTERAKTIF
# ==========================================
elif menu == "🎮 Simulasi Interaktif":
    st.markdown('<div class="main-header">🎮 Simulasi: Optimasi Rute Pengantaran Kurir</div>', unsafe_allow_html=True)
    st.write("Gunakan prinsip **Algoritma & Abstraksi** untuk memilih urutan rute pengantaran paket tercepat dan paling efisien bagi seorang kurir.")
    
    # Data Simulasi menggunakan Pandas
    data_rute = pd.DataFrame({
        "Titik Tujuan": ["Gudang Utama", "Toko A (Jl. Merdeka)", "Toko B (Jl. Sudirman)", "Toko C (Jl. Diponegoro)"],
        "Jarak dari Gudang (Km)": [0, 5, 12, 8],
        "Perkiraan Waktu (Menit)": [0, 10, 25, 15]
    })
    
    st.dataframe(data_rute, use_container_width=True)
    
    st.markdown("### 🕹️ Uji Coba Urutan Pengantaran")
    pilihan_1 = st.selectbox("Langkah 1 - Kunjungi Tujuan Pertama:", ["Toko A", "Toko B", "Toko C"])
    pilihan_2 = st.selectbox("Langkah 2 - Kunjungi Tujuan Kedua:", ["Toko A", "Toko B", "Toko C"])
    pilihan_3 = st.selectbox("Langkah 3 - Kunjungi Tujuan Ketiga:", ["Toko A", "Toko B", "Toko C"])
    
    if st.button("🚀 Hitung Efisiensi Rute"):
        if len(set([pilihan_1, pilihan_2, pilihan_3])) < 3:
            st.error("⚠️ Setiap toko harus dikunjungi tepat satu kali!")
        else:
            st.success("🎉 Berhasil! Anda telah menerapkan langkah Algoritma secara berurutan.")
            st.balloons()

# ==========================================
# 4. LKPD DIGITAL
# ==========================================
elif menu == "📝 LKPD Digital":
    st.markdown('<div class="main-header">📝 Lembar Kerja Peserta Didik (LKPD)</div>', unsafe_allow_html=True)
    st.write("Selesaikan studi kasus di bawah ini dengan menerapkan 4 pilar Berpikir Komputasional.")
    
    st.markdown("### 📌 Studi Kasus: Manajemen Kantin Sekolah yang Padat")
    st.write("Siswa sering mengeluh antrean di kantin sekolah sangat panjang saat jam istirahat sehingga banyak siswa tidak sempat makan.")
    
    nama_siswa = st.text_input("Nama Lengkap Siswa:")
    kelas = st.text_input("Kelas:")
    
    with st.form("lkpd_form"):
        st.markdown("**1. Dekomposisi:** Bagaimanakah masalah antrean kantin ini dipecah ke dalam sub-masalah?")
        jawaban_1 = st.text_area("Tuliskan dekomposisi masalah di sini...")
        
        st.markdown("**2. Pengenalan Pola:** Pola apa yang biasanya menyebabkan antrean menumpuk di jam-jam tertentu?")
        jawaban_2 = st.text_area("Tuliskan analisis pola di sini...")
        
        st.markdown("**3. Abstraksi:** Informasi apa saja yang *paling penting* untuk dicatat guna mempercepat transaksi?")
        jawaban_3 = st.text_area("Tuliskan bentuk abstraksi di sini...")
        
        st.markdown("**4. Algoritma:** Susun langkah-langkah solusi sistem pemesanan makanan digital yang baru!")
        jawaban_4 = st.text_area("Tuliskan rancangan algoritma di sini...")
        
        submitted = st.form_submit_button("📤 Kirim LKPD")
        if submitted:
            if nama_siswa and kelas:
                st.success(f"Terima kasih, {nama_siswa} dari kelas {kelas}. LKPD Anda berhasil direkam!")
            else:
                st.warning("Mohon isi Nama dan Kelas terlebih dahulu sebelum mengirim.")

# ==========================================
# 5. QUIZ EVALUASI (10 SOAL PG, 5 OPSI)
# ==========================================
elif menu == "❓ Quiz Evaluasi":
    st.markdown('<div class="main-header">❓ Quiz Evaluasi Pemahaman</div>', unsafe_allow_html=True)
    st.write("Jawablah 10 soal pilihan ganda berikut dengan memilih 1 opsi jawaban yang paling tepat.")
    
    with st.form("quiz_form"):
        # Soal 1
        st.markdown("**1. Proses memecah masalah besar dan kompleks menjadi bagian-bagian kecil yang lebih mudah dikelola disebut...**")
        q1 = st.radio("Pilih jawaban:", [
            "A. Abstraksi", 
            "B. Dekomposisi", 
            "C. Pengenalan Pola", 
            "D. Algoritma", 
            "E. Generalisasi"
        ], key="q1")

        # Soal 2
        st.markdown("**2. Kemampuan untuk melihat persamaan atau karakteristik yang sama di antara berbagai masalah dinamakan...**")
        q2 = st.radio("Pilih jawaban:", [
            "A. Pengenalan Pola", 
            "B. Dekomposisi", 
            "C. Algoritma", 
            "D. Abstraksi", 
            "E. Evaluasi"
        ], key="q2")

        # Soal 3
        st.markdown("**3. Menyaring informasi yang rumit dan hanya berfokus pada informasi penting yang relevan dengan masalah merupakan konsep dari...**")
        q3 = st.radio("Pilih jawaban:", [
            "A. Algoritma", 
            "B. Dekomposisi", 
            "C. Abstraksi", 
            "D. Pola Data", 
            "E. Automasi"
        ], key="q3")

        # Soal 4
        st.markdown("**4. Urutan langkah-langkah logis dan sistematis untuk menyelesaikan suatu masalah disebut...**")
        q4 = st.radio("Pilih jawaban:", [
            "A. Dekomposisi", 
            "B. Abstraksi", 
            "C. Pola", 
            "D. Algoritma", 
            "E. Simulasi"
        ], key="q4")

        # Soal 5
        st.markdown("**5. Saat seorang koki merencanakan pembuatan kue dengan memisahkan bahan basah, bahan kering, dan alat panggang, ia sedang menerapkan...**")
        q5 = st.radio("Pilih jawaban:", [
            "A. Dekomposisi", 
            "B. Algoritma", 
            "C. Abstraksi", 
            "D. Pengenalan Pola", 
            "E. Visualisasi"
        ], key="q5")

        # Soal 6
        st.markdown("**6. Manakah di bawah ini yang merupakan contoh penerapan berpikir komputasional dalam kehidupan sehari-hari?**")
        q6 = st.radio("Pilih jawaban:", [
            "A. Menghafal seluruh nomor telepon di buku kontak", 
            "B. Membuat jadwal harian terstruktur untuk membagi waktu belajar dan istirahat", 
            "C. Membiarkan kamar berantakan tanpa dibersihkan", 
            "D. Menebak jawaban ujian secara acak", 
            "E. Membaca buku tanpa tujuan yang jelas"
        ], key="q6")

        # Soal 7
        st.markdown("**7. Mengapa abstraksi sangat penting dalam merancang sistem komputer atau pemecahan masalah?**")
        q7 = st.radio("Pilih jawaban:", [
            "A. Agar masalah menjadi semakin rumit", 
            "B. Agar semua detail kecil harus diikutsertakan", 
            "C. Agar kita dapat mengabaikan detail yang tidak relevan dan fokus pada inti masalah", 
            "D. Agar komputer bekerja lebih lambat", 
            "E. Agar tidak perlu membuat algoritma"
        ], key="q7")

        # Soal 8
        st.markdown("**8. Jika kita melihat tren bahwa setiap hari Senin jalan raya menuju sekolah selalu macet pukul 06.30, pilar apa yang sedang digunakan?**")
        q8 = st.radio("Pilih jawaban:", [
            "A. Dekomposisi", 
            "B. Pengenalan Pola", 
            "C. Abstraksi", 
            "D. Algoritma", 
            "E. Rekursif"
        ], key="q8")

        # Soal 9
        st.markdown("**9. Dalam menyusun algoritma, sifat utama yang harus dimiliki oleh langkah-langkah penyelesaian adalah...**")
        q9 = st.radio("Pilih jawaban:", [
            "A. Acak dan membingungkan", 
            "B. Berurutan dan logis", 
            "C. Rahasia dan tersembunyi", 
            "D. Panjang dan kompleks", 
            "E. Berubah-ubah setiap saat"
        ], key="q9")

        # Soal 10
        st.markdown("**10. Apa manfaat utama dari Berpikir Komputasional bagi siswa dalam menghadapi masalah rumit?**")
        q10 = st.radio("Pilih jawaban:", [
            "A. Menyelesaikan masalah secara efektif, efisien, dan terstruktur", 
            "B. Membuat masalah menjadi tidak dapat diselesaikan", 
            "C. Menghindari segala bentuk tugas sekolah", 
            "D. Bergantung sepenuhnya pada orang lain", 
            "E. Mengabaikan logika dalam mengambil keputusan"
        ], key="q10")

        submit_quiz = st.form_submit_button("🏁 Selesai & Nilai Quiz")

        if submit_quiz:
            # Kunci Jawaban
            kunci = {
                "q1": "B. Dekomposisi",
                "q2": "A. Pengenalan Pola",
                "q3": "C. Abstraksi",
                "q4": "D. Algoritma",
                "q5": "A. Dekomposisi",
                "q6": "B. Membuat jadwal harian terstruktur untuk membagi waktu belajar dan istirahat",
                "q7": "C. Agar kita dapat mengabaikan detail yang tidak relevan dan fokus pada inti masalah",
                "q8": "B. Pengenalan Pola",
                "q9": "B. Berurutan dan logis",
                "q10": "A. Menyelesaikan masalah secara efektif, efisien, dan terstruktur"
            }
            
            skor = 0
            jawaban_user = {"q1": q1, "q2": q2, "q3": q3, "q4": q4, "q5": q5, "q6": q6, "q7": q7, "q8": q8, "q9": q9, "q10": q10}
            
            for key, val in kunci.items():
                if jawaban_user[key] == val:
                    skor += 10
            
            st.markdown(f"### 🏆 Hasil Nilai Anda: {skor} / 100")
            if skor >= 80:
                st.success("Luar biasa! Anda sudah sangat menguasai konsep Berpikir Komputasional.")
            elif skor >= 60:
                st.warning("Cukup baik! Tingkatkan lagi pemahaman pada materi yang masih keliru.")
            else:
                st.error("Tetap semangat! Silakan pelajari ulang menu Materi Pembelajaran.")
