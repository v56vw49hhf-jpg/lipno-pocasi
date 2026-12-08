# lipno-pocasi

Lokální předpověď pro Adventure Park Lipno (Černá v Pošumaví, Frymburk).

Skript nevyrábí nový fyzikální model. Bere předpovědi zhruba osmnácti existujících modelů, měří je proti stanici ČHMÚ v Černé v Pošumaví, opravuje jejich soustavné chyby a míchá je podle toho, jak se v posledních týdnech trefovaly.

## Co tu je

| Soubor | K čemu |
|---|---|
| `pocasi.py` | celý výpočet |
| `pwl_export.py` | převod exportu z ProWeatherLive (CSV po 5 minutách) na hodinová data |
| `.github/workflows/pocasi.yml` | spouštění na GitHub Actions |
| `out/verifikace.md` | zpětné vyhodnocení: jak se které modely trefovaly a co přinese směs |
| `out/skill.json` | totéž strojově; odsud si předpověď bere zvolený způsob kalibrace |
| `out/predpoved.md` | aktuální předpověď pro obě místa |
| `out/predpoved.json` | totéž strojově |
| `data/stanice/<místo>/RRRR-MM.csv` | hodinová data vlastních stanic stažená z Weather Underground |
| `out/overeni.md` | průběžné ověření vydaných předpovědí teploty proti vlastním stanicím (7 a 30 dní), bez opravy a po opravě |
| `data/archiv/<místo>/RRRR-MM.csv` | archiv vydaných předpovědí teploty a oblačnosti (každý běh, do 120 h dopředu); zpětně doplněno z historie repozitáře od 17. 11. 2026 |
| `data/pwl_<místo>.csv` | jednorázový export z ProWeatherLive převedený na hodiny (nepovinné) |

## Spuštění

Actions → Lipno pocasi → Run workflow:

- `forecast`: aktuální předpověď (asi 2 minuty)
- `verify`: zpětné vyhodnocení od zadaného data (10 až 20 minut)
- `both`: obojí

Pravidelné spouštění je v souboru workflow připravené, ale zakomentované.

## Volitelná tajemství (Settings → Secrets and variables → Actions)

- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`: předpověď se po každém běhu pošle do Telegramu
- `OPENMETEO_API_KEY`: klíč k placenému tarifu Open-Meteo
- `WU_API_KEY`: klíč API z Weather Underground (Member Settings → API Keys); skript si pak sám stahuje hodinová data vlastních stanic

## Zdroje a podmínky

- Předpovědi: [Open-Meteo](https://open-meteo.com), data CC BY 4.0. Bezplatné API je jen pro nekomerční použití.
- Měření: ČHMÚ, [opendata.chmi.cz](https://opendata.chmi.cz), stanice Černá v Pošumaví (0-203-0-11547).

## Vlastní stanice

- Lanový park (terasa): Weather Underground `IERNVP8`. Po doplnění `WU_API_KEY` se při `verify` stáhne historie a při každém běhu posledních 7 dní.
- Wake Frymburk: na Weather Underground zatím není. Po založení zařízení doplnit jeho ID do `SITES["frymburk"]["wu"]` v `pocasi.py`. Historie od 11/2024 je v `data/pwl_frymburk.csv`.
- Export z ProWeatherLive (Settings → Devices → zařízení → Export Data) se převede takto:
  `python pwl_export.py EXPORT.csv data/pwl_frymburk.csv` (pro lanový park `data/pwl_cerna.csv`).
- Kontrola dat (při každém běhu): vyřadí se úseky, kdy čidlo neposílalo data, kdy stál anemometr (24 hodin skoro samé nuly, nebo nula při větru na stanici ČHMÚ) a měsíce, kdy srážkoměr naměřil méně než pětinu toho co ČHMÚ.
- Vítr a nárazy se vždy kalibrují podle stanice ČHMÚ (volné prostranství, 10 m nad zemí). Vlastní stanice jsou v závětří a slouží jen k porovnání: `verifikace.md` ukazuje, kolik stanice ukáže při jakém větru na ČHMÚ.
- Teplota: u obou míst `verify` porovná kalibraci podle vlastní stanice s kalibrací převzatou ze stanice ČHMÚ a rozhodne (`out/skill.json`, `targets.<místo>.transfer.T.use`): `all` = podle vlastní stanice, `night` = jen v noci (čidlo se na slunci přehřívá), `none` = stanice kalibraci nezlepší. Data starší než 14 dní se nepoužijí. Vypnout to jde nastavením `"own": ()` u místa v `SITES`.

## Oprava teploty podle oblačnosti

Vyhodnocení vydaných předpovědí (17. 11. – 8. 12. 2026) ukázalo, že při zataženo teplota sedí, ale při jasné obloze vychází o 2 až 3 °C tepleji, než stanice naměří (vyzařování a inverze v kotlině, sníh). Kalibrace jednotlivých modelů průměruje odchylku za 60 dní a tuhle závislost nezachytí.

Každý běh proto z archivu vydaných předpovědí za posledních 30 dní spočítá, o kolik se předpověď mýlí v závislosti na předpovídané oblačnosti (přímka: chyba = a + b × podíl jasné oblohy), a teplotu do 72 hodin dopředu o 80 % této chyby opraví (nejvýš o 3 °C). Při méně než 150 ověřených hodinách se neopravuje. Odhad se přepočítává každý běh, takže se přizpůsobí sezóně.

## Co chybí

- Srážky nejsou kalibrované, jen se ukazuje shoda modelů.
- Bouřky: jen hrubé riziko z modelů, žádný radar.
