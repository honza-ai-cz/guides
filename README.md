# Honza AI: web s návody zdarma

Statické stránky bez build kroku, bez měření, bez formulářů a bez požadavků na cizí servery (font je uložený u nás).
Všechny odkazy jsou relativní, takže složka funguje na GitHub Pages, na Netlify i z lokálního serveru.
Čeština je hlavní jazyk (rozhodnutí z 17. 12. 2026), anglická verze leží v `en/` a dál se nerozvíjí.

**Agent nic nenasazuje, nepushuje ani nezakládá účty. Všechny kroky níže děláš ty.**

## Co ve složce je

| Cesta | Veřejné? | Co to je |
|---|---|---|
| `index.html` | ano | Rozcestník „Návody zdarma od Honzy“: odkaz do bia na Instagramu |
| `opensky/index.html` | ano | Český návod na Opensky (odkaz z DM na JARVIS) |
| `opensky/demo-cart.jpg` | ano | Záběr z ukázky autora Opensky, s popiskem „Obrázek: Opensky“ |
| `opensky/SOURCES.md` | ano | Každé tvrzení na stránce se zdrojem a datem ověření |
| `en/` | **ne** | Anglická verze se značkou Mira (pozastaveno); na web Honza AI se nenasazuje a české stránky na ni neodkazují |
| `assets/` | ano | Styl, obrázky Honzy (naše; obrázky Miry zůstávají pro `en/`), font Bricolage Grotesque a jeho licence OFL |
| `.nojekyll` | ano | Říká GitHub Pages, ať soubory servíruje tak, jak jsou |
| `README.md` | **ne** | Tenhle soubor (interní) |
| `dm-copy.md` | **ne** | Texty DM a odpovědí (interní) |
| `opensky/preview-mobile.png` | **ne** | Celostránkový náhled v šířce telefonu (interní) |

## Náhled u sebe

```bash
.venv/Scripts/python.exe -I -m http.server 8765 --bind 127.0.0.1 --directory site/guides
```

Pak otevři http://127.0.0.1:8765/ a http://127.0.0.1:8765/opensky/. Server zastavíš Ctrl+C.

## Před zveřejněním

1. Projdi si návod jednou celý na telefonu.
2. V den vydání Reelu znovu zkontroluj počet hvězd na GitHubu. Pokud přeskočil další stovku, uprav ho:
   - na stránce;
   - v `opensky/SOURCES.md` (tvrzení 3);
   - v DM.
3. Až bude Reel venku na českém účtu, doplň odkaz „Podívej se na Reel“. Na obou místech je připravený
   v komentáři `<!-- OWNER: ... -->`:
   - v `index.html` (karta návodu);
   - v patičce `opensky/index.html`.

   Český účet je `honza.ai` (zobrazované jméno „Honza AI“). Odkaz na Instagram na stránkách zatím není.

## Varianta A: GitHub Pages (doporučeno, potvrzeno)

Výsledek: https://honza-ai-cz.github.io/guides/ (rozcestník) a https://honza-ai-cz.github.io/guides/opensky/ (návod).

1. Na github.com v organizaci `honza-ai-cz` založ nový repozitář:
   - název `guides`;
   - **Public** (GitHub Pages na bezplatném plánu potřebuje veřejný repozitář a web je stejně veřejný);
   - nech ho prázdný: bez README, licence i .gitignore.
2. V Git Bash ho naklonuj **mimo** tenhle projekt a zkopíruj do něj jen veřejné soubory:

   ```bash
   cd /c/MyProjects
   git clone https://github.com/honza-ai-cz/guides.git honza-ai-guides
   cd honza-ai-guides
   SRC=/c/MyProjects/youtube-screep/site/guides
   cp -r "$SRC/index.html" "$SRC/.nojekyll" "$SRC/assets" "$SRC/opensky" .
   rm -f opensky/preview-mobile.png
   git add -A
   git status
   ```

   Zkontroluj výpis `git status`:
   - má obsahovat jen `.nojekyll`, `index.html`, `assets/…` a `opensky/index.html` (složku `en/` nekopíruj),
     `opensky/demo-cart.jpg` a `opensky/SOURCES.md`;
   - nesmí obsahovat `README.md`, `dm-copy.md` ani `preview-mobile.png`.
3. Commitni a pushni:

   ```bash
   git commit -m "Rozcestník a návod na Opensky"
   git push
   ```

4. V repozitáři na github.com: **Settings → Pages → Build and deployment → Source: Deploy from a branch →
   Branch: `main`, složka `/ (root)` → Save.**
5. Počkej, až Pages ukáže adresu webu (obvykle pár minut). Pak obě adresy otevři na telefonu.
6. Dej https://honza-ai-cz.github.io/guides/ do odkazu v profilu na Instagramu.
7. Při každé další úpravě zkopíruj změněné soubory do `honza-ai-guides` znovu, commitni a pushni.

Poznámky:
- GitHub Pages nemá statistiky, takže počet kliknutí nebude znám.
- Podmínky GitHubu nedovolují používat Pages hlavně k obchodním transakcím. Kdyby návod někdy vedl na placenou
  pokladnu, přesuň ho jinam (další volba je Cloudflare Pages). Zdroj: research/business/2026-12-16-comment-to-dm.md, b-38.

## Varianta B: Netlify Drop (náhradní)

1. Připrav čistou složku jen s veřejnými soubory. Nejjednodušší je spustit řádky `cp` a `rm` z kroku A2 do
   prázdné složky, bez řádků s `git`.
2. V prohlížeči otevři https://app.netlify.com/drop a přihlas se, nebo si založ účet Netlify, pokud o to požádá.
   Účet zakládáš ty. Současný postup Dropu (přihlášení, převzetí webu) je UNKNOWN: projektový guard agentovi
   Netlify blokuje, takže to nebylo ověřené.
3. Přetáhni složku na stránku. Netlify dá adresu `https://<náhodný-název>.netlify.app`, kterou můžeš v nastavení
   webu přejmenovat. Návod pak bude na `/opensky/`.
4. **Uprav DM:** `dm-copy.md` počítá s adresou na GitHub Pages. Na Netlify změň odkaz dřív, než automatizaci zapneš.

Limity Netlify Free (ověřeno 16. 12. 2026, research b-39):
- 300 kreditů měsíčně, jako pevný limit;
- každé produkční nasazení stojí 15 kreditů;
- přenos dat stojí 20 kreditů za GB;
- když kredity dojdou, pozastaví se **všechny** weby až do dalšího měsíce.

Virální Reel by tak mohl návod shodit, proto je první volbou GitHub Pages.

## Aktualizace návodu na Opensky

Opensky vychází často (z 0.7.0 na 0.9.0 za dva dny). Při novém vydání:
1. Znovu přečti README a poznámky k vydání.
2. Uprav kroky, verzi, názvy a velikosti souborů, počet hvězd a datum „Naposledy aktualizováno“.
3. Uprav `opensky/SOURCES.md`, aby odpovídal.

Ve verzi 0.9.0 se změnilo nastavení:
- z tlačítka „Skip for now“ je „Decide later“;
- klíč Gemini se vkládá přes „Use an API key“.

Popisek k Reelu na Skydive (balíček z 18. 12.) má ještě staré kroky z verze 0.7.0.
