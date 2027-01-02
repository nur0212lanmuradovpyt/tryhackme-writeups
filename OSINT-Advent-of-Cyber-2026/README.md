# TryHackMe — Advent of Cyber 2026 (Gün 5: OSINT — Everybody Got the Same Email)

- **Mövzu:** Açıq mənbə kəşfiyyatı (OSINT), `robots.txt` analizi, PDF metadata çıxarışı və istifadəçi adı izləmə
- **Nümunə Hədəf Ünvanı:** `http://10.129.160.244`
- **Fayl:** `WarevilleGazetteAnnualReport2025.pdf`

---

## Əsas Terminlər (Oyrenilmesi Vacib Sozler)

- **Phishing (Fişinq):** Hədəfin roluna, işinə və ya şəxsi detallarına uyğunlaşdırılmış saxta mesajla inandırma hücumu.
- **OSINT (Open Source Intelligence — Açıq Mənbə Kəşfiyyatı):** Sistemə sızmadan, açıq və ictimai mənbələrdən (saytlar, profillər, sənədlər) məlumat toplama üsulu.
- **SOC (Security Operations Center):** Şəbəkə və sistemlərin təhlükəsizliyini izləyən, insidentləri analiz edən mərkəz.
- **robots.txt:** Saytın kökündə yerləşən və axtarış sistemlərinə hansı səhifələrin indekslənməməsi barədə göstəriş verən mətn faylı (gizlilik/təhlükəsizlik təmin etmir).
- **Metadata:** Faylın öz görünən məzmunundan əlavə daxilində saxlanılan gizli texniki məlumatlar (məsələn, `Author`, yaradılma tarixi, proqram).
- **exiftool:** Şəkil, PDF və digər faylların metadata-sını oxumaq üçün terminal aləti.
- **sherlock / WhatsMyName:** Verilmiş istifadəçi adının müxtəlif platformalarda mövcudluğunu yoxlamağa kömək edən OSINT alətləri.

---

## Laboratoriya Gedişatı

1. **İctimai Səhifə və Heyət:** `The Wareville Gazette` saytında *Our Team* bölməsindən əməkdaşların adları və e-poçt formatı (`firstname.lastname@gazette.thm`) müəyyən edildi.
2. **Gizli Keçid:** `http://10.129.160.244/robots.txt` yoxlanıldı və `Disallow:` ilə göstərilən, birbaşa link verilməyən səhifə tapıldı.
3. **Metadata Analizi:** Həmin səhifədən yüklənən `WarevilleGazetteAnnualReport2025.pdf` faylı `exiftool` ilə yoxlandı və `Author` sahəsində `jfrostwood` istifadəçi adı aşkarlandı.
4. **Profil Birləşdirmə:** İstifadəçi adı saytdakı məlumatlarla əlaqələndirilərək əməkdaşın kimliyi təsdiqləndi.

---

## Suallar və Cavablar

1. **What is the name of the file that tells search engines which pages to skip?**
   - **Cavab:** `robots.txt`
2. **Which username is stored in the report's metadata?**
   - **Cavab:** `jfrostwood`
3. **Which member of Gazette staff does that username belong to?**
   - **Cavab:** `Jamie Frostwood`[cite: 13, 14, 15, 16, 17]
