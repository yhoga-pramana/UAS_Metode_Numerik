# Tugas Metode Numerik Bab 11

Repository ini berisi implementasi berbagai metode numerik menggunakan Python berdasarkan Problem 11.1 – 11.28.

## Deskripsi

Project ini dibuat untuk memenuhi UAS mata kuliah **Metode Numerik**. Seluruh program ditulis menggunakan Python dan dijalankan menggunakan **Jupyter Notebook (.ipynb)**.

Materi yang dibahas meliputi:

* Sistem Persamaan Linear
* LU Decomposition
* Cholesky Decomposition
* Thomas Algorithm
* Gauss-Seidel Method
* Jacobi Method
* Condition Number
* Hilbert Matrix
* Vandermonde Matrix
* Sistem Persamaan Nonlinear
* Finite Difference Method

---

## Struktur Folder

```text
├── Problem_11_1.ipynb
├── Problem_11_2.ipynb
├── Problem_11_3.ipynb
├── ...
├── Problem_11_28.ipynb
└── README.md
```

---

## Persyaratan

Pastikan Python sudah terinstal pada komputer.

Versi yang direkomendasikan:

```text
Python 3.10+
```

Cek versi Python:

```bash
python --version
```

atau

```bash
python3 --version
```

---

## Instalasi Library

Install seluruh library yang digunakan dengan perintah berikut:

```bash
pip install numpy scipy matplotlib jupyter
```

Jika menggunakan Anaconda:

```bash
conda install numpy scipy matplotlib jupyter
```

---

## Library yang Digunakan

### NumPy

Digunakan untuk:

* Operasi matriks
* Sistem persamaan linear
* Invers matriks
* Operasi numerik

Import:

```python
import numpy as np
```

---

### SciPy

Digunakan untuk:

* LU Decomposition
* Nonlinear Equation Solver (fsolve)
* Hilbert Matrix

Import:

```python
from scipy.linalg import lu_factor, lu_solve
from scipy.linalg import hilbert
from scipy.optimize import fsolve
```

---

### Matplotlib

Digunakan untuk:

* Visualisasi grafik
* Analisis hasil numerik

Import:

```python
import matplotlib.pyplot as plt
```

---

## Menjalankan Jupyter Notebook

Masuk ke folder project:

```bash
cd nama-folder-project
```

Jalankan Jupyter Notebook:

```bash
jupyter notebook
```

atau

```bash
jupyter lab
```

Kemudian buka file notebook yang ingin dijalankan.

---

## Cara Menjalankan Program

1. Buka file notebook (`.ipynb`)
2. Jalankan sel Markdown untuk membaca deskripsi soal
3. Jalankan sel Code menggunakan:

```text
Shift + Enter
```

4. Hasil output akan muncul tepat di bawah sel kode.

---

## Catatan

* Beberapa problem menggunakan metode iteratif sehingga hasil dapat sedikit berbeda akibat pembulatan numerik.
* Pastikan seluruh library telah terinstal sebelum menjalankan notebook.
* Jika muncul error terkait SciPy, lakukan update package:

```bash
pip install --upgrade scipy
```

---

## Author

Nama : [I Gede Yhoga Pramana]

Mata Kuliah : Metode Numerik

Kelas : TI B

Universitas : [Universitas Tadulako]

Tahun : 2026
