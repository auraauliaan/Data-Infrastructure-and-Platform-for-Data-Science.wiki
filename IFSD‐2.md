Halo, Selamat datang pada Wiki Infrastruktur dan Platform Untuk Sains Data. Pada Wiki ini akan dibahas mengenai Exploratory Data Analysis lengkap dengan contoh implementasi dalam suatu dataset.

**1. Exploratory Data Analysis (EDA)**
EDA adalah langkah awal penting untuk menjelajahi dan memahami dataset. Bisa melalui visualisasi, mengidentifikasi pola, mengecek konsisten data, dan lain-lain. Dengan EDA banyak hal yang bisa terjawab seperti : 
* Tipe Data
* Distribusi yang bagus dan fit
* Menganalisis faktor-faktor dan menentukan faktor penting yang mempengaruhi, dan lain-lain.

**2. Teknik dalam EDA**
* Visualisasi -> Konversi data menjadi visualisasi gambar atau chart untuk mempermudah analisis data.
* Kuantitatif -> Metode Analisis dengan angka untuk memahami karakteristik dan hubungan dalam data.

**3. Teknik Visualisasi**
* Histogram -> Menunjukkan distribusi suatu variabel.
* Box Plots -> Menampilkan  distribusi data, lengkap dengan outlier, dan lain-lain.
* Scatterplots -> Kolom X dan Y menunjukkan NUMERIK dan NUMERIK
* Mean plot, Line plot, etc

**4. Langkah-Langkah Umum pada EDA**
> Import libraries
> Read dataset
> DataOverview - Memahami data melalui basic properties (quite cool, dll)
> Data Cleaning - Menghapus data-data yang missing values, menghapus duplikat, menghapus outlier, dan lain-lain.
> Univariate Analysis - Analisis ini dilakukan untuk memahami distribusinya. Dapat dibangun dalam BoxPlot, Histogram, dan lain-lain
> Bivariate Analysis - Menganalisis hubungan antar dua variabel. Dapat dibuat dalam BoxPlot, Scatterplot, Box plot, Correlation Matrices
> Multivariate Analysis -Menganalisis hubungan antar dua atau lebih variabel

Nah itu dia sedikit mengenai EDA, di bawah ini akan didemokan dengan menggunakan dataset yang bisa diakses disini ya!
[https://drive.google.com/file/d/1IuXohrseARwgxQvoIEXjTISy9V4V2nVl/view?usp=sharing](Dataset)

**1. Import Libraries**
Import libraries yang telah disesuaikan dengan kebutuhan. Pada case ini, akan digunakan beberapa libraries seperti numpy, pandas, matplotlib, seaborn)

```import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```python
def hello_world():
    print("Hello, World!")> > 