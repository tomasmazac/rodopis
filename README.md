# Rodopis

Statický web s rodokmenem, generovaný nástrojem [Hugo](https://gohugo.io/) (min. verze 0.158).

## Spuštění

```bash
hugo server     # náhled na http://localhost:1313 s automatickým obnovováním
hugo --minify --cleanDestinationDir   # build do složky public/ (smaže z ní staré soubory)
```

Výsledek ve `public/` je samostatný: všechny odkazy jsou relativní, takže funguje na libovolné adrese i otevřený přímo z disku (`public/index.html`), bez serveru.

Build potřebuje celou git historii (`enableGitInfo`, datum „Naposledy upraveno“).

- `hugo server` zapisuje do `public/` a soubory, které už nevznikají (např. po přejmenování stránky), nemaže. Když lokálně funguje adresa, která by neměla, pomůže `hugo server --cleanDestinationDir`.
- `hugo server` přesměruje `…/index.html` na `…/`. Na produkci je to obráceně: platí jen adresa s `index.html`.
- Verze Huga na Netlify je v `netlify.toml` (`HUGO_VERSION`). Při aktualizaci Huga lokálně změnit i tam.

## Struktura

| Cesta | Obsah |
|---|---|
| `content/osoby/` | stránky osob (`prijmeni-jmeno-id.md`) |
| `content/hroby/` | hrobová místa (`mesto-id.md`) |
| `content/` | ostatní stránky (matriky, zdroje, …) |
| `static/images/` | fotografie a dokumenty k osobám |
| `static/` | ostatní soubory kopírované beze změny (favicony, PDF) |
| `data/prijmeni.yaml` | seznam zkoumaných příjmení na úvodní stránce |
| `data/presmerovani.yaml` | dřívější adresy stránek osob a id osoby, na kterou přesměrují |
| `scripts/new-id.sh` | vypíše nové volné id osoby nebo hrobu |
| `layouts/`, `assets/` | šablony, styly, skript vyhledávání a logo (při buildu se převede do WebP) |

## Adresy

- Každá stránka má jedinou adresu, a to s `.html` (sekce `…/index.html`). Odkazy na webu vedou vždy na ni.
- Adresy bez `.html` přesměrovává pravidlo 301 v `_redirects`, které vzniká při buildu (`layouts/home.redirects`). Ručně se nepíše.
- V `netlify.toml` je vypnuté „Pretty URLs“ Netlify, které by odkazy přepisovalo bez `.html`.

## Psaní stránek

Frontmatter osoby:

```yaml
---
id: p1rxx5          # trvalé id osoby, název souboru jím končí
title: Emanuel Mazač
firstName: Emanuel
surname: Mazač
birthDate: 1895-12-18   # RRRR, RRRR-MM nebo RRRR-MM-DD, podle toho, co je známo
deathDate: 1949-03-13
father: bn9bff      # id otce, nebo text pro otce bez stránky: "Josef Frumar (?–?)"
mother: q0r7kx      # totéž pro matku
children:           # jen děti bez vlastní stránky; děti se stránkou se doplní samy
  - "Ludmila Volštátová (1906–?)"
birthPlace: "[Česká Kamenice](https://cs.wikipedia.org/wiki/%C4%8Cesk%C3%A1_Kamenice)"  # smí být odkaz
deathPlace: Praha
occupation: diplomat
photo: mazac-emanuel-portret.jpg # čtvercová fotka do infoboxu ze static/images (508 × 508 px)
mtDna: H1c3         # haploskupina mtDNA; osoba se objeví na stránce /mtdna/h1c3.html
yDna: I-FT413013    # haploskupina Y-DNA; stránka /y-dna/i-ft413013.html
isGenerated: true   # jen pro stránky vygenerované z GEDCOM
draft: true         # stránka se negeneruje; odkazy na ni jsou jen text
---
```

### Název souboru a id

- Soubor osoby se jmenuje `prijmeni-jmeno-id.md`, např. `mazac-emanuel-p1rxx5.md`:
  - `prijmeni` je u žen rodné příjmení, `jmeno` jen první křestní jméno,
  - malá písmena bez diakritiky, mezery a ostatní znaky nahrazuje pomlčka,
  - na konci je `id` z frontmatteru.
- `id` vypíše `scripts/new-id.sh`. Má 6 znaků z abecedy [Crockford Base32](https://www.crockford.com/base32.html) (číslice a malá písmena bez `i`, `l`, `o`, `u`) a vždy začíná písmenem, jinak by YAML id jako `123e45` přečetl jako číslo.
- `id` je trvalá totožnost osoby: nikdy se nemění a nepoužije se znovu, ani po smazání osoby.
- Build skončí chybou, když `id` chybí nebo nemá správný tvar, když ho mají dvě stránky, nebo když jím název souboru nekončí.
- Přejmenování souboru (např. oprava jména) mění adresu stránky. Starý název bez `.md` je potřeba zapsat do `data/presmerovani.yaml` s `id` osoby, jinak stará adresa vrátí 404. Build skončí chybou, když tam je `id`, které žádná stránka nemá.
- Po přejmenování ukáže „Naposledy upraveno“ datum přejmenování: git historii přes přejmenování nesleduje.

### Obsah stránky

- Odkaz na jinou osobu: `[Josef Mazač](mazac-josef-bn9bff.md)` – Hugo ho převede na URL a při buildu upozorní na neexistující stránku. Odkaz na stránku s `draft: true` se zobrazí jako text.
- Odkaz na soubor ve `static/` (PDF, sken) začíná `../`, např. `[Rešerše](../D01_02_Prvopis_verze_3EEA4C20.pdf)`. Existenci souboru build nekontroluje.
- Přepis zdroje k osobě (životopis, zápis z kroniky) má vlastní stránku ve složce `content/zdroje/<soubor osoby bez .md>/`, např. `content/zdroje/mazac-emanuel-p1rxx5/cv.md`. Osoba na ni odkazuje `/zdroje/…/cv.md`.
- Nedělitelné mezery doplní build sám (`layouts/_partials/nbsp.html`): po jednopísmenných předložkách a spojkách, v datech, mezi číslem a slovem („21 let“), po zkratce před číslem („čp. 405“) a po titulu („MUDr. Marie“). Jinde (iniciály, „Praha 1“) se píše `&nbsp;` ručně.
- Zdroje jsou poznámky pod čarou: v textu `[^1]`, na konci stránky nadpis `## Zdroje` a pod ním `[^1]: Popis zdroje`. Sousední odkazy (`[^2][^1]`) se na webu spojí do `[1, 2]`. Zdroj, který v textu není citovaný, Hugo nezobrazí; build na to upozorní.
- Sekce „Rodiče“, „Sourozenci“, „Potomci“ a „DNA“ se do textu nepíšou. Vytvoří je šablona z `father`, `mother`, `children`, `mtDna` a `yDna` a vloží je za vyprávění, před sekce „Útržky“, „Jmenovec“, „Odkazy“, „Externí odkazy“ a „Zdroje“.
- Infobox vpravo vedle úvodu (`layouts/_partials/infobox.html`) vznikne z frontmatteru: narození, úmrtí s věkem, povolání, rodiče, DNA a fotka. Řádek bez údaje se nezobrazí. Věk je přesný jen ze dvou úplných dat, jinak z roků („ve věku 53–54 let“). Místo může být odkaz: `deathPlace: "[Český Brod](https://cs.wikipedia.org/wiki/Český_Brod)"`.
- Jinde (seznamy příbuzných, vyhledávání) se z `birthDate` / `deathDate` ukazuje jen rok. Build skončí chybou, když datum nemá správný tvar nebo když stránka ještě má starší pole `birth` / `death`.
- Vztah se zapisuje jen u dítěte (`father`, `mother`). Potomky se stránkou šablona najde sama; do `children` patří jen děti bez stránky, jinak budou na stránce dvakrát. Build skončí chybou, když `father` / `mother` vypadá jako id, ale taková osoba není, nebo když je v `children` id.
- Sourozenci jsou ostatní děti rodičů, kteří mají stránku: děti se stránkou i text z `children` rodiče. Kdo má oba rodiče jen jako text, sourozence nemá. „(po otci)“ / „(po matce)“ se ukáže jen u sourozence se stránkou, který má druhého rodiče zapsaného jinak.
- V seznamech příbuzných se ukazuje rodné jméno (`firstName` + `surname`) a roky ze stránky příbuzného, ne titulek.
- Haploskupina se zapisuje do `mtDna` / `yDna` u každé osoby, která ji má (mtDNA dědí všechny děti matky, Y-DNA synové otce). Nic se nedopočítává: osoba bez pole na stránce haploskupiny není. Kdo ji nezdědil (např. adopce), pole nemá.
- Stránka haploskupiny řadí zapsané osoby do stromu podle `mother` (mtDNA) nebo `father` (Y-DNA). Osoba, jejíž matka/otec v seznamu chybí, začíná vlastní větev – to bývá místo, kde pole někomu chybí.
- Ve vyhledávání má zelený puntík před jménem každý přímý předek osob z `rootIds` v `hugo.toml` (i ty osoby samy), dohledaný přes `father` / `mother`. Bez `rootIds` se značka nezobrazuje; neexistující id build zastaví.
- `isGenerated: true` přidá upozornění „Vygenerovaná stránka“, skryje stránku před vyhledávači (`noindex`) a vynechá ji ze sitemapy.
- Fotografie ze `static/images/`:
  `{{< photo src="soubor.jpg" alt="Popisek" size="md" >}}`
  (`size`: `sm` / `md` / `lg`). Na web se fotka zmenší na šířku max. 1480 px a převede do WebP (kvalita 85); originál zůstává na webu i v repozitáři beze změny. Chybějící fotka build zastaví.
  Zdroj se v popisku cituje stejně jako v textu (`alt="Matriční záznam [^3]"`) a dostane stejné číslo. Musí být citovaný i v textu, jinak build skončí chybou.
- Fotka do infoboxu (`photo`) je čtvercový výřez z jiné fotky, 508 × 508 px (dvojnásobek šířky boxu), uložený jako `static/images/prijmeni-jmeno-portret.jpg`. Zdrojová fotka se nemění a v repozitáři být nemusí.
  Aby portréty vedle sebe působily stejně, mají všechny stejnou kompozici:
  - temeno hlavy asi v 9 % výšky, oči ve 41 %, brada asi v 69 %,
  - hlava vodorovně uprostřed.

  Když fotka na takový výřez nestačí, použije se největší čtverec, který se do ní vejde.
- Upozornění:

  ```markdown
  > [!WARNING] NEKOMPLETNÍ INFORMACE
  > Chybí matriční záznam o úmrtí nebo úmrtní list.
  ```

### Hroby

- Jeden soubor = jedno hrobové místo, `content/hroby/mesto-id.md` (id ze `scripts/new-id.sh`, stejná pravidla jako u osob):

  ```yaml
  ---
  id: zmfx9s
  country: Slovensko
  town: Malý Lapáš
  cemetery: Hřbitov Malý Lapáš
  place: "114"          # číslo hrobu; neznámé = pole vynechat
  people:               # pořadí jako na náhrobku; id osoby, nebo text pro osobu bez stránky
    - mfdspm
    - "Veronika Ballová"
  ---
  ```

- Fotky, odkazy a poznámky patří do textu pod front matter. `## Odkazy` jsou související stránky na našem webu (hrob, zdroje), `## Externí odkazy` vedou mimo web.
- Titulek, stránky měst (`/hroby/mesta/…`) a zemí (`/hroby/zeme/…`), přehled `/hroby/` a drobečková navigace vzniknou z polí. Nové město nebo země se objeví samo s prvním hrobem.
- Stejný název = stejné místo: dvě obce se stejným jménem se v `town` musí rozlišit, např. `Nová Ves (Plzeň-sever)`.
- Odkaz na hrob přidá šablona sama podle `people` do sekce „Odkazy“ (když stránka žádnou nemá, vytvoří ji před „Externí odkazy“ nebo „Zdroje“); u osoby se hrob nezapisuje.
- Build skončí chybou, když hrob nemá `people`, `country`, `town` nebo `cemetery`, nebo když v `people` je id, které žádná osoba nemá.
