# TryHackMe — Advent of Cyber 2026 (Gün 6: LLM-lər ilə Fişinq Analizi və Müdafiə)

- **Mövzu:** Böyük Dil Modelləri (LLM), Next-Token Prediction, Hallüsinasiya, E-poçt Analizi və Çoxmərhələli Promptinq (Multi-Stage Prompting)
- **İstifadə Olunan Agentlər:** ELF (ümumi LLM), AIDE (SOC daxili sənədlərə bağlı təhlükəsizlik köməkçisi)

---

## Əsas Anlayışlar

- **Next-Token Prediction:** LLM-in əvvəlki mətnə əsasən ən ehtimal olunan növbəti tokeni seçərək mətn yaratması mexanizmi.
- **Transformer & Attention:** Bütün girişi eyni anda oxuyub sözlər arasındakı kontekst əlaqəsini qoruyan arxitektura.
- **Hallucination (Hallüsinasiya):** Modelin ehtimal əsaslı işlədiyi üçün doğru səslənən, lakin faktiki yanlış məlumat uydurması.
- **Typosquatting:** Orijinal domenə (`wareville.thm`) çox oxşar saxta domen (`warevile.thm`) qeydiyyatdan keçirərək istifadəçini aldatmaq üsulu.
- **Multi-Stage Prompting:** Tək bir böyük sual əvəzinə, bir-birini tamamlayan ardıcıl kiçik suallarla dərin analiz aparmaq yanaşması.

---

## Laboratoriya Gedişatı

1. **Fişinq E-poçtu Analizi:** `townhall@warevile.thm` ünvanından gələn e-poçt AIDE ilə analiz edildi; saxta domen (*typosquatting*), şübhəli keçid (`https://tbfc-holiday-2026.thm/confirm`) və təcili mükafat təzyiqi aşkarlandı.
2. **Wareville Limanının Qorunması:** Çoxmərhələli promptinq ilə limandakı mayak sensorunun (`DHT-058M`) `PQ-08` konsolu üzərindən təhlükəsizlik sazlamaları (`require_authentication=yes`, `action_on_config_change=alarm`, `passwd enable`) müəyyən edildi.

---

## Suallar və Cavablar

1. **What do we call it when an LLM produces something that sounds correct but is actually wrong?**
   - **Cavab:** `hallucination`
2. **What attack has been used to make the sender look trusted?**
   - **Cavab:** `typosquatting`
3. **Lighthouse sensor hardening flag:**
   - **Cavab:** `THM{lighthouse_secured!}`
