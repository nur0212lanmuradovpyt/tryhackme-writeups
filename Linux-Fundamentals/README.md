# TryHackMe — Advent of Cyber 2026 (Gün 4: Linux Sisteminin Yoxlanılması və Əsas Komandalar)

- **Mövzu:** Linux fayl sistemində naviqasiya, fayl məzmununun oxunması, sistem resurslarının və aktiv xidmətlərin yoxlanılması
- **Hədəf Maşın (Host):** `ECTO1-WEB` (`Ubuntu 24.04.4 LTS`)
- **İstifadəçi:** `mcskidy`

---

## Əsas Terminlər (Altı Qırıq Xətlə İşarələnmiş Sözlər)

- **SOC (Security Operations Center — Təhlükəsizlik Əməliyyatları Mərkəzi):** Təşkilatın bütün cihazlarını, şəbəkəsini və sistemlərini inventarlaşdıran, kiberhücumları 24/7 izləyən və qarşısını alan təhlükəsizlik komandası.
- **Linux Fayl Sistemi (Linux File System):** Linux əməliyyat sistemində qovluqların və faylların kök qovluqdan (`/`) başlayaraq iyerarxik ağac quruluşunda təşkil edilməsi.
- **SSH (Secure Shell):** Uzaq serverə və ya Linux maşınına şifrələnmiş, təhlükəsiz kanal üzərindən terminal (komanda sətri) bağlantısı qurmaq üçün istifadə olunan şəbəkə protokolu.
- **VPN (Virtual Private Network):** İstifadəçinin kompüteri ilə TryHackMe-nin daxili laboratoriya şəbəkəsi arasında təhlükəsiz tunel yaradan texnologiya.

---

## Öyrənilən Linux Komandaları (Cheat Sheet)

### 1. Naviqasiya və Fayllara Baxış
- `pwd` (*print working directory*): Hazırda hansı qovluqda (dizin) olduğumuzu göstərir (məsələn: `/home/mcskidy`).
- `ls`: Cari qovluqdakı fayl və qovluqların siyahısını göstərir.
  - `ls -l`: İcazələr, ölçü və dəyişdirilmə tarixi ilə birlikdə ətraflı siyahı verir.
  - `ls -a`: Nöqtə (`.`) ilə başlayan gizli faylları da göstərir.
- `cd <qovluq>` (*change directory*): Başqa qovluğa keçmək üçün istifadə olunur (məsələn: `cd /var/www/`).
- `cat <fayl>` (*concatenate*): Qısa faylların bütün məzmununu birbaşa terminalda çap edir (məsələn: `cat notes.txt`).
- `less <fayl>`: Uzun faylları səhifə-səhifə oxumağa və ox düymələri ilə yuxarı-aşağı sürüşdürməyə imkan verir (çıxmaq üçün `q` düyməsi basılır).
- `|` (*Pipe / Boru*): Bir komandanın çıxışını növbəti komandanın girişinə ötürür (məsələn: `cat call-ecto1.sh | less`).

### 2. İstifadəçi və Sistem Məlumatları
- `whoami`: Sistemdə hazırda hansı istifadəçi adı ilə daxil olduğumuzu göstərir (`mcskidy`).
- `hostname`: Maşının şəbəkədəki adını göstərir (`ECTO1-WEB`).
- `uptime -p`: Sistemin sonuncu dəfə işə salındığı vaxtdan nə qədər müddətdir fasiləsiz işlədiyini oxunaqlı formada göstərir (`up 397 days, 16 hours, 51 minutes`).
- `lsb_release -a`: Yüklü olan Linux distributivinin adını və versiyasını göstərir (`Ubuntu 24.04.4 LTS`, kod adı: `noble`).

### 3. Resurslar və Arxa Plan Xidmətləri (Services)
- `free -h`: Əməli yaddaşın (RAM) və Swap sahəsinin istifadə vəziyyətini oxunaqlı vahidlərlə (MB/GB) göstərir.
- `df -h`: Disk bölmələrinin ümumi həcmini və doluluq faizini göstərir (məsələn: `/dev/root` 88% dolu).
- `systemctl status`: Sistemin ümumi xidmət vəziyyətini göstərir (`State: degraded`).
- `systemctl status apache2`: Konkret arxa plan xidmətinin (Apache veb serverinin) işlək olub-olmadığını yoxlayır (`Active: active (running)`).

---

## Laboratoriya Gedişatı və Tapıntılar

1. **Maşına Bağlantı:** `mcskidy` istifadəçisi ilə `ECTO1-WEB` serverinə giriş edildi.
2. **İstifadəçi Qovluğu (`/home/mcskidy`):** `notes.txt` faylı oxundu və maşının 397 gündən çoxdur fasiləsiz işlədiyi, keçən il yaradılmış köhnə layihəyə aid olduğu müəyyən edildi.
3. **Sistem Sağlamlığı:** `Ubuntu 24.04.4 LTS` sistemində diskin 88% dolduğu (log fayllarının rotasiya edilməməsi səbəbindən) və `apache2` veb serverinin hələ də aktiv işlədiyi aşkarlandı.
4. **Veb Server Qovluğu (`/var/www/ecto1`):** İçərisində `index.html`, `quotes.txt` və icra icazəsi olan `.sh` uzantılı Bash skripti (`call-ecto1.sh`) tapıldı.
