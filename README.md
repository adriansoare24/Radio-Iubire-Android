# Radio Iubire – by Adrian Media

Proiect Android nativ în Kotlin, Jetpack Compose, AndroidX Media3 (ExoPlayer + MediaSession) și WebView.

## Ce include
- Player radio pentru `http://89.39.189.24:7070/stream`
- Redare în fundal prin `MediaSessionService`
- Notificare media cu Play/Pause (fără buton Stop separat)
- Citire titlu/artist din metadatele ICY atunci când serverul le transmite
- Pagini integrate: Dedicații, Facebook și Politica de confidențialitate
- Contact prin email și apel telefonic
- Distribuire aplicație și buton de recenzie Google Play
- Mesaje de stare pentru conexiune și redare
- Temă vișiniu, roșu și roz; logo și iconiță vectorială originale

## Deschidere și compilare
1. Descarcă și dezarhivează proiectul.
2. Deschide folderul `Radio-Iubire-Android` în Android Studio (versiune recentă).
3. Lasă Android Studio să sincronizeze Gradle.
4. Pentru APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Pentru AAB: **Build > Generate Signed Bundle / APK > Android App Bundle** și semnează cu cheia ta de release.

Cerințe: Android Studio recent, JDK 17 și conexiune la internet pentru descărcarea dependențelor Gradle.

## Setări de personalizat înainte de publicare
- Verifică dacă serverul radio transmite metadate ICY Now Playing. Dacă nu, aplicația nu poate inventa titlul sau artistul; va afișa „Radio Iubire”.
- Înlocuiește URL-ul de recenzie din `MainActivity.kt` cu linkul Google Play real după publicare.
- Verifică adresa de email și numărul de telefon înainte de publicare.
- Pentru Facebook, afișarea poate depinde de politicile Facebook privind WebView și autentificare.
- Politica de confidențialitate trebuie să fie publicată și să descrie exact datele colectate de aplicație.

## Notă despre HTTP
Streamul furnizat este HTTP, nu HTTPS. Manifestul permite cleartext pentru a putea reda această adresă. Dacă furnizorul radio oferă HTTPS, este preferabil să folosești adresa securizată.

## Identificator aplicație
`ro.adrianmedia.radioiubire`

Schimbă `applicationId` înainte de prima publicare dacă dorești alt identificator. După publicare, acesta nu mai poate fi schimbat pentru aceeași aplicație din Google Play.
