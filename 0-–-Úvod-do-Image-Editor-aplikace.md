**Image Editor** je Android aplikace vytvořená v jazyce **Kotlin**, která umožňuje provádět základní úpravy fotografií a spravovat je prostřednictvím interní galerie.
Aplikace je navržena tak, aby uživateli poskytla jednoduché a intuitivní prostředí pro:

- úpravu vzhledu obrázků (jas, kontrast, sytost),
- aplikaci černobílého filtru,
- reset všech úprav,
- uložení výsledné podoby obrázku,
- práci se seznamem již uložených obrázků.

Aplikace nevyužívá databázi. Informace o obrázcích ukládá pomocí **SharedPreferences**, zatímco samotné soubory ukládá do interního úložiště aplikace.

---

## 🎯 Hlavní funkce aplikace

### Úprava obrázků

Uživatel může zvolit libovolnou fotografii z galerie zařízení a provést nad ní následující úpravy:

- **Jas (Brightness)** – zvýšení či snížení světlosti pomocí úpravy hodnot RGB.
- **Kontrast (Contrast)** – změna dynamiky světlých a tmavých oblastí obrázku.
- **Sytost (Saturation)** – zesílení nebo oslabení barevnosti.
- **Černobílý režim (Grayscale)** – okamžité převedení do odstínů šedi.
- **Reset** – navrácení obrázku i všech hodnot sliderů do výchozího stavu.

Úpravy jsou realizovány pomocí třídy **ColorMatrix**, která umožňuje kombinaci jasového posunu, kontrastu i saturace v jednom filtru aplikovaném na výsledný bitmapový obrázek.