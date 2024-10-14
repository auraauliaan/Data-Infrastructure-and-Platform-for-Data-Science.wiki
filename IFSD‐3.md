Halo, Selamat datang pada Wiki Infrastruktur dan Platform Untuk Sains Data. Pada Wiki ini akan dibahas mengenai Statistika untuk Sains Data dengan Python sebagai berikut : 

Code dan Output lebih jelas dapat dilihat pada : 
https://github.com/auraauliaan/Infrastruktur-dan-Platform-Untuk-Sains-Data/blob/main/Tugas_IFSD_3.ipynb

# Langkah-langkah analisis pada Python

## 1. Import Library

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## 2. Read and Load Dataset

Untuk dataset masih sama seperti IFSD-2 atau bisa diakses di bawah ini : 

https://github.com/auraauliaan/Infrastruktur-dan-Platform-Untuk-Sains-Data/wiki/Dataset

```
df = pd.read_csv('Virtual_Reality_in_Education_Impact.csv')
df
```

## 3. Summary statistic dari data

Summary bisa berisi angka-angka yang meringkas properti dari suatu data. Seperti Frekuensi, mean, median, modus, standard deviation, dan lain-lain.

* Frekuensi adalah jumlah angka yang muncul (count)
* Mean adalah rata-rata nilai
* Median adalah nilai tengah dari suatu data
* Modus adalah nilai yang sering muncul
* Standard deviation adalah untuk mengukur seberapa jauh data dalam suatu set data tersebar dari nilai rata-rata (mean)

Untuk mencari setiap kolom numerik bisa menggunakan sebagai berikut : 

```
# mean Age
df['Age'].mean()
```
```
# standard deviation Age
df['Age'].std(ddof=1)
```
Bisa dilakukan setiap satu kolom dengan cara tersebut, atau bisa menggunakan describe sebagai berikut : 
```
df.describe()
```
Dengan menggunakan describe, maka seluruh summary statitistic semua kolom numerik akan ditampilkan mulai dari count, percentile, mean, dan lain-lain.

## 4. Range and Variance
Range dan Variance digunakan untuk menghitung sebaran nilai
* Range untuk mengukur selisih nilai maksimum dan minimum
* Variance untuk melihat persebaran data
* Standard deviation sering dikaitkan dengan Variance. Karena Standar Deviation adalah akar kuadrat dari Variance

Kolom Age : 
```
#range Age
df['Age'].max() - df['Age'].min()
```
```
df['Age'].var(ddof=1) #ddof = 1 agar hasil tidak bias
```
Kolom Hours_of_VR_Usage_Per_Week : 
```
#range usage
df['Hours_of_VR_Usage_Per_Week'].max() - df['Hours_of_VR_Usage_Per_Week'].min()
```
```
df['Hours_of_VR_Usage_Per_Week'].var(ddof=1)
```
Kolom Engagement_Level : 
```
#range engagement
df['Engagement_Level'].max() - df['Engagement_Level'].min()
```
```
df['Engagement_Level'].var(ddof=1)
```
Kolom Perceived_Effectiveness_of_VR : 
```
#range effectiveness
df['Perceived_Effectiveness_of_VR'].max() - df['Perceived_Effectiveness_of_VR'].min()
```
```
df['Perceived_Effectiveness_of_VR'].var(ddof=1)
```
Kolom Impact_on_Creativity : 
```
#range creativity
df['Impact_on_Creativity'].max() - df['Impact_on_Creativity'].min()
```
```
df['Impact_on_Creativity'].var(ddof=1)
```
## 5. Eksplorasi data dan sajikan dalam bentuk diagram
* Pertama, melihat distribusi dan variasi data menggunakan displot : 
```
sns.displot(df, kde=False)
```
Dari displot tersebut, kita bisa melihat distribusi data setiap kolomnya. Namun pada chart tersebut terlihat tumpang tindih dan sulit untuk dibaca, sehingga saya memisahkan distribusi masing-masing kolom dengan menggunakan histogram yang bersubplot

```
#membuat subplots
fig, axes = plt.subplots(3, 2, figsize=(15, 10))  #3 baris, 2 kolom

sns.histplot(df['Age'], kde=True, ax=axes[0, 0]) #kde untuk menampilkan estimasi probabilitas untuk memperlihatkan distribusi data
axes[0, 0].set_title('Distribusi Umur') #0,0 adalah tempat baris, kolom. dan akan diberikan judul

sns.histplot(df['Hours_of_VR_Usage_Per_Week'], kde=True, ax=axes[0, 1]) #terletak pada baris 0, kolom 1
axes[0, 1].set_title('Distribusi Hours of VR Usage Per Week')

sns.histplot(df['Engagement_Level'], kde=True, ax=axes[1, 0])  #terletak pada baris 1, kolom 0
axes[1, 0].set_title('Distribusi Engagement Level')

sns.histplot(df['Perceived_Effectiveness_of_VR'], kde=True, ax=axes[1, 1])  #terletak pada baris 1, kolom 1
axes[1, 1].set_title('Distribusi Perceived Effectiveness of VR')

sns.histplot(df['Impact_on_Creativity'], kde=True, ax=axes[2, 0])  #terletak pada baris 2, kolom 0
axes[2, 0].set_title('Distribusi Impact on Creativity')

plt.tight_layout()
plt.show()
```
Distribusi bisa dilihat menggunakan boxplot juga, sebagai berikut dan persentil setiap kolom :
```
percentileage = np.percentile(df['Age'], [0,25,50,75,100])
percentileage
```
```
sns.boxplot(y=df['Age'])
```
```
percentileusage = np.percentile(df['Hours_of_VR_Usage_Per_Week'], [0,25,50,75,100])
percentileusage
```
```
sns.boxplot(y=df['Hours_of_VR_Usage_Per_Week'])
```
```
percentile_engagement = np.percentile(df['Engagement_Level'], [0,25,50,75,100])
percentile_engagement
```
```
sns.boxplot(y=df['Engagement_Level'])
```
```
percentile_effectiveness = np.percentile(df['Perceived_Effectiveness_of_VR'], [0,25,50,75,100])
percentile_effectiveness
```
```
sns.boxplot(y=df['Perceived_Effectiveness_of_VR'])
```
```
percentile_creativity = np.percentile(df['Impact_on_Creativity'], [0,25,50,75,100])
percentile_creativity
```
```
sns.boxplot(y=df['Impact_on_Creativity'])
```
Sebenarnya dengan melihat boxplot dan df.describe() kita bisa melihat 50% data atau median, namun untuk mengikuti langkah-langkah analisis data di python seperti di ppt, maka akan kita bedah median setiap kolom numeriknya.
```
from statistics import median
from fractions import Fraction as fr

print(f'median kolom age {df["Age"].median()}')
print(f'median kolom age {df["Hours_of_VR_Usage_Per_Week"].median()}')
print(f'median kolom age {df["Engagement_Level"].median()}')
print(f'median kolom age {df["Perceived_Effectiveness_of_VR"].median()}')
print(f'median kolom age {df["Impact_on_Creativity"].median()}')
```
Selanjutnya untuk modus setiap kolom numerik
```
from statistics import mode
print(f'modus kolom age {df["Age"].mode()}')
print()
print(f'modus kolom age {df["Hours_of_VR_Usage_Per_Week"].mode()}')
print()
print(f'modus kolom age {df["Engagement_Level"].mode()}')
print()
print(f'modus kolom age {df["Perceived_Effectiveness_of_VR"].mode()}')
print()
print(f'modus kolom age {df["Impact_on_Creativity"].mode()}')
```
bisa juga menggunaka perulangan loop, namun saya disini mencoba satu-satu hingga yang terakhir kolom kelima.

Untuk statistika kolom kategorik seperti distribusi sudah dibahas dalam github sebelumnya. Pada eksplorasi kali ini akan ditampilkan pembahasan lain yang berfokus pada statistics

```
#Melakukan tabulasi silang dan menghitung proporsi
crosstab_proportions = pd.crosstab(df['Gender'], df['Field_of_Study'], normalize='index') * 100
crosstab_proportions
```
## 6. Korelasi
Uji korelasi adalah metode statistik yang digunakan untuk menilai sejauh mana dua variabel numerik berhubungan satu sama lain.
beberapa jenis uji korelasi umum yang dapat dilakukan :
* Korelasi Pearson (Pearson Correlation)
* Korelasi Spearman (Spearman Correlation)
* Korelasi Kendall (Kendall Correlation)
* Uji Hipotesis untuk Korelasi

Namun pada wiki kali ini kita akan menggunakan Korelasi Pearson. Korelasi Pearson yaitu metode statistik yang digunakan untuk mengukur hubungan linier antara dua variabel yang diukur pada skala interval atau rasio.

```
#Hanya memilih kolom numerik
numeric_df = df.select_dtypes(include=['number'])

korelasi_pearson = numeric_df.corr(method='pearson')
korelasi_pearson
```

Untuk melihat korelasi juga bisa menggunakan Correlation Matrix seperti yang sudah dibahas pada wiki sebelumnya : 
https://github.com/auraauliaan/Infrastruktur-dan-Platform-Untuk-Sains-Data/wiki/IFSD%E2%80%902 

```
plt.figure(figsize=(10, 8))
sns.heatmap(korelasi_pearson, annot=True, cmap='coolwarm', fmt='.2f', linewidths=0.5)
plt.title('Matriks Korelasi dengan Pearson')
plt.show()
```
Dari korelasi tersebut dapat disimpuklkan bahwa kolom yang memiliki nilai 1 memiliki korelasi yang kuat, jika 0 tidak korelasi dan -1 korelasinya sangat rendah.

Dari Korelasi Pearson tersebut dapat diperoleh insight bahwa selain korelasi dengan kolom itu sendiri maka yang lain berkorelasi lemah yakni 0.01 dan dengan kolom sendiri 1 yaitu kuat
