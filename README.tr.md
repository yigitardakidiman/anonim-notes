# anonim-notes

[English](README.md) · **Türkçe**

**Anonim Duvar**, kimsenin giriş yapmadan not asabildiği dijital bir pano. Notlar Supabase'de tutuluyor ve herkese anlık olarak görünüyor.

## Özellikler

- Ortak panoya anonim not asma (en fazla 200 karakter)
- Her not için 8 renk ve 5 şekilden birini seçme (kare, yuvarlak, dikdörtgen, bulut, kalp)
- Notları pano üzerinde sürükleme; yeni konum veritabanına kaydedilir
- Eklenen ve taşınan notlar Supabase Realtime ile herkeste canlı güncellenir
- İki not arasında 10 saniye bekleme süresi
- Supabase ayarları girilmemişse pano birkaç örnek notla açılır, arayüz yine çalışır

## Kullanılan Teknolojiler

- React 19
- Vite
- Supabase (`@supabase/supabase-js`)
- lucide-react (ikonlar)
- ESLint

## Kurulum

### 1. Bağımlılıkları yükleyin

```bash
npm install
```

### 2. Ortam değişkenlerini ayarlayın

`.env.local.example` dosyasını `.env.local` olarak kopyalayın ve Supabase projenizin bilgilerini girin:

```
VITE_SUPABASE_URL=buraya_supabase_url_gelecek
VITE_SUPABASE_ANON_KEY=buraya_supabase_anon_key_gelecek
```

| Değişken | Açıklama |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase proje URL'si |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) anahtarı |

### 3. Veritabanı

Uygulama `messages` tablosundan okuyup bu tabloya yazıyor. Kodda kullanılan sütunlar:

| Sütun | Açıklama |
| --- | --- |
| `id` | Not kimliği |
| `content` | Not metni |
| `color` | Renk ve şekil, `renk\|şekil` biçiminde tutulur (ör. `#feff9c\|heart`) |
| `position_x` | Panodaki yatay konum (%) |
| `position_y` | Panodaki dikey konum (%) |
| `created_at` | Oluşturulma zamanı |

Canlı güncellemeler için Supabase'de `messages` tablosunda Realtime açık olmalı.

### 4. Çalıştırın

```bash
npm run dev
```

## Komutlar

| Komut | Açıklama |
| --- | --- |
| `npm run dev` | Geliştirme sunucusunu başlatır |
| `npm run build` | Production derlemesi alır |
| `npm run preview` | Production derlemesini önizler |
| `npm run lint` | ESLint çalıştırır |
