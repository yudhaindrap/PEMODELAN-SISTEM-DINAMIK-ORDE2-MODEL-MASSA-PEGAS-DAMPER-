# Pemodelan Sistem Dinamik Orde 2: Massa-Pegas-Damper (Spring-Mass-Damper)
# Yudha Indra Praja - 21120123140143 - TKO C

![Python](https://img.shields.io/badge/Python-3.7%2B-blue?style=for-the-badge&logo=python)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

Repositori ini berisi implementasi Python untuk melakukan analisis dan simulasi **Sistem Orde 2** pada model mekanik **Massa-Pegas-Damper**. Proyek ini mencakup pemodelan matematika, visualisasi diagram blok, hingga analisis respon transien terhadap berbagai input.

## 📌 Deskripsi Tugas
Tugas ini bertujuan untuk memodelkan sistem dinamik fisik ke dalam persamaan matematika dan mensimulasikannya menggunakan pustaka komputasi Python. Fokus utama adalah pada sistem **Underdamped** dan bagaimana parameter fisik mempengaruhi perilaku sistem.

### ⚙️ Parameter Sistem yang Digunakan:
*   **Massa ($m$)**: $1.0 \, \text{kg}$
*   **Konstanta Pegas ($k$)**: $25.0 \, \text{N/m}$
*   **Koefisien Damping ($b$)**: $3.0 \, \text{N·s/m}$

---

## 📊 Fitur Utama Kode
Kode dalam Jupyter Notebook (`.ipynb`) ini dibagi menjadi beberapa bagian utama:

1.  **Analisis Matematis**: Penghitungan otomatis Frekuensi Natural ($\omega_n$), Rasio Damping ($\zeta$), dan Frekuensi Damped ($\omega_d$).
2.  **Fungsi Alih (Transfer Function)**: Pembentukan representasi $G(s)$ untuk analisis kontrol.
3.  **Simulasi Respon Waktu**:
    *   *Step Response* (dengan kalkulasi Overshoot dan Peak Time).
    *   *Impulse Response* (dengan visualisasi eksponensial envelope).
    *   *Ramp & Sinusoidal Response*.
4.  **Dashboard Visualisasi**: Grafik komprehensif yang mencakup:
    *   Diagram Fisik Sistem.
    *   Diagram Blok Aliran Sinyal.
    *   Perbandingan berbagai nilai $\zeta$ (Underdamped vs Overdamped).
    *   *Pole-Zero Map* pada S-Plane.
    *   Respons Frekuensi (Bode Magnitude).

---

## 🚀 Cara Menjalankan
1.  Pastikan Anda memiliki **VS Code** dan ekstensi **Jupyter** terinstal.
2.  Instal pustaka yang dibutuhkan melalui terminal:
    ```bash
    pip install numpy matplotlib scipy
