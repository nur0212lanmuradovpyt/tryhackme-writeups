# TryHackMe — Advent of Cyber 2026 (Gün 3: Fişinq Maarifləndirilməsi)

- **Otaq (Room):** `phishing-aoc2026-o2380uhfet`
- **Mövzu:** Sosial mühəndislik, fişinq əlamətləri, keçidlərin (linklərin) yoxlanılması və gələnlər qutusunun analizi

---

## Əsas Terminlər (Altı Qırıq Xətlə İşarələnmiş Sözlər)

- **Social Engineering (Sosial mühəndislik):** Sistemdəki proqram boşluğunu deyil, insan psixologiyasını (inam, qorxu, tələskənlik) manipulyasiya edərək həssas məlumatları əldə etmə və ya istifadəçiyə təhlükəli əməliyyat etdirmə üsulu.
- **AI (Süni intellekt):** Müasir hücumçuların qrammatik səhvsiz, fərdiləşdirilmiş və inandırıcı saxta məktubları kütləvi şəkildə hazırlamaq üçün istifadə etdiyi texnologiya (bu səbəbdən artıq təkcə orfoqrafik səhvlərə baxmaq kifayət etmir).
- **Phishing (Fişinq):** Özünü etibarlı qurum və ya şəxs kimi göstərərək istifadəçini saxta linkə klikləməyə, şifrə daxil etməyə və ya ödəniş etməyə sövq edən elektron kiberdələduzluq növü.
- **SOC (Security Operations Center — Təhlükəsizlik Əməliyyatları Mərkəzi):** Təşkilatın şəbəkə və sistemlərini 24/7 izləyən, kiberhücumları aşkarlayıb qarşısını alan mərkəzləşdirilmiş təhlükəsizlik komandası.

---

## Task 2 — Fişinq Niyə İşə Yarayır? (Why Phishing Works)

### Xülasə
- Fişinq proqram kodunu və ya təhlükəsizlik divarını (firewall) sındırmağa yox, insanı inandırmağa əsaslanır.
- Hücumçular üç əsas psixoloji təsir mexanizmindən istifadə edir: **Səlahiyyət (Authority)**, **Cəlbedici təklif (Tempting Offer)** və **Təciliyyət (Urgency)**.
- Tipik fişinq kampaniyasının mərhələləri: **Hədəfi seç → Tələni hazırla → Göndər → Qarmağa sal (linkə kliklət) → Nəticəni əldə et**.

### Suallar və Cavablar
1. **Fişinq proqram təminatını sındırmaq əvəzinə insanı hərəkətə keçməyə aldadır. Bu, hansı ümumi hücum kateqoriyasına aiddir?**
   - **Cavab:** `social engineering`
2. **Wareville e-poçtu oxucuları təklif bitməzdən əvvəl hərəkətə keçməyə məcbur edir. Bu zaman təzyiqi hansı inandırma mexanizmini yaradır?**
   - **Cavab:** `urgency`
3. **Google və Facebook dələduzluğu təhlükəsizlik komandalarına yox, hesab-fakturaları ödəyən əməkdaşlara yönəlmişdi. Beləliklə, fişinq maşınları deyil, ______ hədəf alır?**
   - **Cavab:** `people`

---

## Task 3 — Təhlükə Siqnallarını Oxumaq (Reading the Red Flags)

### Xülasə
- **Real Göndərən və Görünən Ad (Display Name):** E-poçtun başlığındakı tanış adın (məsələn, `TBFC HR`) arxasında gizlənən həqiqi e-poçt ünvanını mütləq genişləndirib yoxlamaq lazımdır.
- **Oxşar Domenlər (Lookalike Domains):** Hərf dəyişikliklərinə və əlavə sözlərə diqqət yetirin (məsələn, `wareville.thm` əvəzinə kiçik `l` yerinə `1` və ya böyük `I` yazılan `warevi1le.thm`, `wareville-hr.thm` və ya `warevile.thm`).
- **Gizlədilmiş Keçidlər (Masked Links):** Klikləməzdən əvvəl kompüterdə siçanı linkin üzərinə gətirərək (**hover**), telefonda isə basılı saxlayaraq (long-press) əsl ünvanı yoxlayın.
- **Təciliyyət və Ümumi Müraciətlər:** Tələsdirən ifadələrə və adınız əvəzinə yazılan ümumi müraciətlərə (`"Dear Customer"`) şübhə ilə yanaşın.
- **İkinci Kanal Yoxlaması (Second Channel):** Gözlənilməz və təcili tələbləri məktubdakı əlaqə vasitələri ilə yox, əvvəldən etibar etdiyiniz ayrı bir əlaqə kanalı (məsələn, rəsmi telefon nömrəsi) ilə təsdiqləyin.

### Suallar və Cavablar
1. **Kompüterdə klikləmədən keçidin əsl ünvanını görməyə imkan verən hərəkət hansıdır?**
   - **Cavab:** `hover`
2. **E-poçtun görünən adı TBFC HR oxunur, lakin əsl ünvan kiçik `l` əvəzinə böyük `I` ilə `@warevi1le.thm` kimi bitir. Bu aldadıcı domen növü necə adlanır?**
   - **Cavab:** `lookalike domain`
3. **İşəgötürəninizdən gəldiyini iddia edən gözlənilməz, təcili bir sorğu alırsınız. Hərəkətə keçməzdən əvvəl bunu ayrı, etibarlı bir yolla təsdiqləməlisiniz. Bu yol necə adlanır?**
   - **Cavab:** `second channel`

---

## Task 4 — Yekun Qərar (The Verdict — Wareville Gələnlər Qutusu)

### Xülasə
- Wareville gələnlər qutusundakı 11 simulyasiya edilmiş e-poçt göndərən ünvanı, hədəf domeni, təciliyyət əlamətləri və kontekstə görə analiz edildi[cite: 16].
- **Əsas Qayda:** Əvvəlcə **mənbəni (source)**, sonra **hədəf ünvanı (destination)**, daha sonra isə **tələbi (request)** yoxlayın — məktubun tonuna və ya qrammatikasına yox, göndərənə və keçidə əsasən qərar verin[cite: 16].

### Suallar və Cavablar
1. **Keçid həddini tamamladıqdan sonra Wareville gələnlər qutusunun göstərdiyi bayraq (flag) nədir?**
   - **Cavab:** `THM{wareville_mcskidy_last_line_of_defense}`[cite: 16]
