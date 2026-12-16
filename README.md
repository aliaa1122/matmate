# MatMate Android (WebView)

Uygulama Android'in kendi tarayıcı motorunu (WebView) kullanır. Tahta, kurallar ve Stockfish tarayıcı tarafında çalışır.

## 1. Eksik dosyaları koy (bir kerelik)

Bu dosyalar paketin içinde olmalı. Ben indiremediğim için sen indirip koyacaksın:

| Dosya | Nereye | Kaynak |
|---|---|---|
| `chess.js` | `app/src/main/assets/chess.js` | https://cdn.jsdelivr.net/npm/chess.js@1.0.0-beta.1/dist/chess.js (sağ tık > Farklı kaydet) |
| `stockfish-18-lite-single.js` | `app/src/main/assets/engine/` | Stockfish.js deposu: https://github.com/nmrugg/Stockfish.js (lite single-threaded) |
| `stockfish-18-lite-single.wasm` | `app/src/main/assets/engine/` | Aynı yerden, `.js` dosyasıyla yan yana |

İki Stockfish dosyası aynı klasörde olmalı.

## 2. APK derle (Windows, WSL gerekmez)
1. Android Studio'yu kur: https://developer.android.com/studio
2. Android Studio'da `File > Open` ile `MatMate_Android` klasörünü aç. İlk açılışta gerekli SDK'ları kendisi indirir.
3. `Build > Build App Bundle(s) / APK(s) > Build APK(s)` seç.
4. Çıkan APK: `app/build/outputs/apk/debug/app-debug.apk`. Telefona atıp kur.

## Notlar
- Analiz derinliği mobilde 10–12 arasında tutulursa hızlı yanıt verir. Yüksek derinlik telefonda yavaş olabilir.
- Motor ilk açılışta yüklenir, "Motor hazır" yazana kadar analiz beklemesi gerekebilir.
- Uygulama tamamen çevrimdışı çalışır, internet izni istemez.
