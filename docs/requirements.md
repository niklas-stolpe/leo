# Leo – krav

**Version 2026-09-25.** Ett krav per rad. Status flippas i den PR som levererar kravet
(granskaren kontrollerar). Referera ID:n i issues och PR-texter (`Uppfyller: F-10`).
Prio = milstolpe; allt är `v1` tills Admin säger till.
Status: `Backlog` · `Pågår` · `Klar` · `Utgått` (kvar, överstruket, med orsak).
Verifiering: `leo` (Leo eller Admin har tittat på versionen) · `claude` (Claude har kontrollerat i webbläsaren mot förhandsvisningen) · `bygg` (CI bygger och kontrollerar) ·
`lighthouse` (mätt med Lighthouse på förhandsvisningen) · `admin` (Admin har kontrollerat) · `–` (ej verifierad).

Kraven skrivs så att Leo förstår dem: vad besökaren ska se, göra eller känna. Tekniken står i
"Klart när" eller i `docs/process.md`, inte i själva kravet.

## Ändringslogg

| Datum | Ändring |
|---|---|
| 2026-12-16 | #145 (Leo via mejl): antalet på startsidan räknar bara käppar utanför Galleriet (30), och Galleriet visar inget antal (F-90). Käpp 42 markeras som såld (F-12). |
| 2026-12-13 | #145 (Leo via mejl): priset på alla käppars egna sidor skrivs dubbelt så stort (F-89). |
| 2026-11-24 | #138: Leo fick inga mejl 22/11 kl 21:10 och framåt. Inkorgen slutade bevaka ärendet 7 dagar efter att det stängts (15/11), fast Leo mejlade vidare i samma tråd – svaren skrevs men skickades aldrig. Krav F-86 (räkna från senaste aktiviteten). |
| 2026-12-02 | #145 (Leo via mejl): rubriken "Käppmakaren på SVT" och länk till SVT:s inslag under bilderna på Om Leo (F-87). |
| 2026-12-08 | #145 (Leo via mejl): bilderna på nr 51 och nr 52 ligger högre i rutan på startsidan så att hela handtaget syns – en justering, inget nytt krav. |
| 2026-12-08 | #145 (Leo via mejl): bilderna på nr 51 och nr 52 flyttas ända upp i rutan på startsidan så att handtagen syns ännu mer – en justering, inget nytt krav. |
| 2026-12-09 | #145 (Leo via mejl): käpp 52 får bilden med skaftet tillbaka, till vänster om närbilden på käppens egen sida; närbilden är kvar som startbild (F-88). |
| 2026-12-08 | #145 (Leo via mejl): två nya käppar, nr 51 (Curly Mindi, 4 900 kr) och nr 52 (Raptors klo, 5 300 kr), överst i small/medium med märket "Ny". Märket sitter kvar på nr 50 tills Leo ber om att det tas bort; flera nya käppar ligger med den nyaste först (F-83). |
| 2026-11-24 | #145 (Leo via mejl): märket "Ny" (F-83) görs dubbelt så stort och flyttas till högra hörnet. |
| 2026-11-24 | #145 (Leo via mejl): märket "Ny" (F-83) flyttas tillbaka till vänstra hörnet, kvar i den nya storleken. |
| 2026-11-22 | #138: käpp 50 (PR #140, gren kappa/138-nr-50) stod still i fyra timmar – mejl-version hoppade över allt utom claude/issue-…, så granskningsfyndet rättades aldrig och ingen version blev av. CLAUDE.md säger kappa/… för käppar. Krav F-84. |
| 2026-11-22 | #138 (Leo via mejl): ny käpp nr 50 (Tiger Myrtle, small/medium, 6 800 kr) med närbilden som huvudbild, och märket "Ny" (F-83) som kan sättas på fler käppar. |
| 2026-11-15 | Admin: version 55 och 56 saknades på versionssidan – sidan byggdes sekunder efter att versionen skapats, innan GitHubs lista hade fått med den. Förhandslänkarna i Leos mejl var dessutom trasiga i flera dagar utan att någon märkte det. Krav F-79 (vänta på versionen), F-80 (mejl först när den syns), F-81 (länken fungerar), F-82 (Niklas får mejl annars). |
| 2026-11-12 | #132 (Leo via mejl): ny hälsningstext på startsidan (svenska ord för ord, engelska översatt av Claude); de två onumrerade galleribilderna får egen sida (F-77, ändrar F-71 som sa "utan egen sida") och käppstället visas hela mitt i rutan (F-78). |
| 2026-11-07 | Admin: gränsen stoppade Leo i fredags kl 20:52–21:02, och han fick vänta till morgonen. Nu försöker processen igen själv när gränsen släpper (F-72–F-76): tiden läses ur felet, Leo får veta klockslaget, vakten väntar in försöket, och inget försök görs om Claude redan svarat. |
| 2026-11-07 | Admin: **allt i Leo-projektet skrivs på svenska** – nytt låst beslut B-11. Bakgrunden är att Eaves bytte till engelska (dess B-14/B-17), och utan raden kan någon ta det för en regel som gäller båda projekten. Beslutet rör arbetet – krav, process, kod, mejlen till Leo – inte sidans språk för besökaren, som är både svenska och engelska sedan F-63 till F-67. |
| 2026-11-05 | #112 (Leo via mejl): tio nya käppar, nr 39–48, med Leos texter och priser, översatta till engelska, och med stående bilder visade hela i rutan på startsidan. Inget nytt krav – de följer F-10 och F-65. |
| 2026-11-04 | #112: abonnemangets gräns stoppade Claude två gånger, och Leo fick svaret att "försök igen" skulle gå direkt, vilket inte gick. Felet syntes inte i loggen. Krav F-68 (eget besked), F-69 (när han kan försöka igen), F-70 (orsaken i loggen), med test i `scripts/claude-gransen-test.js`. |
| 2026-11-04 | #112 (Leo via mejl): sidan finns på engelska (F-63–F-67) – knapp "English" i menyn, engelska sidor under `/en/` och översatta käpptexter (`en.md` bredvid `index.md`), knapp "Svenska" tillbaka. Sidmallarna är nu gemensamma för båda språken (`components/`), texterna står i `lib/sprak.ts`. Översättningen är gjord av Claude och Leo har inte läst den än. |
| 2026-11-05 | #112 (Leo via mejl): ny käpp nr 49 (masurbjörk, samma text som nr 10, 8 900 kr) och två bilder som bara visas i Galleriet (F-71). |
| 2026-11-04 | #112 (Leo via mejl): två nya käppar – nr 37 (handtag i Surren wood, medium/large, 3 200 kr) och nr 38 (franskt valnötsträ, small/medium, 3 800 kr) – och bilder på verkstaden under presentationen på Om Leo (F-62). Av Leos 12 bilder användes 9: två var dubbletter och en var käppen nr 37. |
| 2026-11-04 | #112: när Leos väntande mejl kom in samtidigt startade bara det sista Claude (GitHub håller bara en körning i kö), och Claude kunde inte hämta bilder till `/tmp`. Krav F-60 (öppna bilder) och F-61 (alla mejl besvaras). Bilder hämtas nu till `mejlbilder/`, och Claude läser alla mejl sedan sitt senaste svar. |
| 2026-11-04 | Admin: kravet på inkorgens filer saknades, så Drive-felet kunde inte fångas. Nya krav F-53–F-59 (atomära: bild, film, länk, startfilens tjänster, larm, utgående mejl, oläst mejl), med test `scripts/inkorg-test.js` i `merge-pr.sh` och en behörighetskontroll i varje körning. Filmer tappades tidigare tyst. |
| 2026-11-04 | #112: startfilen visade inte Drive, så Google gav inte inkorgen rätt att spara Leos bilder och mejl med bilder fastnade. Startfilen nämner nu Drive, och inkorgens steg körs var för sig – ett mejl som inte går att ta emot stoppar inte det som ska ut till Leo, och Niklas får ett mejl om felet. |
| 2026-11-01 | #110: inkorgens vakt tog ett utskick till Leo (mejl-ut) för ett obesvarat mejl från Leo och köade "Kontakta Niklas" (togs bort innan det skickades). Vakten hoppar nu över utskick. Inkorgen hade också stått still 29/10–1/11: KOD_NYCKEL saknades efter ny inklistring av startfilen. |
| 2026-10-30 | #102: en processändring vars text nämnde Leos ärende ("Closes 102") togs för Leos ändring, och Leo fick ett felaktigt "din ändring har fastnat". mejl-version.yml tar nu bara Claudes grenar för Leos mejl (claude/issue-…). |
| 2026-10-29 | #102: två ändringar blev klara samtidigt och båda räknade fram version 41 – den andra fick ingen version (skapades för hand som 42). version-release.sh tar nu nästa lediga nummer om taggen redan finns. |
| 2026-10-29 | #102 (Admin): två av Leos ändringar fastnade – #106 hade "Closes 102" utan # (processen hittade inget ärende) och #107:s kravgrind rättades av Claude, som sedan inte fick starta om kedjan. Nu räknas "Closes 102" också, och jobbet efter i claude.yml startar mejl-version för ärendets granskade PR efter varje Claude-körning. |
| 2026-10-29 | #102 (Leo via mejl): ny rad F-52 – bilderna i Galleri blandas om vid varje besök. |
| 2026-10-28 | #48 (Admin): inkorgen klistras in en sista gång – Kod.gs är nu en startfil som hämtar logiken (inkorg/logik.js) från repot och kör den bara om HMAC-signaturen (inkorg/logik.sig) stämmer med KOD_NYCKEL. Signeras med scripts/signera-inkorg.sh på Admins dator; merge-pr.sh mergar inte osignerad logik. |
| 2026-10-28 | #58 (Admin): Leos ändring #93 krockade med #92 (två ändringar samtidigt) – GitHub kör då inga kontroller och kedjan stod still. Nu ser jobbet efter i claude.yml konflikten, mejlar Leo och ber Claude slå ihop main i grenen (högst två gånger, sedan stoppbesked). |
| 2026-10-28 | #58 (Admin): Leos ändring #92 fastnade när Cloudflare-bygget föll tillfälligt; "försök igen" körde om samma fallerade bygge och Claude bad Leo kontakta Niklas. Nu bygger mejl-version om automatiskt en gång (Leo mejlas först), och efter varje Claude-körning bygger processen om en PR vars bygge fallerat (lib.sh bygg_om). |
| 2026-10-27 | #58 (Admin): två av Leos ändringar fastnade – Claude fick inte köra gh pr create, så ingen PR och ingen version; vakten sa till Leo att kontakta Niklas. Nu öppnar claude.yml (jobbet efter) PR:en själv för en ny claude/issue-N-gren utan PR. Inkorgen rensar också Gmails svenska citatrad ("tis 27 okt. 2026 … skrev Leo <adress>:"), som tidigare följde med och gjorde Leos adress publik. |
| 2026-10-24 | #48 (Admin): bara Admin och Claude får skriva i repot, alla andra läsa. Claude startar bara när Admins konto skriver @claude (inkorgen skriver med det kontot). |
| 2026-10-24 | #48 (Admin): Leos gräns för byggtid borttagen – LEO_ACTIONS_BUDGET=0 betyder ingen gräns (minuterna räknas fortfarande, raden försvinner ur mejlen). Tokenkvoten per vecka gäller som förut. |
| 2026-10-24 | #48 (Admin): repot är publikt (obegränsade Actions-minuter). Mejladresser borta ur filerna (TILLATNA på versionssidan är nu en secret), Claude startar bara för medlemmar/medarbetare. Leos mejl blir publika ärenden – godkänt av Admin. |
| 2026-10-24 | #48 (Admin): personer på bild – andra än Leo går bra när ansiktet inte syns (t.ex. handen på nr-03/04/13–16); syns ett ansikte krävs Admins bekräftade samtycke. Alla 24 bilder granskade: bara Leo med ansikte (leo-vaggen.jpg, bekräftad). |
| 2026-10-22 | #48 (Admin): Leos byggtid begränsas till 10 % av organisationens Actions-minuter per månad (F-47) – leo-kvot.sh minuter räknar claude.yml, mejl-version.yml och granskning/kravgrind/tavla på hans PR:er; stopp och varning som för tokens; saldoraden visar byggtid kvar. Daglig requirements-audit avstängd i leo för att spara minuter – med `gh workflow disable requirements-audit` (Actions-inställning, ingen kodändring; slås på med `gh workflow enable`). |
| 2026-10-22 | #57 (Admin): informera först (F-51) – #64 fastnade (Cloudflare-bygget >10 min, och "försök igen" som tom commit startade ingen granskning) och Leo väntade i tre timmar. Nu: Leo mejlas innan något rättas (fixar_till_leo), "försök igen" startar mejl-version.yml direkt (workflow_dispatch), bygget får 25 min, och en vakt i inkorgen mejlar Leo och Niklas efter 45 min utan händelse och ber Leo kontakta Niklas efter 3 timmar. |
| 2026-10-21 | #48 (Admin): Leos kvot per vecka i stället för per månad (F-47) – 10 % av LEO_TOKEN_BUDGET per vecka, nollställs onsdag 05:00 svensk tid som Admins prenumeration; Leos modell Sonnet 5.5, effort medium (repo-variabler). |
| 2026-10-21 | #57 (Admin): Leo får alltid besked (F-51) – Leos första ändring (#59) fastnade tyst: kravgrinden stoppade på Uppfyller:-raden och Cloudflare byggde aldrig commiten. Nu ger varje stopp i mejl-version.yml och en krasch i claude.yml ett mejl till Leo med förslag (scripts/lib.sh stopp_till_leo); röd kravgrind → Claude rättar PR-texten själv (högst två gånger); Claude kör kravgrinden innan "Nu bygger jag"; "försök igen" = tom commit. |
| 2026-10-21 | #57 (Leo via mejl): startsidans överdel och menyn (F-50) – märket "llcanes" i stället för LEO, den gula raden "Handgjorda käppar" borttagen, rubriken "Leo Lowejko" + "(@llcanes)", ny ingress, "Se käpparna"; menyn Käpparna, Om Leo, Kontakt med dubbelt så stor text i huvudet (F-19); "beställningsverk" → "beställning av käpp" överallt på sidan. |
| 2026-10-21 | #57 (Leo via mejl): "(@llcanes)" under rubriken byts mot "Käppmakare"; menytexten i huvudet (Käpparna, Om Leo, Kontakt och "Meny") en tredjedel mindre (F-50, F-19). |
| 2026-10-26 | #57 (Leo via mejl): bildtexten "Leo bland sina käppar" borttagen; vanliga siffror i stället för romerska (Nº 12, "23 käppar"); grupperna heter nu "Dam small/medium" (nr 4, 13), "Herr medium/large" (nr 9, 22) och "Fler käppar" (övriga, tills Leo sagt var de hör hemma). Galleri-sidan väntar på Leos svar (vilka käppar är sålda, vilka bilder). |
| 2026-10-26 | #57 (Leo via mejl): nr 3, 6, 7, 12, 17, 19, 21 och 23 ligger nu i gruppen "Galleri" på startsidan (tidigare "Fler käppar"). Fler bilder till Galleriet väntar på Leo. |
| 2026-10-22 | #57 (Leo via mejl): startsidans bakgrundsbild på mobil – lägre topp och ljusare toning så att mer av käppen syns (F-50). |
| 2026-10-19 | #51 (Niklas via mejl, första testet av F-46): hälsningstexten på startsidan lite större (F-48) – från clamp(1.3rem, 2.4vw, 1.55rem) till clamp(1.5rem, 2.8vw, 1.8rem). |
| 2026-10-19 | #48 (Admin): Saldo och utskick (F-49) – leo-kvot.sh skriver saldot till ett stängt ärende med etiketten kvot som inkorgen läser och skriver sist i varje mejl; ärenden med etiketten mejl-ut skickas som nya mejl och blir sedan vanliga mejlärenden. Citatraden "… skrev <adress>:" rensas nu bort ur Leos svar. |
| 2026-10-19 | #48 (Admin): Leo mejlar Claude (F-46) – Google Apps Script i en egen Gmail-inkorg (inkorg/Kod.gs) gör mejl till issues och mejlar tillbaka text mellan <!-- till-leo -->-markörer; claude.yml svarar och bygger; mejl-version.yml mergar efter granskningen och mejlar länken. Admins styrning (F-47): repo-variabler LEO_CLAUDE_AKTIV/MODELL (Opus 5.5)/EFFORT (medium), månadskvot 10 % av LEO_TOKEN_BUDGET med varning vid 8 % (scripts/leo-kvot.sh). |
| 2026-10-19 | #45: version att jämföra – klassisk stil (som version 8) med samlingen på ljus elfenbensbakgrund och mörkare mässing (--samling-accent) så att små texter har kontrast ≥ 4,5. |
| 2026-10-19 | #43: version att jämföra – modern stil (Jost, tunt och rakt, ingen kursiv) med samma struktur som version 8. Stilen styrs av variablerna i layouten (--rubrik, --brodtext, --kursiv, --versal-vikt). |
| 2026-10-19 | #41 (Leo via Admin): ny struktur inspirerad av gilliscanes.com – stor bild, Leos hälsning (hans utkast), grupper (krok/skulpterad/T-handtag – Claudes förslag), meny med Om Leo, Beställningsverk, Kontakt (platshållare där Leos text saknas). Käppsidan med miniatyrer och materialdel (F-18); Nº I med Leos text, material och status privat. Leo vill inte att det kallas konst (B-10) – all sådan text borttagen. Pris väntar (Leo). |
| 2026-09-30 | #37 (Admin): Google-inloggning på versionssidan (F-45) – versionssidan blir en Worker med egen Google-inloggning (inte Cloudflare Zero Trust, som krävde betalkort), tillåtna adresser, live-märkningar och publicering direkt via Cloudflares API. Egen stabil demo `leo-demo` (F-44) med demo-utförande (PUBLIC_MILJO=demo, "Leo demo", DEMO-ikon); v1–v6 uppladdade dit bakåt. Stage blir Claudes arbetsyta (T-03, T-10). |
| 2026-09-30 | #35 (Admin): F-43 publicera en version på demo – `publicera-version.sh N demo` bygger om taggen som stage och lägger den på aliaset stage; knappen "Publicera på demo" och märkningen "På demo nu" på versionssidan; `publicera.yml` förstår "på demo". |
| 2026-09-26 | #29: F-16 mjuk entré – käpparna tonar fram vid scroll (CSS scroll-driven animation), ornamentet vidgas. Ingen JavaScript. |
| 2026-09-26 | #27: sitemap.xml (startsidan + alla käppar), robots.txt (prod tillåter och pekar ut sitemapen, stage stänger ute), kanonisk adress och og:url per sida. NF-04 Pågår tills Lighthouse SEO är mätt (#9). |
| 2026-09-26 | #25: F-15 käppen i helbild (dialog med största bildstorleken ≤ 2000 px) och bläddring med svep/piltangenter. |
| 2026-09-26 | #33 (Admin): B-06 ändrad – versioner fritt, prod bara när en version väljs. Merge → ny Cloudflare-version (`wrangler versions upload`, inte deploy) + tagg/release; prod byts med `publicera-version.sh` eller `publicera.yml` (issue "Publicera version N på prod", knappen på versionssidan). `leo-approval.sh` och `publish.yml` borttagna; `borja-om-fran.sh` för att fortsätta utveckla från en äldre version. T-04, F-02. |
| 2026-09-26 | #23 (Admin): versioner – varje publicering av något synligt blir en version (tagg + release), versionssida https://leo-versioner.niklasstolpe.workers.dev, "publicera version N på prod" direkt (scripts/publicera-version.sh). Historiken inlagd som version 1–3. Tre adresser: prod, demo (stage), versioner. F-40 Klar, F-41 Pågår, F-42 + Q-08 nya. |
| 2026-09-26 | #21 (Admin): bildtexten på startsidan "Leo och en vägg av käppar" → "Leo bland sina verk" (F-01). |
| 2026-09-26 | #19 (Admin): bygge, stage och prod flyttade från GitHub Actions till Cloudflare Workers Builds (Actions-minuterna tog slut 2026-09-25); `merge-pr.sh` kräver Cloudflare-checken; `deploy.yml` borttagen; reservväg `scripts/deploy-local.sh`; återanvändbar `docs/processmall.md`. B-03, T-03, NF-05. |
| 2026-09-25 | #17 (Admin): hemskärmsikoner – mörk prod-ikon med käpp i mässing, ljus stage-ikon med STAGE-etikett; manifest, apple-touch-icon, noindex på stage. F-31, nytt F-32. |
| 2026-09-25 | Admin (chatt): fast förhandsvisningsadress "stage" + fast prod-adress, i stället för en ny länk per ändring (T-03, T-07, NF-05). |
| 2026-09-25 | #5/#6: startsida och galleri i mörk, klassisk stil (Cormorant Garamond, mässing, ornament efter käpparnas ringar). 23 käppar ur Admins album, numrerade med romerska siffror – titel, år, material och status tomma tills Leo fyller i (F-12 kvar). F-01, F-03 (sidfot från #11/#13, nu i layouten), F-10, F-11 Klar; NF-03 (största bild 91 kB) Klar; NF-06 Pågår (ingen horisontell scroll vid 360 px i webbläsaren – mäts med Lighthouse i #9). Bilder på Jan Guillou hålls utanför tills samtycke (F-23, Q-05). |
| 2026-09-25 | Första versionen. Admin (chatt): egen webbplats som nav, Instagram/Facebook länkar dit, ingen webbshop, gratis drift, Leo godkänner genom att titta. Konton startar hos Admin och flyttas till Leo senare. |

## Terminologi

| ID | Term | Betyder |
|---|---|---|
| T-01 | **Leo** | Leo Lowejko, käppmakaren. Beställare och den som bestämmer över uttrycket – bestämmer hur sidan ska se ut och kännas. |
| T-02 | **Admin** | Niklas. Beslutar om säkerhet, konton, domän, pengar och låsta beslut (B-rader). |
| T-03 | **Stage** | Claudes arbetsyta, https://stage-leo.niklasstolpe.workers.dev – visar alltid den senast pushade ändringen. |
| T-08 | **Version** | En publicering till prod av något som syns: "Version 3 – Leo bland sina verk", med datum, vad som ändrades och en egen länk som visar den precis som den var. Tagg `vN` + GitHub Release. |
| T-09 | **Versionssidan** | https://leo-versioner.niklasstolpe.workers.dev – alla versioner, vilken som är på prod nu. |
| T-10 | **Demo** | https://leo-demo.niklasstolpe.workers.dev – den version Admin eller Leo har valt att visa för andra (F-44). |
| T-07 | **Prod** | Den publicerade sidan, https://leo.niklasstolpe.workers.dev (tills egen domän, Q-02). |
| T-04 | **Publicera** | Att välja en version för den riktiga sidan: "publicera version N på prod". Det är godkännandet (B-06). |
| T-05 | **Käpp-mappen** | `site/src/content/kappar/<namn>/` – en mapp per käpp med `index.md` (text) och bilderna. |
| T-06 | **Önskemål** | Ett issue där Leo beskriver vad han vill ändra, med ord och bilder. Claude bygger det. |

## Aktörer

| Aktör | Roll |
|---|---|
| Leo | Skriver önskemål, skickar bilder och text om käppar, godkänner förhandsvisningar. |
| Admin | Beslutar, följer boardet, sköter konton och hemligheter. Står i Leos ställe tills Leo har GitHub-konto (B-09). |
| Claude (GitHub) | Bygger önskemål från issues, öppnar PR, granskar, nattlig kravkontroll. |
| Claude (session) | Samma som ovan fast från Admins dator – större ändringar, process, felsökning. |
| Besökare | Hittar hit via Instagram, Facebook, Google eller en artikel. Oftast på mobilen. |

## Begränsningar (låsta beslut – relitigera inte utan att fråga)

| ID | Beslut | Källa |
|---|---|---|
| B-01 | **Gratis drift.** Inga löpande kostnader utöver Claude-prenumerationen och ev. domän (~100–200 kr/år). Gratisnivåer hos GitHub och Cloudflare räcker. | Admin 2026-09-25 |
| B-02 | **Statisk webbplats byggd med Astro.** Ingen databas, ingen egen server. | Admin 2026-09-25 |
| B-03 | **Cloudflare Workers med statiska filer** som webbhotell, samma konto som Eaves. Bygge och publicering med Cloudflare Workers Builds (Admin 2026-09-26) – inte GitHub Actions. | Admin 2026-09-25 |
| B-04 | **Ingen webbshop i v1.** Köparna vill träffa Leo – sidan leder till kontakt och möte, inte till kassa. | Admin 2026-09-25 |
| B-05 | **Käpparna är filer i repot** (en mapp per käpp, T-05), inget CMS. Leo skickar bilder och text, Claude lägger upp. | Admin 2026-09-25 |
| B-06 | **Prod ändras bara när Admin eller Leo väljer en version.** Allt som byggs får mergas och bli en ny version (versionssidan) utan godkännande; "publicera version N på prod" – i chatt, med knappen på versionssidan eller i ett issue – *är* godkännandet (`scripts/publicera-version.sh`, `publicera.yml`). En merge publicerar aldrig. | Admin 2026-09-26 (ersätter: ingen ändring i site/ utan Leos godkänt) |
| B-07 | **Admin äger det riskabla:** säkerhet, konton, hemligheter, domän, pengar, `.github/` och `scripts/`. Leo kan inte råka ha sönder något. | Admin 2026-09-25 |
| B-08 | **Webbplatsen är navet.** Instagram och Facebook länkar hit; ingen Facebook-app. | Admin 2026-09-25 |
| B-09 | **Konton startar hos Admin** – Claude-prenumerationen och GitHub (Admin godkänner i Leos ställe) – och flyttas till Leo när han har egna. | Admin 2026-09-25 |
| B-10 | **Konsthantverk, inte konst.** Leo kallar inte käpparna konst – "jävligt bra konsthantverk" med en viktig funktion för brukaren. Ordet konst (konstverk, konstnär) används inte på sidan. | Leo via Admin 2026-10-19 |
| B-11 | **Allt i Leo-projektet skrivs på svenska.** Kraven, processen, ändringsloggen, kommentarerna i koden, de namn vi hittar på själva, commit- och PR-texterna, svaren till Leo och svaren till Admin om Leo – allt på svenska. **Tekniktermer står på engelska** som förut (`build`, `deploy`, `hot reload`), och det som verktygen bestämmer rörs inte: kommandon, filnamn som ramverket kräver, nycklar i konfigurationsfiler och API:ernas egna namn. Raden finns för att **Eaves gick åt andra hållet** och är helt på engelska sedan 2026-10-27: de två projekten följer inte varandra, och ingen ska "harmonisera" Leo i efterhand. Det gäller **arbetet**, inte vad besökaren ser: sidan finns både på svenska och på engelska för besökare (F-63 till F-67, Leos eget önskemål), och det är oförändrat. | Admin 2026-11-07 |

## Funktionella krav

### Webbplatsen

| ID | Krav | Klart när | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| F-01 | Startsidan presenterar Leo och käpparna så att besökaren förstår direkt att det är handgjort konsthantverk som används. | Leo har godkänt startsidan i förhandsvisningen. | v1 | Klar | leo | Admin 2026-09-25 |
| F-02 | Sidan finns på en publik adress och visar den version Admin eller Leo har valt. | Vald version syns på produktionsadressen inom en minut, utan manuella steg utöver valet. | v1 | Backlog | – | Admin 2026-09-25 |
| F-03 | Längst ned på sidan finns en diskret sidfot med "© Leo" och årtalet, i samma dämpade färg som övrig text. | Sidfoten syns, är liten och lugn. Leo har godkänt förhandsvisningen. | v1 | Klar | leo | Leo (issue #11) 2026-09-25 |

### Käpparna

| ID | Krav | Klart när | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| F-10 | Galleri med alla käppar, stora bilder, lugn presentation. | Galleriet visar alla käpp-mappar (T-05); Leo har godkänt utseendet. | v1 | Klar | leo | Admin 2026-09-25 |
| F-16 | Käpparna i samlingen tonar stillsamt fram när de kommer in i bild. Ingen rörelse för den som valt minskad rörelse; webbläsare utan stöd visar allt direkt. | Framtoning syns vid scroll; med "minska rörelse" visas allt direkt. | v1 | Klar | claude | Admin (chatt, #29) 2026-09-26 |
| F-17 | Startsidan i Gillis anda: stor bild på en käpp överst, Leos hälsning, käpparna i grupper efter handtagets form med snabblänkar, och vägar vidare till beställningsverk och Om Leo. | Struktur på plats; grupperna godkända av Leo. | v1 | Pågår | – | Leo via Admin (#41) 2026-10-19 |
| F-18 | Varje käpps sida har plats för 4–5 bilder från olika håll (miniatyrer + helbild) och en materialdel: del, träslag, latinskt namn, längd, status – sedan Leos text. | Nº I med Leos text och material; flera bilder visas som miniatyrer. | v1 | Klar | claude | Leo via Admin (#41) 2026-10-19 |
| F-19 | Meny med få, tydliga sidor: Käpparna, Om Leo, Kontakt (Leo #57: Beställning av käpp nås från startsidan) – samma i huvud och fot, egen meny i mobilen. | Menyn fungerar vid 360 px utan horisontell scroll. | v1 | Klar | claude | Leo via Admin (#41) 2026-10-19 |
| F-11 | Varje käpp har en egen sida med egen adress som går att länka till från ett Instagram-inlägg. | `/kappar/<namn>` finns för varje käpp. | v1 | Klar | leo | Admin 2026-09-25 |
| F-12 | Varje käpp visar status: tillgänglig, såld, beställningsverk eller privat (inte till salu). Sålda käppar ligger kvar i galleriet. | Status syns i galleri och på käppens sida. | v1 | Backlog | – | Admin 2026-09-25 |
| F-13 | Besökaren kan fråga om en käpp eller be om ett möte. Frågan kommer som mejl till Leo. Gratis tjänst (B-01). | Ett testmeddelande från förhandsvisningen når Leos mejl. | v1 | Backlog | – | Admin 2026-09-25 |
| F-14 | Leo lägger upp en ny käpp genom att skicka bilder och text i ett issue (mall "Ny käpp"). Claude skapar käpp-mappen och en förhandsvisning. | En käpp har lagts upp från ett issue utan att Leo rört kod. | v1 | Backlog | – | Admin 2026-09-25 |
| F-15 | Tryck på käppens bild för att se den i helbild; svep åt sidan (mobil) eller använd piltangenterna (dator) för att gå till föregående eller nästa käpp. | Helbild öppnas och stängs; svep och piltangenter byter käpp; lodrät scroll byter inte. | v1 | Klar | claude | Admin (chatt, #25) 2026-09-26 |

### Berättelsen

| ID | Krav | Klart när | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| F-20 | "Om Leo" – vem han är, varför käppar, verkstaden. | Leo har godkänt texten och bilderna. | v1 | Backlog | – | Admin 2026-09-25 |
| F-21 | Beställningsverk – hur det går till från första möte till överlämning. | Leo har godkänt sidan. | v1 | Backlog | – | Admin 2026-09-25 |
| F-22 | Press – artiklar om Leo med citat och länkar. | Befintliga artiklar finns med. | v1 | Backlog | – | Admin 2026-09-25 |
| F-23 | Kända ägare som referens – bara de som sagt ja. | Varje namn på sidan har ett noterat samtycke. | v1 | Backlog | – | Admin 2026-09-25 |

### Delning

| ID | Krav | Klart när | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| F-30 | En länk som delas i Instagram, Facebook eller Messenger visar en snygg förhandsbild med titel. | Förhandsbilden syns i Facebooks delningsfelsökare för startsidan och en käppsida. | v1 | Backlog | – | Admin 2026-09-25 |
| F-31 | Sidan går att installera som app på mobilen (PWA). Låg prio – bonus, inte huvudsak. | "Lägg till på hemskärmen" ger ikon och namn. | v1 | Klar | leo | Admin 2026-09-25 |
| F-32 | Stage och prod går att skilja åt på hemskärmen: prod har mörk ikon med käpp i mässing och heter "Leo", stage har ljus ikon med röd STAGE-etikett och heter "Leo stage". Stage syns inte på Google. | Båda installerade på Leos/Admins mobil med rätt ikon och namn. | v1 | Klar | leo | Admin (chatt, #17) 2026-09-25 |

### Versioner

| ID | Krav | Klart när | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| F-40 | Leo kan se alla versioner på en egen sida, titta på var och en precis som den var, och se vilken som är på prod nu. | Versionssidan visar version 1–3 med fungerande Titta-länkar och märkningen "På prod nu". | v1 | Klar | admin | Admin (chatt, #23) 2026-09-26 |
| F-41 | Leo kan säga "publicera version N på prod" – prod visar version N direkt, utan omväg via stage och utan nytt godkännande. Inget försvinner; senare versioner kan publiceras igen. | En äldre version har publicerats på prod och sedan en nyare igen. | v1 | Pågår | – | Admin (chatt, #23) 2026-09-26 |
| F-42 | Stage fungerar som demo som andra kan granska och lämna förslag på. | Förslagsvägen för granskare utan GitHub-konto är bestämd och byggd (öppen fråga Q-08). | v1 | Backlog | – | Admin (chatt, #23) 2026-09-26 |
| F-43 | Admin eller Leo kan publicera en version på demon (stage), med en knapp på versionssidan, för att visa den för andra. Rör inte den riktiga sidan. | Version 6 publicerad på demo; versionssidan märker den "På demo nu". | v1 | Klar | claude | Admin (chatt, #35) 2026-09-30 |
| F-44 | Demon har en egen stabil adress (https://leo-demo.niklasstolpe.workers.dev) som bara visar den version Admin eller Leo har valt – den skrivs aldrig över av Claudes arbete. Varje version finns i demo-utförande (osynlig för Google, "Leo demo", egen ikon), så att publicera på demo tar sekunder. | Version 5 och 6 publicerade på demo på sekunder; en branch-push ändrar inte demon. | v1 | Klar | claude | Admin (chatt, #37) 2026-09-30 |
| F-45 | Admin och Leo loggar in med sina Google-konton på versionssidan och publicerar på demo eller den riktiga sidan därifrån. Andra kan titta men inte publicera. Gratis, utan betalkort. | Admin och Leo har loggat in och publicerat; en annan Google-adress nekas. | v1 | Pågår | – | Admin (chatt, #37) 2026-09-30 |
| F-46 | Leo kan mejla Claude: mejlet blir ett ärende, Claude svarar med vad den förstått och frågar "Ska jag börja?", bygger efter ja och mejlar en länk när den nya versionen finns. Bara Leo och Admin tas emot (äkta avsändare). Allt Leo får är vanlig svenska – inget tekniskt. | Ett testmejl har gått hela vägen: ärende, svar, bygge, version, mejl med länk. | v1 | Pågår | – | Admin (chatt, #48) 2026-10-19 |
| F-47 | Admin styr Leos användning av Claude: på/av, modell och effort, och en veckokvot (10 % av en tokenbudget per vecka). Vid 8 % får Leo ett varningsmejl, vid 10 % ett mejl om att det är slut till onsdag morgon (samma veckogräns som prenumerationen). Samma andel gäller byggtiden (GitHub Actions-minuter) per månad: varning vid 8 %, stopp vid 10 %, påfyllning den 1:a. Varje mejl visar vad som är kvar av båda. | Kvoten räknas per körning; varning och stopp provade. | v1 | Pågår | – | Admin (chatt, #48) 2026-10-19 |
| F-48 | Hälsningstexten på startsidan ("Leo Lowejko är möbelsnickaren …") är lite större – den märks, men tar inte över sidan. | Texten är ungefär 15 % större än förut på både mobil och dator; ingen horisontell scroll vid 360 px. | v1 | Pågår | – | Niklas via mejl (#51) 2026-10-19 |
| F-49 | Varje mejl Leo får från Claude slutar med hur mycket av veckans utrymme han har kvar. Claude kan också skicka ett nytt mejl till Leo (inte bara svara), t.ex. en introduktion till hur han pratar med Claude. | Ett mejl till Leo visar saldot; introduktionsmejlet har kommit fram och Leos svar på det når Claude. | v1 | Pågår | – | Admin (chatt, #48) 2026-10-19 |
| F-50 | Överst på sidan: "llcanes" uppe till vänster på alla sidor (leder till startsidan). Startsidans stora rubrik är "Leo Lowejko" med "Käppmakare" under i samma stil men mindre, sedan "Handgjorda och unika käppar i exklusiva träslag" och knappen "Se käpparna". Menyn i huvudet har lite större text än i foten (en tredjedel mindre än första versionen) på både mobil och dator. Ordet "beställningsverk" heter "beställning av käpp" överallt på sidan. På mobil är bilden överst lägre och toningen ljusare, så att mer av käppen syns. | Texterna syns som ovan; ingen horisontell scroll vid 360 px. | v1 | Pågår | – | Leo via mejl (#57) 2026-10-21 |
| F-51 | Leo blir aldrig stående utan besked. Han får mejl *innan* något rättas, och fastnar hans ändring får han ett mejl i enkla ord med förslag (vänta, "försök igen" eller ändra önskemålet); Niklas får orsaken. Händer inget på 45 min får Leo veta att det dröjer och Niklas ett mejl; efter 3 timmar ska Leo kontakta Niklas. | Varje stopp i mejlkedjan (granskning, kravgrind, bygge, Admins yta, krasch) ger ett mejl till Leo med förslag. | v1 | Pågår | – | Admin (chatt, #57) 2026-10-21 |
| F-52 | Bilderna i Galleri hamnar i ny, slumpad ordning varje gång någon öppnar startsidan. | Två besök efter varandra ger olika ordning; utan JavaScript syns bilderna i vanlig ordning; ingen horisontell scroll vid 360 px. | v1 | Pågår | – | Leo via mejl (#102) 2026-10-29 |
| F-53 | En bild som Leo bifogar i ett mejl sparas på Google Drive. | Ett riktigt mejl med en bild ger filen i Drive-mappen; testet i `scripts/inkorg-test.js` är grönt. | v1 | Pågår | – | Admin (chatt) 2026-11-04 |
| F-54 | En film som Leo bifogar i ett mejl sparas på Google Drive. | Ett riktigt mejl med en film ger filen i Drive-mappen; testet i `scripts/inkorg-test.js` är grönt. | v1 | Pågår | – | Admin (chatt) 2026-11-04 |
| F-55 | Varje fil som sparats från Leos mejl har en länk i ärendet. | Ett riktigt mejl med en fil ger en länk i ärendet som går att hämta; testet i `scripts/inkorg-test.js` är grönt. | v1 | Pågår | – | Admin (chatt) 2026-11-04 |
| F-56 | Startfilen nämner varje Google-tjänst som inkorgens logik använder, så att Google ber om behörigheten. | Testet i `scripts/inkorg-test.js` är grönt och körs av `merge-pr.sh` för varje ändring i `inkorg/`. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-57 | Nekas inkorgen en behörighet får Niklas ett mejl inom 5 minuter, även om Leo inte har skickat något. | Testet i `scripts/inkorg-test.js` är grönt. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-58 | Ett mejl som inte går att ta emot stoppar inte det som ska ut till Leo. | Testet i `scripts/inkorg-test.js` är grönt. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-59 | Ett mejl som inte gick att ta emot ligger kvar oläst och tas om hand när felet är rättat. | Testet i `scripts/inkorg-test.js` är grönt. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-60 | Claude kan öppna varje bild som Leo har mejlat. | Claude beskriver bilden i sitt svar på ett riktigt mejl, utan att ha fått nekat. | v1 | Pågår | – | Admin (chatt) 2026-11-04 |
| F-61 | Varje mejl från Leo besvaras, även när flera kommer på en gång. | Efter flera mejl i rad nämner Claudes svar vad som stod i vart och ett av dem. | v1 | Pågår | – | Admin (chatt) 2026-11-04 |
| F-62 | Under presentationen på "Om Leo" visas bilder på verkstaden och huset som Leo beskriver. | Nio bilder syns under texten, med bildbeskrivning; en kolumn vid 360 px utan horisontell scroll. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-63 | I menyn finns en knapp "English" som öppnar sidan på engelska. | Knappen syns i huvudet och i mobilmenyn på varje sida (i foten är den bytt mot Kontakt) och leder till samma sida under `/en/`. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-64 | Startsidan, Om Leo, Kontakt och Kontakt och beställning av käpp finns på engelska. | `/en/`, `/en/om/`, `/en/kontakt/` och `/en/bestallning/` visar all text på engelska, även menyn, knappar och bildbeskrivningar. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-65 | Varje käpps sida finns på engelska, med Leos text översatt så nära som möjligt. | `/en/kappar/<nr>/` visar översatt text, material, status och bildbeskrivningar för alla käppar; saknas en översättning visas den svenska texten. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-66 | På den engelska sidan finns en knapp "Svenska" som går tillbaka till samma sida på svenska. | Knappen syns på alla engelska sidor och leder till motsvarande svenska sida. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-67 | Sökmotorer vet att de svenska och engelska sidorna hör ihop. | Varje sida pekar ut sin motsvarighet på andra språket; sitemap.xml listar alla sidor på båda språken. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-04 |
| F-68 | När Claudes gräns är nådd får Leo ett besked som säger just det. | Testet: en körning som stoppas av gränsen ger beskedet om gränsen, inte det vanliga. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-69 | Beskedet om gränsen säger när Leo kan försöka igen. | Testet: beskedet säger "inom några timmar" och lovar inget nytt försök direkt. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-70 | Orsaken till att Claude stoppades syns i körningens logg. | Testet: felet från Claude skrivs ut i loggen. | v1 | Klar | claude | Admin (chatt) 2026-11-04 |
| F-71 | Två bilder – många käppar på en vägg och ett käppställ – visas i Galleriet utan käppnummer. | Båda syns i Galleriet på svenska och engelska startsidan, med bildbeskrivning, och räknas med i gruppens antal; ingen horisontell scroll vid 360 px. | v1 | Pågår | – | Leo via mejl (#112) 2026-11-05 |
| F-77 | Varje bild i Galleriet som saknar käppnummer (väggen med käppar, käppstället) har en egen sida, som man kommer till genom att trycka på bilden i Galleriet. | Tryck på bilden i Galleriet öppnar `/galleri/<namn>/` (och `/en/galleri/<namn>/`) med bilden stor, rubrik och bildbeskrivning, och en länk tillbaka till Galleriet; sidorna finns i sitemap. | v1 | Pågår | – | Leo via mejl (#132) 2026-11-12 |
| F-78 | Den stående bilden på käppstället visas hel och mitt i sin lilla ruta i Galleriet, så att käppstället syns. | I Galleriet syns hela käppstället mitt i rutan, på svenska och engelska startsidan. | v1 | Pågår | – | Leo via mejl (#132) 2026-11-12 |
| F-79 | Versionssidan byggs först när en ny version finns i GitHubs lista över versioner. | Testet: saknas versionen väntar bygget, och kommer den aldrig stoppas bygget med ett fel. | v1 | Klar | claude | Admin (chatt) 2026-11-15 |
| F-80 | Leo får mejlet om en ny version först när den syns på versionssidan. | Testet: syns den inte får Leo ett besked utan länk. | v1 | Klar | claude | Admin (chatt) 2026-11-15 |
| F-81 | Länken i Klart-mejlet till Leo fungerar. | Testet: en länk som inte svarar mejlas inte. | v1 | Klar | claude | Admin (chatt) 2026-11-15 |
| F-82 | Niklas får ett mejl när en ny version inte syns eller länken inte fungerar. | Testet: då skapas ett mejl till Niklas. | v1 | Klar | claude | Admin (chatt) 2026-11-15 |
| F-83 | En käpp som är ny har ett tydligt märke "Ny" nere i vänstra hörnet av sin bild på startsidan (svenska: "Ny", engelska: "New"), och ligger överst i sin grupp. Märket sitter kvar tills Leo säger till att det ska bort. | Käpp 50, 51 och 52 visar märket nere till vänster på bilden, dubbelt så stort som första versionen, och ligger först i small/medium (nyaste först) på svenska och engelska startsidan; andra käppar har inget märke; ingen horisontell scroll vid 360 px. | v1 | Klar | bygg | Leo via mejl (#138) 2026-11-22 |
| F-84 | En ändring från Leos mejl blir en version även när Claudes gren heter kappa/… eller site/…. | Testet: grenarna claude/issue-…, kappa/… och site/… räknas, processens egna inte. | v1 | Klar | claude | Admin (chatt) 2026-11-22 |
| F-85 | Pushar Claude en gren för Leos mejl utan att öppna en PR, öppnar processen den även när grenen heter kappa/… eller site/…. | Testet: claude.yml letar efter alla tre slagen av grenar. | v1 | Klar | claude | Admin (chatt) 2026-11-22 |
| F-86 | Inkorgen slutar inte skicka svar till Leo i ett ärende där det har skrivits något de senaste 7 dagarna, även om ärendet stängdes tidigare. | Testet i `scripts/inkorg-test.js`: ett ärende som stängdes för 7 dagar sedan men fick en kommentar nyss bevakas och kommentaren skickas; ett ärende som varit tyst i 7 dagar slutar bevakas. | v1 | Klar | claude | Admin (chatt) 2026-11-24 |
| F-87 | Under bilderna på "Om Leo" står rubriken "Käppmakaren på SVT" (engelska: "The cane maker on SVT") och under den en länk till SVT:s inslag om Leo. | Rubriken och länken syns under bilderna på `/om/` och `/en/om/`; länken går till svt.se-sidan om Leo; ingen horisontell scroll vid 360 px. | v1 | Klar | claude | Leo via mejl (#145) 2026-12-02 |
| F-88 | Bilden på en käpps startsida kan vara en annan än den första på käppens egen sida. | Käpp 52 visar närbilden på startsidan, medan käppens egen sida har bilden med skaftet först och närbilden som nummer två; svenska och engelska. | v1 | Klar | claude | Leo via mejl (#145) 2026-12-09 |
| F-89 | Priset i käpptexten på en käpps egen sida står i dubbelt så stor stil som texten runt omkring. | Raden "Pris: …" (engelska "Price: …") är dubbelt så stor på alla käppar som har ett pris, svenska och engelska; ingen horisontell scroll vid 360 px. | v1 | Klar | claude | Leo via mejl (#145) 2026-12-13 |
| F-90 | Antalet över samlingen på startsidan räknar bara käpparna utanför Galleriet (nu "30 käppar"), och Galleriet visar inget antal – varken käppar eller bilder. | Startsidan visar "30 käppar" (engelska "30 canes"); länken till Galleriet har ingen siffra; ingen horisontell scroll vid 360 px. | v1 | Klar | claude | Leo via mejl (#145) 2026-12-16 |
| F-72 | Tiden när Claudes gräns släpper läses ur felet. | Testet: "resets 9pm (UTC)" och andra former ger rätt tid. | v1 | Klar | claude | Admin (chatt) 2026-11-07 |
| F-73 | När gränsen har släppt försöker processen igen själv. | Testet: en planerad tid som har passerat ger ett nytt försök, en som inte har passerat ger inget. | v1 | Klar | claude | Admin (chatt) 2026-11-07 |
| F-74 | Beskedet om gränsen säger vilken tid det nya försöket görs. | Testet: beskedet säger klockslaget i svensk tid. | v1 | Klar | claude | Admin (chatt) 2026-11-07 |
| F-75 | Vakten larmar inte innan det nya försöket har gjorts. | Testet: inget larm medan försöket är planerat, larm när det har gått för lång tid efter. | v1 | Klar | claude | Admin (chatt) 2026-11-07 |
| F-76 | Har Claude redan svarat görs inget planerat nytt försök. | Testet: när Claude har svarat tas det planerade försöket bort. | v1 | Klar | claude | Admin (chatt) 2026-11-07 |

## Icke-funktionella krav

| ID | Krav | Mått | Prio | Status | Verif. | Källa |
|---|---|---|---|---|---|---|
| NF-01 | Snabb på mobilen. | Lighthouse Performance ≥ 90 (mobil) på startsidan och en käppsida. | v1 | Backlog | – | Admin 2026-09-25 |
| NF-02 | Tillgänglig. | Lighthouse Accessibility ≥ 90; alla käppbilder har alt-text. | v1 | Backlog | – | Admin 2026-09-25 |
| NF-03 | Bilderna optimeras automatiskt – Leo kan skicka stora originalbilder. | Bilder i käpp-mappar byggs till moderna format och flera storlekar; ingen bild > 400 kB till besökaren. | v1 | Klar | bygg | Admin 2026-09-25 |
| NF-04 | Hittas på Google. | Lighthouse SEO ≥ 90; sitemap finns. | v1 | Pågår | – | Admin 2026-09-25 |
| NF-05 | Varje ändring får en förhandsvisning (T-03) på stage – samma adress varje gång, så att Leo kan spara den i mobilen. | Stage visar ändringen inom 5 minuter efter push (Cloudflare-checken `Workers Builds: leo` grön). | v1 | Backlog | – | Admin 2026-09-25 |
| NF-06 | Fungerar på mobil. | Ingen horisontell scroll vid 360 px bredd. | v1 | Pågår | – | Admin 2026-09-25 |

## Ej inom scope

- Webbshop, kassa, betalning (B-04). Kan bli aktuellt för t.ex. förskott – då nytt beslut av Admin.
- Facebook-app (B-08).
- Inloggning för besökare, konton, kommentarer.
- Automatisk publicering till Instagram/Facebook.

## Antaganden & beroenden

| ID | Antagande |
|---|---|
| A-01 | Claude GitHub App kan läsa bilder som Leo bifogar i issues och spara dem i repot. Verifieras i första "Ny käpp"-issuet. |
| A-02 | Cloudflares gratisnivå för Workers räcker (100 000 anrop/dag). |

## Öppna frågor

| ID | Fråga |
|---|---|
| Q-01 | Har Leo Instagram och/eller Facebook i dag? Vilka konton? |
| Q-02 | Domän – finns ett namn Leo redan använder? |
| Q-03 | Vilken gratis formulärtjänst för F-13 (t.ex. Web3Forms, Formspree)? |
| Q-04 | Vad heter varumärket – "Leo", fullt namn, eller något annat? |
| Q-05 | Har Jan Guillou sagt ja till att visas på sidan (bilderna 02–04 i albumet)? Krävs för F-23. |
| Q-06 | Vem är personen i verkstaden (bild 15 i albumet), och får bilden visas? |
| Q-08 | Hur lämnar granskare av demon förslag – mejl till Admin, mejl till Leo, formulär eller GitHub? (F-42) |
| Q-09 | Pris på käpparna – på startsidan, efter informationstexten eller inte alls? (Leo funderar) |
| Q-10 | Leos mejladress och telefonnummer för kontaktsidan, och vilken formulärtjänst (F-13, Q-03). |
| Q-07 | Namn, år, material och status för käpparna Nº I–XXIII – vill Leo fylla i dem? |
