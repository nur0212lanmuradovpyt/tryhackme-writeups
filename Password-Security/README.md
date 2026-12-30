# Şifrə Təhlükəsizliyi (Password Security)

## 1. İstifadəçilərin etdiyi 5 əsas səhv (Common Errors)
* **Keyboard patterns (Klaviatura ardıcıllığı):** Klaviaturada yan-yana olan hərflər və ya rəqəmlər (məs: `qwerty`, `123456`, `tyuiop`).
* **Personal data (Şəxsi məlumatlar):** Ad, doğum ili və ya ev heyvanının adı (məs: `sarah1998`, `Fluffy99` — sosial şəbəkələrdən tapmaq çox asandır).
* **Dictionary words (Lüğət sözləri):** Hər kəsin bildiyi adi sözlər (məs: `password`, `iloveyou`).
* **Password reuse (Eyni şifrənin təkrar istifadəsi):** Bir sayt sındırılanda, həmin şifrə ilə digər bütün hesabların (e-poçt, bank və s.) ələ keçirilməsi.
* **Poor storage (Zəif saxlama üsulu):** Şifrələri şifrələnməmiş adi mətn fayllarında (`.txt`) və ya qeydlərdə (Notes) saxlamaq.

## 2. Hakerlərin şifrələri ələ keçirmə üsulları (Attack Types)
* **Brute Force (Kobud güc hücumu):** Bütün mümkün simvol kombinasiyalarını sistemli şəkildə bir-bir sınayır. *Hədəfi:* Qısa və sadə simvollu şifrələr (məs: `123456` 1 saniyədən az vaxtda qırılır).
* **Dictionary Attack (Lüğət hücumu):** Əvvəlcədən hazırlanmış məşhur sözlər, ifadələr və sızdırılmış şifrələr siyahısını yoxlayır. *Hədəfi:* Lüğət sözləri və təxmin edilə bilən şablonlar (məs: `password`).
* **Credential Stuffing:** Bir saytdan sızmış istifadəçi adı/şifrə cütlüyünü avtomatik olaraq digər saytlarda yoxlayır. *Hədəfi:* Eyni şifrəni bir neçə hesabda işlədən istifadəçilər.
## 3. Şifrə Menecerləri və Təkrar İstifadə Problemi (Password Managers)
Eyni şifrəni bütün hesablar üçün işlətmək (ev, maşın və ofis üçün eyni açarı istifadə etmək kimi) ən böyük təhlükəsizlik səhvidir — bir sayt sındırılanda haker bütün hesabları ələ keçirir. Həlli **Password Manager** istifadə etməkdir.

* **İş prinsipi:** Bütün hesablar üçün unikal və mürəkkəb şifrələr yaradır və onları şifrələnmiş bazada saxlayır. İstifadəçi yalnız bir əsas şifrəni — **Master Password** yadda saxlamalıdır.
* **Əsas üstünlükləri:**
  * **Reduced reuse:** Hər hesab üçün fərqli şifrə yaratdığına görə sızma riski azalır.
  * **Stronger passwords:** Təxmin edilməsi mümkünsüz olan mürəkkəb şifrələr yaradır.
  * **Increased security:** Məlumatları şifrələnmiş şəkildə saxlayır və şifrə sızması olanda xəbərdarlıq (breach alerts) göndərir.
  * **Convenience:** Bütün giriş məlumatları bir yerdə toplanır.
  * **Autofill:** Saytlara avtomatik və sürətli daxil olmağı təmin edir (həmçinin saxta fişinq saytlarına şifrə yazmağın qarşısını alır).
* **Növləri:**
  * *Onlayn (Bulud əsaslı):* Məsələn, **1Password** (şifrələri buludda saxlayır).
  * *Oflayn (Yerli):* Məsələn, **KeePass** (şifrələri birbaşa öz kompüterindəki yerli faylda saxlayır).

---

## 4. Çoxfaktorlu Autentifikasiya (Multi-Factor Authentication - MFA)
Hətta 30 simvolluq ideal bir şifrə belə fişinq (phishing) yolu ilə oğurlana bilər. **MFA** bu boşluğu bağlayır və hesabına girmək üçün fərqli kateqoriyalardan ən azı **2 təsdiqləmə faktoru** tələb edir (bir faktor oğurlansa belə, digəri olmadan hesaba giriş mümkün olmur):

1. **Something you know (Bildiyin bir şey):** Şifrə və ya PIN kod.
2. **Something you have (Sahib olduğun bir şey):** Telefon, Authenticator tətbiqi və ya fiziki təhlükəsizlik açarı (hardware key).
3. **Something you are (Olduğun bir şey / Biometrik):** Barmaq izi və ya üz tanıma (Face ID).
