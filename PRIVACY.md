# Ritm Fit · Məxfilik

3.1.0 buraxılışı · 20 dekabr 2026

## Onlayn hesab

**Qeydiyyatdan keç → Onlayn** seçdikdə e-poçt ünvanını və şifrəni Google-un Firebase Authentication xidməti emal edir. Şifrə məşq qeydlərinə, GitHub-a və ya ehtiyat faylına yazılmır. Təsdiq və şifrə yeniləmə məktubları Firebase vasitəsilə göndərilir. İstifadəçilər üçün ödəniş və abunə yoxdur.

Ünvanını təsdiqləyəndən sonra profil adı, cins, yaş, boy, çəki, plan və menyu seçimləri, çəkilərin tarixçəsi, sevimli hərəkətlər, istifadə etdiyin çəkilər, tamamlanmış və yarımçıq məşqlər hesabına bağlı saxlanır. Məşq bazası Google Cloud Firestore-un Avropa regionundadır. Firebase Authentication ayrıca xidmətdir. [Firebase-in məlumat emalı və məxfilik məlumatları](https://firebase.google.com/support/privacy)

Tətbiq məlumatları HTTPS ilə ötürür. Bazanın giriş qaydaları təsdiqlənmiş istifadəçi hesabına yalnız öz profilini oxumağa və dəyişməyə icazə verir. Server tərəfində layihənin səlahiyyətli inzibatçılarının texniki çıxışı ola bilər. Profil məlumatları GitHub-da dərc edilmir.

Yeni cihazdan giriş və buludda saxlama internet tələb edir. Bağlantı kəsilərsə, açıq hesabdakı göndərilməmiş dəyişikliklər telefonda şifrəli saxlanır. Bu nüsxə yalnız həmin hesaba yenidən daxil olduqda açılır. Telefon itərsə, tətbiq silinərsə və ya məlumatları təmizlənərsə, **hələ göndərilməmiş** dəyişikliklər itə bilər. **Profil → İndi sinxronlaşdır** seç və **Buludda saxlanılıb** yazısını yoxla. Xidmətin pulsuz limitlərinə çatdıqda sinxronizasiya müvəqqəti dayana bilər.

## Bu cihazda

**Bu cihazda** seçdikdə ad və şifrə ilə yerli, şifrəli profil yaradılır. Yerli profillər avtomatik buluda göndərilmir. Bu profilə e-poçtla şifrə bərpası tətbiq edilmir. **Profil → Onlayn hesaba keç** seçdikdə məlumatların təsdiqlədiyin ünvandakı boş hesaba köçürülür. Əvvəlki yerli profil telefonda ayrıca qalır. Sonrakı məşqlər üçün **Onlayn** seçimi ilə daxil ol.

## İxrac və silinmə

- **Ehtiyat nüsxəni saxla** seçdiyin qovluğa şifrəli `.ritm` faylı yazır. Əvvəlki nüsxəni açmaq üçün onu yaratdığın vaxt istifadə etdiyin profil adı və şifrə lazımdır. E-poçtla şifrəni dəyişmək köhnə faylların şifrəsini dəyişmir.
- **Fərdi PDF** şifrəsiz sənəd yaradır. Paylaşdığın fayllara diqqət et.
- **Çıxış et** hesabı silmir. Ortaq telefonda məşqi bitirəndən və sinxronizasiyanı yoxlayandan sonra hesabdan çıx.
- **Profil → Onlayn hesabı sil** cari şifrəni təsdiqlədikdən sonra Firebase hesabını və buluddakı məşq qeydini silir. Ayrı saxlanmış yerli profillər və ixrac faylları qalır. Digər cihazlarda açıq qalan sessiyalardan çıx.
- **Profil → Profili sil** seçilmiş yerli profili silir. Tətbiqi telefondan silmək onlayn hesabı silmir. İxrac edilmiş faylları ayrıca silmək lazımdır.

## Başqa xidmətlər

Android tətbiqi yeni versiyanı yoxlamaq üçün GitHub-a sorğu göndərir. GitHub IP ünvanını və tətbiq versiyasını görə bilər. Tətbiq bu sorğuya e-poçt, şifrə, ölçü və məşq məlumatları əlavə etmir. [GitHub məxfilik qaydaları](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

3D modellər birbaşa telefonda işləyir. Reklam, ayrıca analitika modulu, kamera, mikrofon, kontakt və məkan icazəsi tələb olunmur.

[Məşq bələdçisinə qayıt](README.md)
