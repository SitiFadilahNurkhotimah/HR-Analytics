# HR Analytics Dashboard

Dashboard interaktif berbasis **Microsoft Power BI** untuk menganalisis tingkat *attrition* (keluarnya karyawan), demografi tenaga kerja, distribusi departemen, rentang gaji (*salary slab*), kepuasan kerja (*job satisfaction*), serta tren pengalaman kerja karyawan.

## Dashboard Preview

![HR Analytics Dashboard](images/hr_analytics.png)

## Key Metrics Overview

* **Total Employees:** 1.417K (1.417 karyawan)
* **Active Employees:** 1.186K (1.186 karyawan aktif)
* **Attrition Count:** 231 karyawan
* **Attrition Rate:** 16,3%
* **Average Age:** 36,94 tahun
* **Average Experience:** 7,04 tahun

## Dashboard Features & Visual Breakdown

* **Interactive Slicers:** Filter dinamis berdasarkan **Age Group** (`18-25`, `26-35`, `36-45`, `46-55`, `55+`) dan **Department** (*Administration*, *Finance*, *Human Resources*, *IT*, *Marketing*, *Operations*, *Sales*).
* **Attrition by Department:** Proporsi tingkat *attrition* per departemen, dengan penyumbang terbesar pada **Administration** (84 karyawan / 36%), **Sales** (52 karyawan / 23%), dan **Operations** (43 karyawan / 19%).
* **Attrition by Salary Slab:** Perbandingan status *attrition* (*Yes* vs *No*) berdasarkan kelompok gaji (`0-3 LPA`, `3-6 LPA`, `6-10 LPA`, `10+ LPA`), dengan jumlah *attrition* tertinggi pada rentang **6-10 LPA** (73 karyawan) dan **0-3 LPA** (61 karyawan).
* **Attrition by Job Role & Job Satisfaction:** Matriks rincian *attrition* berdasarkan jabatan dan skor kepuasan kerja (skala 1–4), dengan angka *attrition* tertinggi pada **Laboratory Technician** (59), **Sales Executive** (56), dan **Research Scientist** (45).
* **Age Group Distribution:** Distribusi jumlah karyawan per kelompok usia, didominasi oleh kelompok usia **26-35 tahun** (588 karyawan) dan **36-45 tahun** (446 karyawan).
* **Attrition by Gender:** Komposisi *attrition* berdasarkan gender, yaitu **Male** sebanyak 146 karyawan (63,2%) dan **Female** sebanyak 85 karyawan (36,8%).
* **Attrition Trend by Experience:** Grafik tren jumlah *attrition* berdasarkan lama pengalaman kerja (*Total Experience Years*), dengan lonjakan tertinggi di awal masa kerja (40 karyawan).
* **Department-Wise Employee:** Sebaran jumlah karyawan di setiap departemen, dipimpin oleh **Operations** (512 karyawan), **Administration** (406 karyawan), dan **Sales** (207 karyawan).

## Dataset & Tools

* **Visualization Tool:** Microsoft Power BI Desktop
* **Dataset:** Dataset HR Analytics (`.csv`) yang memuat atribut karyawan seperti `EmpID`, `Age`, `AgeGroup`, `Department`, `JobRole`, `SalarySlab`, `JobSatisfaction`, `Gender`, `TotalExperienceYears`, dan status `Attrition`.


_Siti Fadilah Nurkhotimah_
