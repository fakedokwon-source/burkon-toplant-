# BURKON Gençlik Kolları — Dijital Toplantı Sistemi

QR kodlu toplantı katılımı, katılım sıralaması ve anonim geri bildirim.

## Kurulum
1. Supabase projesi açın ve **SQL Editor** içinde `supabase/schema.sql` dosyasını çalıştırın.
2. Vercel ortam değişkenlerine `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_PASSWORD` (en az 12 karakter) ve `SESSION_SECRET` (en az 32 karakter) ekleyin. Secret değerlerini GitHub'a veya tarayıcıya koymayın.
3. Vercel'e bu GitHub reposunu bağlayın, yönetici paneli `/admin` üzerinden toplantı oluşturun.
4. Formlarda yer alan KVKK taslağını BURKON'un gerçek veri sorumlusu iletişim bilgileri ve yükümlülükleriyle yayın öncesi tamamlayın. Aydınlatma onayı açık rıza değildir.

## Güvenlik / sınırlar
Bu bir ilk sürümdür. Üretimden önce KVKK incelemesi, spam/rate-limiting, CAPTCHA, OTP kimlik doğrulaması, denetim, saklama ve silme politikası gereklidir. Anonim geri bildirim birden çok kez gönderilebilir. İstatistikler ilk 5000 kaydı listeler; büyümede sayfalamalı raporlama gerekir.