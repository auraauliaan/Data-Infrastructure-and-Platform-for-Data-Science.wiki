Halo, Selamat datang pada Wiki Infrastruktur dan Platform Untuk Sains Data. Pada Wiki ini akan dibahas mengenai Exploratory Data Analysis lengkap dengan contoh implementasi dalam suatu dataset.

Code dan Output lebih jelas dapat dilihat 

https://github.com/auraauliaan/Infrastruktur-dan-Platform-Untuk-Sains-Data/blob/main/code_IFSD_2.ipynb 

# 1. Exploratory Data Analysis (EDA)
EDA adalah langkah awal penting untuk menjelajahi dan memahami dataset. Bisa melalui visualisasi, mengidentifikasi pola, mengecek konsisten data, dan lain-lain. Dengan EDA banyak hal yang bisa terjawab seperti : 
* Tipe Data
* Distribusi yang bagus dan fit
* Menganalisis faktor-faktor dan menentukan faktor penting yang mempengaruhi, dan lain-lain.

# 2. Teknik dalam EDA
* Visualisasi -> Konversi data menjadi visualisasi gambar atau chart untuk mempermudah analisis data.
* Kuantitatif -> Metode Analisis dengan angka untuk memahami karakteristik dan hubungan dalam data.

# 3. Teknik Visualisasi
* Histogram -> Menunjukkan distribusi suatu variabel.
* Box Plots -> Menampilkan  distribusi data, lengkap dengan outlier, dan lain-lain.
* Scatterplots -> Kolom X dan Y menunjukkan NUMERIK dan NUMERIK
* Mean plot, Line plot, etc

# 4. Langkah-Langkah Umum pada EDA
*  Import libraries
*  Read dataset
*  DataOverview - Memahami data melalui basic properties (quite cool, dll)
*  Data Cleaning - Menghapus data-data yang missing values, menghapus duplikat, menghapus outlier, dan lain-lain.
*  Univariate Analysis - Analisis ini dilakukan untuk memahami distribusinya. Dapat dibangun dalam BoxPlot, Histogram, dan lain-lain
*  Bivariate Analysis - Menganalisis hubungan antar dua variabel. Dapat dibuat dalam BoxPlot, Scatterplot, Box plot, Correlation Matrices
*  Multivariate Analysis -Menganalisis hubungan antar dua atau lebih variabel

Nah itu dia sedikit mengenai EDA, di bawah ini akan didemokan dengan menggunakan dataset yang bisa diakses disini ya!
[https://drive.google.com/file/d/1IuXohrseARwgxQvoIEXjTISy9V4V2nVl/view?usp=sharing](Dataset)

## 1. Import Libraries
Import libraries yang telah disesuaikan dengan kebutuhan. Pada case ini, akan digunakan beberapa libraries seperti numpy, pandas, matplotlib, seaborn)

```import pandas as pd #untuk mengolah, menganalisis, dan memanipulasi data
import numpy as np #untuk membersihkan, transformasi, dan lain-lain
import matplotlib.pyplot as plt #untuk visualisasi data 
import seaborn as sns #untuk visualisasi data
```

## 2. Read and Load Dataset
Sebelumnya, lakukan upload file pada satu folder yang sama dan lakukan read dataset menggunakan pandas

```
data = pd.read_csv('Virtual_Reality_in_Education_Impact.csv')
data
```
## 3. Data Overview

Sebelumnya pastikan untuk mengetahui setiap kolomnya dan tipe datanya, berikut penjelasan setiap kolomnya : 

***
**Data Understanding**

Student_ID -> kode unik (str)

Age -> Umur(int)

Gender -> Jenis Kelamin(kategorikal)

Grade_Level -> Tingkat Pendidikan(kategorikal)

Field_of_Study -> Jurusan(kategorikal)

Usage_of_VR_in_Education -> Survei penggunaan VR(Kategorikal yes/no)

Hours_of_VR_Usage_Per_Week -> Jumlah jam penggunaan VR per minggu oleh siswa(int)

Engagement_Level -> Tingkat keterlibatan siswa menggunaka VR(1 rendah, 5 tinggi)

Improvement_in_Learning_Outcomes -> pengaruh dalam hasil belajar(kategorikal yes/no)

Subject -> mata pelajaran yang diambil dan menggunakan VR (kategorikal)

Instructor_VR_Proficiency -> Tingkat kemahiran instruktur dalam menggunakan VR(kategorikal)

Perceived_Effectiveness_of_VR -> Persepsi siswa tentang seberapa efektif VR dalam pendidikan, dinilai pada skala 1-5(int)

Access_to_VR_Equipment -> apakah siswa memiliki akses ke perangkat VR (Kategorikal (Yes/No))

Impact_on_Creativity -> apakah penggunaan VR meningkatkan kreativitas siswa(Kategorikal (Yes/No))

Stress_Level_with_VR_Usage -> Tingkat stres yang dirasakan siswa saat menggunakan VR, biasanya dinilai pada skala dari 1 hingga 5 (1: rendah, 5: tinggi)(int)

Collaboration_with_Peers_via_VR -> Apakah siswa dapat berkolaborasi dengan teman sebaya melalui penggunaan VR (Kategorikal (Yes/No))

Feedback_from_Educators_on_VR -> Umpan balik yang diberikan oleh pendidik mengenai penggunaan VR (kategorikal)

Interest_in_Continuing_VR_Based_Learning -> Minat siswa untuk terus menggunakan VR dalam pembelajaran di masa depan(kategorikal yes/no)

Region -> wilayah tempat siswa (kategorikal)

School_Support_for_VR_in_Curriculum -> Apakah sekolah mendukung penggunaan VR dalam kurikulum (Kategorikal (Yes/No))

***

Selanjutnya, lakukan Data Overview yaitu memahami setiap isi dari dataset

`
a. head #untuk melihat top 5 dataset tersebut
`
```
data.head()
```
` 
b. describe() #untuk melihat summary statisctic dari dataset tersebut
` 

``` 
data.describe()
``` 

`
c. info() #untuk mengecek missing values dan tipe data
`

```
data.info()
```

## 4. Data Cleaning

Setelah mengetahui kolom yang null menggunakan info, bisa dilakukan pengecekan ulang menggunakan `isnull().sum()`

``` 
data.isnull().sum()
```
Jika pada dataset yang lain terdapat missing values, gunakan `fillna()`.
Untuk pengisian missing values bisa menggunakan mean, median, modus, bfill, ffil, dan metode pengisian missing values lainnya. Karena tidak terdapat missing values pada dataset diatas, maka akan dilanjutkan ke tahap selanjutnya.

Jika ingin mengecek duplicated data, bisa menggunakan kode berikut : 

```
data.duplicated().sum()
```

Jika terdapat duplicated data, maka bisa menggunakan kode berikut : 
```
data.drop_duplicates(inplace=True)
```
Karena tidak ditemukan duplicated data maka bisa diteruskan ke tahap selanjutnya

## 5. Univariate Analysis

```
#melihat distribusi usia dengan histogram
plt.hist(data['Age'], bins=10, color='green', edgecolor='black') #mengambil data age dengan jumlah bar 10 berwarna hijau dan garis tepi berwarna hitam
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal dengan - 
plt.xlabel('Usia') #memberikan label x dengan usia
plt.ylabel('Frekuensi') #memberikan label y dengan Frekuensi
plt.title('Distribusi Usia') #memberikan judul distribusi usia
plt.show()
```

```
#membuat boxplot usia
plt.boxplot(data['Age']) #membuat boxplot dengan kolom Age
plt.grid(axis='y', linestyle='-', alpha=0.5) #membuat garis vertikal, dan alpha adalah opacity garis
plt.xlabel('Usia') #membuat label x menjadi Usia
plt.title('Boxplot Usia') #membuat judulnya
plt.show()
```
```
#melihat distribusi tingkat pendidikan
tingkat_pendidikan = data['Grade_Level'].value_counts().reset_index() #menghitung data Grade Level
major.columns = ['Grade_Level', 'Count'] #menggatikan kolom menjadi Grade_Level dan count
sns.barplot(data=major, x='Grade_Level', y='Count', palette='rocket') #membuat barplot menggunakan kolom major dengan sb x dan y dengan palette rocket
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal
plt.title('Distribusi Tingkat Pendidikan')
plt.xlabel('Tingkat Pendidikan') #membuat label x 
plt.ylabel('Frekuensi') #membuat label y
plt.show()
```

```
#melihat distribusi gender
gender = data['Gender'].value_counts().reset_index() #membuat histogram dengan menghitung data gender
gender.columns = ['Gender', 'count'] #membuat kolom Gender dan count
colors = ['#003f5c', '#7a5195', '#ef5675', '#ffa600'] #menentukan pewarnaan
fig, ax = plt.subplots(figsize=(6,6)) #ukuran pie chart
ax.pie(gender['count'], labels=gender['Gender'], autopct='%1.1f%%', startangle=90, colors=colors) #pemberian warna dan persentase
#startangle = 90 mengatur rotasi pie chart dari 90 agar bagus
plt.title('Distribusi gender') #membuat judul
plt.show()
```
```
#box plot penggunaan VR dan Persepsi Efektivitas Vr
plt.figure(figsize=(10, 5)) #ukuran figure
sns.boxplot(data=data[['Hours_of_VR_Usage_Per_Week', 'Perceived_Effectiveness_of_VR']]) #membuat 2 boxplot dalam satu chart
plt.title('Box Plot untuk Jam Penggunaan VR dan Persepsi Efektivitas VR') #membuat judul
plt.ylabel('Nilai') #membuat y label
plt.show()
```
```
#Distribusi Jurusan
major = data['Field_of_Study'].value_counts().reset_index() #menghitung Field of Study
major.columns = ['Field', 'Count'] #membuat kolom Field dan count
sns.barplot(data=major, x='Field', y='Count', palette='pastel') #membuat barplot menggunakan data major dengan sb x dan y dan warna yang sudah tertera
plt.title('Distribusi Jurusan') #membuat judul
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis y
plt.xlabel('Jurusan') #membuat label x
plt.ylabel('Jumlah') #membuat label y
plt.show()
```
```
#Distribusi Level Stress saat menggunakan VR
stresslevel = data['Stress_Level_with_VR_Usage'].value_counts().reset_index() #membuat histogram dan menghitung data stress
stresslevel.columns = ['Stress_Level_with_VR_Usage', 'count'] #mengganti kolom
colors = ['#950014', '#d599a1', '#b54d5b'] #pewarnaan
fig, ax = plt.subplots(figsize=(6,6)) #ukuran pie chart
ax.pie(stresslevel['count'], labels=stresslevel['Stress_Level_with_VR_Usage'], autopct='%1.1f%%', startangle=90, colors=colors)
#startangle = 90 mengatur rotasi pie chart dari 90 agar bagus
plt.title('Distribusi Level Stress Saat Menggunakan VR') #membuat judul
plt.show()
```
```
#Distribusi Asal Negara
negara = data['Region'].value_counts().reset_index() #menghitung data region
negara.columns = ['Region', 'Count'] #menggantikan kolom
sns.barplot(data=negara, x='Region', y='Count', palette='hls') #membuat barplot dengan data negara dengan sb x dan y dan palette tertera
plt.title('Distribusi Asal Negara') #membuat judul
```
```
aksesvr = data['Access_to_VR_Equipment'].value_counts().reset_index() #menghitung data access
aksesvr.columns = ['Access_to_VR_Equipment', 'count'] #menghitung kolom
colors = ['#0e7d7b', '#87bebd'] #pewarnaan
fig, ax = plt.subplots(figsize=(6,6)) #ukuran pie chart
ax.pie(aksesvr['count'], labels=aksesvr['Access_to_VR_Equipment'], autopct='%1.1f%%', startangle=90, colors=colors)
#startangle = 90 mengatur rotasi pie chart dari 90 agar bagus
plt.title('Distribusi Akses terhadap VR') #membuat judul
plt.show()
```
## 6. Bivariate Analysis

```
#Distribution of Gender by Gradee Level (grouped bar chart)
groupgender = data.groupby(['Gender', 'Grade_Level']).size().reset_index(name='count') #mengroup by gender dan grade level
plt.figure(figsize=(12,6)) #ukuran figure
sns.barplot(data=groupgender, x='Gender', y='count', hue='Grade_Level') #membuat bar plot dengan groupgender dengan sb x dan y tertera
plt.legend(title='Grade Level', bbox_to_anchor=(1.05, 1), loc='upper left') #membuat legend dengan bbox_to_anchor dan lokasi beradai di kiri atas
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal agar mudah dibaca
plt.xlabel('Gender') #membuat x label
plt.ylabel('Count') #mmebuat y label
plt.title('Distribution of Gender by Grade Level') #membuat judul
plt.show()
```
```
#Distribution of Field of Study by Garde Level (grouped bar chart)
groupmajor = data.groupby(['Grade_Level', 'Field_of_Study']).size().reset_index(name='count') #menggroupby Grade Level dan Field of Study
plt.figure(figsize=(12,6)) #ukuran figure
sns.barplot(data=groupmajor, x='Grade_Level', y='count', hue='Field_of_Study') #membuat bar plot dan pewarnaan berdasarkan Field of Study
plt.legend(title='Field of Study', bbox_to_anchor=(1.05, 1), loc='upper left') #membuat legend dengan kotak di kiri atas
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal agar mudah dibaca
plt.xlabel('Grade Level') #membuat x label
plt.ylabel('Count') #membuat y label
plt.title('Distribution of Field of Study by Grade Level') #membuat judul
plt.show()
```
```
# Grouping data untuk stres berdasarkan tingkat pendidikan
groupstress = data.groupby(['Grade_Level', 'Stress_Level_with_VR_Usage']).size().reset_index(name='count') #menggroup by grade level dan stress level
plt.figure(figsize=(12, 6)) #ukuran figure
sns.barplot(data=groupstress, x='Grade_Level', y='count', hue='Stress_Level_with_VR_Usage', palette='Set1') #membuat barplot
plt.legend(title='Stress Level with VR Usage', bbox_to_anchor=(1.05, 1), loc='upper left') #membuat legend dengan lokasi di kiri atas
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal agar mudah dibaca
plt.xlabel('Grade Level') #membuat x label
plt.ylabel('Count') #membuat y label
plt.title('Distribution of Stress Level with VR Usage by Grade Level') #membuat judul
plt.show()
```

```
#membuat boxplot tingkat keterlibatan siswa berdasarkan jurusan
sns.boxplot(data=data, x='Field_of_Study', y='Engagement_Level', palette='Set2') #boxplot
plt.title('Tingkat Keterlibatan Siswa berdasarkan Jurusan') #membuat judul
plt.ylabel('Engagement Level') #membuat y label
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```
```
#membuat countplot distribusi gender di setiap region
sns.countplot(x='Region', hue='Gender', data=data, palette='husl') #membuat countplot
plt.legend(title='Gender', bbox_to_anchor=(1.05, 1), loc='upper left') #membuat legend dan lokasi di kiri atas
plt.grid(axis='y', linestyle='-', alpha=1) #membuat garis vertikal
plt.title('Distribusi Gender di Setiap Region') #membuat judul
plt.xlabel('Region') #membuat x label
plt.ylabel('Count') #membuat y label
plt.show()
```

```
#lineplot
sns.lineplot(x='Hours_of_VR_Usage_Per_Week', y='Perceived_Effectiveness_of_VR', data=data) #membuat lineplot
plt.title('Efektivitas VR berdasarkan Jam Penggunaan') #membuat judul
plt.xlabel('Jam Penggunaan') #membuat x label
plt.ylabel('Efektivitas VR') #membuat y label
plt.show()
```
```
#correlation matrix
corr = data[['Age', 'Hours_of_VR_Usage_Per_Week']].corr()
sns.heatmap(corr, annot=True, cmap='coolwarm')
plt.title('Matriks Korelasi')
```

## 7. Multivariate Analysis

```
#correlation matrix heatmaps
correlation_matrix = data.select_dtypes(include=np.number).corr()
#memilih kolom yang berisi numerik pada data dan corr() untuk menganalisis hubungan
sns.heatmap(correlation_matrix, annot=True, cmap='summer') #annot menampilkan nilai korelasi
plt.title('Matriks Korelasi')
plt.show()
```

```
#pair plot
sns.pairplot(data[['Age', 'Hours_of_VR_Usage_Per_Week', 'Perceived_Effectiveness_of_VR']])
plt.title('Pairplot untuk Korelasi')
plt.show()
```
```
#pair plot lainnya
pair_plot = sns.pairplot(data[['Age', 'Hours_of_VR_Usage_Per_Week', 'Perceived_Effectiveness_of_VR']], hue='Perceived_Effectiveness_of_VR')
pair_plot.fig.suptitle('Pairplot untuk Korelasi', y=1.02)  # y=1.02 untuk memindahkan judul sedikit ke atas
plt.show()
```
```
#facet grid
g = sns.FacetGrid(data, col='Gender', hue='Grade_Level', height=4)
g.map(sns.histplot, 'Age', bins=10, kde=True)
g.add_legend()
plt.show()
```