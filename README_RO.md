# ⚔️ Metin2 Playerbots

[Polski](README.md) | [English](README_EN.md) | [Deutsch](README_DE.md) | [Français](README_FR.md) | [Español](README_ES.md) | [Italiano](README_IT.md) | [Português](README_PT.md) | **Română** | [Türkçe](README_TR.md) | [Magyar](README_HU.md) | [Čeština](README_CS.md) | [Nederlands](README_NL.md) | [Dansk](README_DA.md) | [Русский](README_RU.md) | [Ελληνικά](README_EL.md) | [العربية](README_AR.md) | [한국어](README_KO.md)

[![Site](https://img.shields.io/badge/Site-mt2sp.com-2EA44F?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://mt2sp.com)
[![Discord](https://img.shields.io/badge/Discord-Intră_în_comunitate-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/DyCxXdZtnV)
[![BuyCoffee](https://img.shields.io/badge/BuyCoffee-Oferă_o_cafea-FF813F?style=for-the-badge&logo=coffeescript&logoColor=white)](https://buycoffee.to/metin2-playerbots)
[![PayPal](https://img.shields.io/badge/PayPal-Doneaz%C4%83-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/tieruyt)
[![Patreon](https://img.shields.io/badge/Patreon-Devino_patron-FF424D?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/cw/metin2playerbots)
[![Licență](https://img.shields.io/badge/Licen%C8%9B%C4%83-CC_BY--NC--ND_4.0-EF9421?style=for-the-badge&logo=creativecommons&logoColor=white)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.ro)

> Acest fișier este o traducere a [README.md](README.md). Dacă între ele există diferențe, este valabilă versiunea poloneză.

O lume locală Metin2 singleplayer în care personaje autonome (Playerbots) aleargă pe hărți și chiar joacă: cresc în nivel, luptă singure și în grupuri, fac comerț între ele, își îmbunătățesc echipamentul, vânează pietre Metin și boși, întemeiază bresle și își salvează progresul în baza de date a serverului.

Boții nu sunt programe externe. Sunt personaje cu drepturi depline, conduse de o inteligență artificială din interiorul motorului serverului, așa că jucătorul le vede mișcarea, lupta, abilitățile și echipamentul la fel ca personajele altor jucători.

> [!IMPORTANT]
> **Începând cu versiunea 2.2.17, codul sursă al proiectului nu mai este publicat în acest depozit.** Aici găsești versiunile (releases) cu pachetele de actualizare, lista modificărilor ([CHANGELOG.md](CHANGELOG.md)) și fișierele folosite de launcher și de panouri. Versiunile până la 2.2.16 inclusiv au fost publicate sub licența MIT, iar istoricul lor rămâne în depozit. Versiunile mai noi sunt puse la dispoziție sub licența [CC BY-NC-ND 4.0](LICENSE).

## 📥 Cum se joacă

Numele butoanelor sunt scrise mai jos așa cum apar în launcher (în poloneză), iar sensul lor în română este în paranteză.

1. Descarcă **pachetul complet** (server și client într-o singură arhivă) de pe serverul de Discord al proiectului: [discord.gg/DyCxXdZtnV](https://discord.gg/DyCxXdZtnV).
2. Instalează Docker Desktop și așteaptă până când afișează „Engine running”. Începând cu versiunea 2.2.175, serverul merge și fără Docker: poți sări peste acest pas și, înainte de instalare, alege în launcher **Setari -> CUM RULEAZA SERVERUL -> Fara Docker**. Este alegerea recomandată pentru jucătorii noi pe Windows 10/11 pe 64 de biți; acolo lipsește încă doar previzualizarea pentru vizitatori.
3. Dezarhivează pachetul într-un folder obișnuit, de exemplu `C:\Jocuri\Metin2 Singleplayer` (nu pe Desktop și nici în Documentele sincronizate cu OneDrive), și pornește `Serwer\Metin2-Launcher-GUI.bat`.
4. Când launcherul propune o actualizare, alege **Aktualizuj wszystko** (Actualizează tot): pachetul complet este mai vechi decât cea mai nouă versiune.
5. Apasă **1. ZAINSTALUJ / PRZYGOTUJ** (Instalează / Pregătește), apoi **2. GRAJ** (Joacă). Prima pornire asamblează serverul în Docker din fișiere gata făcute și durează câteva minute, următoarele durează o clipă.

> [!NOTE]
> **Începând cu versiunea 2.2.39, serverul este în versiunea protejată.** Vine ca fișiere de server gata făcute, fără cod sursă și fără compilare pe calculatorul tău, așa că instalarea și actualizările durează mai puțin. O instalare mai veche, obișnuită, trece singură la versiunea protejată la următoarea actualizare (launcherul spune asta în jurnalul său, cu o numărătoare inversă de 10 secunde), iar lumea, personajele și setările rămân. Fișierele jocului pe care le poți edita (drop-uri, questuri, hărți) se află acum în `Serwer\linux-port\docker\game\share\locale\poland\`, iar actualizările nu le suprascriu. Excepția este Cufărul Lumina Lunii: salvează-l pe al tău în `Serwer\linux-port\docker\game\special_item_group.moonlight.custom.txt` (copiază `share-add\special_item_group.moonlight.txt` din acel folder și păstrează linia `Vnum 50011`).

Despre o versiune nouă a serverului sau a clientului launcherul te întreabă singur la pornire. O poți verifica și cu butonul **SPRAWDZ AKTUALIZACJE** (Caută actualizări). Pachetele se descarcă din [versiunile din acest depozit](https://github.com/TieruYT/metin2-playerbots/releases). Un server pe Linux îl actualizezi cu comanda `sh linux-port/tools/update.sh` în folderul serverului, iar un server pe VPS îl poți crea și actualiza din launcher (**SERWER NA VPS** — server pe VPS). Și pe VPS serverul se asamblează din fișiere gata făcute, fără compilare.

O eroare? Butonul **ZGŁOŚ BŁĄD** (Raportează o eroare) din launcher ne trimite descrierea ta împreună cu jurnalele direct nouă. Ideile și propunerile le trimiți pe Discord, în canalul de propuneri.

Cerințele, instrucțiunile pas cu pas și răspunsurile la întrebările frecvente se găsesc pe [mt2sp.com](https://mt2sp.com) și în canalele de ajutor de pe Discord.

## 💬 Comunitatea și sprijinul pentru proiect

- **[Site-ul proiectului — mt2sp.com](https://mt2sp.com)**: descrierea proiectului, instrucțiunile de instalare și FAQ, în treisprezece limbi.
- **[Serverul de Discord](https://discord.gg/DyCxXdZtnV)**: pachetul complet de descărcat, ajutor, raportarea erorilor, idei și informații despre versiunile noi.
- **[Sprijin pe buycoffee.to](https://buycoffee.to/metin2-playerbots)**: donațiile voluntare ajută la acoperirea costurilor uneltelor, ale serverului de test și ale modelelor AI folosite la dezvoltarea proiectului.
- **[Sprijin prin PayPal](https://paypal.me/tieruyt)**: o a doua modalitate de a dona, care funcționează și din afara Poloniei.
- **[Sprijin pe Patreon](https://www.patreon.com/cw/metin2playerbots)**: o a treia modalitate de a sprijini proiectul, inclusiv lunar.

<a href="https://buycoffee.to/metin2-playerbots" target="_blank"><img src="https://buycoffee.to/btn/buycoffeeto-btn-primary.svg" style="height: 42px;" alt="Oferă o cafea pe buycoffee.to"></a>

Orice formă de sprijin ajută la crearea unei lumi Metin2 tot mai vii: teste, raportări de erori, idei și donații.

---

## 🌟 Ce pot face boții

- ⚔️ **Luptă ca jucătorii**: toate clasele și căile (Războinic, Sura, Ninja, Șaman), combo-uri, rotații de abilități, buffuri, arcași cu săgeți și pietre Metin sparte de pe calul de luptă. Boții se și antrenează în dueluri între ei în satele regatului lor.
- 🗺️ **Trei regate și întreaga lume**: Shinsoo, Chunjo și Jinno cu satele lor, Valea Orcilor, Deșertul Yongbi, Muntele Sohan, Templul Hwang, Ținutul Focului (Doyyumhwan), pădurile, Temnițele Maimuțelor și ale Păianjenilor, precum și Grotele Exilului. Boții își aleg harta și locul după nivel, iar traseele le calculează pe grila reală de coliziuni a hărții.
- 🧠 **Personalități**: sistemul de personalități al lui Iwakura, cu stări de spirit. Boții sunt uneori Grinderi, Cuceritori, Jucători de noroc, Perfecționiști, Negustori, însoțitori, mercenari sau dropperi de pietre Metin, iar câteodată apare o personalitate rară.
- 🛡️ **Bresle, războaie și raiduri**: boții întemeiază bresle după putere, poartă războaie de breaslă pe runde pe harta breslei (și cu breslele jucătorilor), pornesc cu toată breasla spre Turnul Demonilor, înving împreună boșii lumii și coboară în Catacomba Diavolului după Azrael.
- 🎉 **Evenimente**: Piratul Tanaka, ploaia de Metine a lui Zuo, Cuferele Hexagonale din pietrele Metin și evenimentul de Halloween „Noaptea Lunii Palide”, toate pornite din panou. Boții pornesc singuri acolo la luptă.
- 🏰 **Temnițe și suplimente**: Temnița Ciumei (nivelurile 45-120) și Forja Vânătorului cu arme pentru nivelul 50, ambele dezactivate implicit și pornite din panou, Beran-Setaou și Câmpul Șerpilor (de la nivelul 50) cu povestea, misiunile zilnice și calul de asalt.
- 🏪 **Piața boților**: magazine offline adevărate la tarabele din sate, prețuri din lista de prețuri a lui Iwakura, cu inflație, corectate după cerere, și boți care cumpără de la tarabele tuturor regatelor. **Dom Towarowy** (magazin universal, în clientul românesc „Talcioc”) arată într-o singură fereastră ofertele tuturor magazinelor, îți sugerează un preț când pui un obiect la vânzare („Auto cena” — preț automat) și are o listă de dorințe care te anunță când cineva pune la vânzare obiectul pe care îl cauți. **ItemShop**-ul, în care plătești cu Monede Dragon ce cad din pietrele Metin și din boși, are și Roata Norocului și licitații fulger.
- 🔨 **Dezvoltarea personajului**: Fierarul cu „Îmbunătățește până la +N” și materiale luate din depozitul colecționarului, pergamentele, bonusuri, pietre spirituale, Alchimia Pietrelor Dragonului, cărți de abilitate, Combo până la 30 de puncte, Pietre de suflet, misiunile Biologului, questuri, calul până la calul de luptă, pescuitul, mineritul și culesul plantelor.
- 💬 **Conversații**: boții răspund la șoapte, fac comerț prin chat („Kupię…” — cumpăr, „Sprzedam…” — vând), Șamanul îți spune ce dau buffurile lui, iar un bot chemat vine la tine. Boții scriu în limba cititorului, în fiecare dintre cele treisprezece limbi ale jocului, iar acolo unde încă lipsește o traducere, în engleză.
- 🤝 **Towarzysz (Tovarăș)**: partenerul tău permanent din grup. Luptă lângă tine, îți dă buffuri, face comerț cu tine, iar echipamentul și abilitățile lui le setezi singur. Are propriul depozit și propria Alchimie, pescuiește, se alătură unui grup condus de un prieten („Grupa” — Grup) și poate conduce el însuși un grup. Când nu ești acolo, joacă singur („Gra beze mnie” — Joacă fără mine): citește cărți, cumpără din piață, îmbunătățește la Fierar, face misiunile Biologului și questuri, iar când te întorci îți povestește ce a făcut. Îl poți juca și ca pe un personaj obișnuit.
- 🎯 **Auto Łowy (Vânătoare automată)**: vânătoare automată pentru jucător, cu filtru de ridicare a obiectelor și mod de pescuit. În setările lumii alegi dacă este pentru oricine sau după cumpărare în ItemShop.
- 🖥️ **Clientul jocului**: treisprezece limbi (poloneză, engleză, germană, franceză, spaniolă, italiană, portugheză, română, turcă, cehă, maghiară, neerlandeză și daneză), un Wiki în joc cu drop-uri, cufere și ghiduri, fereastra Comunitate, o fereastră de questuri în stil GF și marcaje [AUTO]/[AFK] deasupra jucătorilor.
- 🎛️ **Panouri și launcher**: două panouri web cu harta lumii în timp real, clasamente, echipamentul boților, glisoare pentru comportamentul AI, evenimente programate, timpii de respawn ai boșilor și un editor al bazei de date; launcher cu actualizări, copie de siguranță a lumii, nivel de dificultate, canale suplimentare, COOP (joc cu prietenii în lumea ta, gratuit) și server pe VPS.
- 💾 **Lume persistentă**: fiecare bot are propriul cont și propriul personaj în baza de date MariaDB, așa că nivelul, obiectele și yang-ul rămân după o repornire.

## 🆕 Adăugate recent (versiunile 2.2.147–2.2.164)

- **Câmpul Șerpilor** a fost reconstruit: o hartă cu ziduri și porți, povestea, rangurile și misiunile zilnice ale Colților Verzi, monștri noi în deșert și boși noi, iar boții joacă acolo alături de jucători.
- **Arcașul călare** trage din mers, lovește mai mulți monștri deodată și îi împinge înapoi.
- **Boții** termină questurile, vânează în grup, merg împreună în Temnițele Maimuțelor mai grele și ajung la boși pe jos, ca un jucător, iar un server cu mulți boți consumă mai puțin procesor.
- **Piața boților** scoate la vânzare cam cât se vinde cu adevărat, iar **Towarzysz** vinde obiectele pe care i le marchezi și îmbunătățește la Fierarul din Turnul Demonilor.
- În **panou** poți crea boți proprii, reseta boții fără să-ți pierzi personajele, schimba drop-urile și pescuitul și stabili nivelul necesar pentru intrarea pe fiecare hartă.
- **Limbi noi ale jocului**: cehă, maghiară, neerlandeză și daneză.
- Lista completă a modificărilor se află în [CHANGELOG.md](CHANGELOG.md).

## ⌨️ Scurtături în joc

| Tastă | Acțiune |
|---|---|
| `P` | fereastra Towarzysz (Tovarăș) |
| `K` | Vânătoare automată |
| `H` | ajutor cu lista tastelor și a comenzilor |
| `X` | fereastra canalelor (`X` + `1`–`4` te mută direct pe CH1–CH4) |
| `` ` `` (tildă) | ridică toate obiectele din apropiere |
| `F5` | căutarea obiectelor în magazinele offline |
| `F9` | panoul GM (doar personajele GM) |
| `F1`–`F3` | pe ecranul de autentificare: contul salvat de pe pagina vizibilă (15 conturi pe 5 pagini) |

## 🎮 Comenzi în joc (GM)

| Comandă | Permisiuni | Descriere | Exemplu |
|---|---|---|---|
| `/bot_spawn <id> <regat: 1-3>` | Administrator | Aduce în joc botul cu ID-ul dat (`1` = Shinsoo, `2` = Chunjo, `3` = Jinno). | `/bot_spawn 4 2` |
| `/bot_despawn <id>` | Administrator | Deconectează botul din lume. | `/bot_despawn 4` |
| `/bot_spawn_many <start_id> <număr> <regat>` | Administrator | Aduce în joc un grup de boți. | `/bot_spawn_many 4 350 2` |
| `/bot_despawn_many <start_id> <număr>` | Administrator | Deconectează un grup de boți. | `/bot_despawn_many 4 350` |
| `/bot_rank` | Toți | Arată în chat clasamentul nivelurilor boților activi. | `/bot_rank` |

## 🗄️ Accesul la baza de date (Navicat, HeidiSQL, DBeaver)

Baza de date a serverului este MariaDB într-un container, accesibilă **doar pe acest calculator**
(`127.0.0.1`, portul `3306` sau altul, dacă în `.env` este setat `M2_DB_PUBLISH_PORT`).
Conexiune nouă în clientul de baze de date: tip MySQL/MariaDB, host `127.0.0.1`, port `3306`.

| Cont | Pentru ce | Parolă |
|---|---|---|
| `root` | tot | `M2_DB_ROOT_PASSWORD` în fișierul `linux-port\docker\.env` din folderul serverului |
| `metin2` | doar bazele de date ale jocului (`account`, `player`, `log`, `common`, `hotbackup`) | `M2_DB_PASSWORD` în același fișier |

Cel mai repede: butonul **DANE DO BAZY (NAVICAT)** (Date de acces la baza de date) din launcher arată hostul,
portul și ambele parole în câmpuri de copiat. Parolele sunt generate aleatoriu la prima
pornire și nu există nicio parolă „implicită”. Nu le lipi pe Discord.

Dacă clientul de baze de date răspunde `1045 - Access denied for user 'root'@'172.18.0.1'`,
baza de date a fost creată cu o altă parolă decât cea care se află acum în `.env`.
Apasă **NAPRAW DOSTEP DO BAZY** (Repară accesul la baza de date): launcherul oprește serverul și setează conturile
`metin2` și `root` la parolele din `.env`, iar personajele, obiectele și boții rămân
neatinse. Apoi apasă GRAJ (Joacă) și autentifică-te din nou.

## 📜 Licență

Începând cu versiunea 2.2.55, proiectul este sub licența **[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.ro)** (Atribuire - Necomercial - Fără lucrări derivate):

- **este permis** să joci, să rulezi un server pentru tine și prietenii tăi și să distribui pachetele oficiale nemodificate, cu menționarea autorului și un link către proiect;
- **nu este permis** să distribui modificări sau distribuții separate; suplimentele (add-on-urile) pentru proiect pot fi create și împărtășite pe Discordul proiectului;
- **nu este permis** să câștigi bani din el: să-l vinzi, să ceri taxe pentru accesul la server sau să vinzi obiecte în joc. Donațiile voluntare pentru întreținerea serverului, dacă nu oferă avantaje în joc, precum și înregistrarea și transmiterea în direct (stream) a jocului sunt în regulă.

Versiunile până la 2.2.16 inclusiv sunt sub licența MIT ([LICENSE-MIT.txt](LICENSE-MIT.txt)), iar versiunile de la 2.2.17 la 2.2.54 sub CC BY-NC-SA 4.0. Metin2 aparține Ymir Interactive și Webzen, iar pachetele de fișiere de server aparțin autorilor lor. Detaliile se află în fișierele [LICENSE](LICENSE) și [NOTICE.md](NOTICE.md).

**Fișierele Metin2 din pachete.** Pachetele proiectului (pachetul complet și actualizările clientului și ale serverului) conțin și fișiere care nu sunt munca autorilor proiectului: clientul și datele jocului Metin2, care aparțin Ymir Interactive și Webzen, precum și fișierele pachetelor de fișiere de server (r40250 de TMP4, mt2009 de Martysama). Licența proiectului nu le acoperă și nu oferă niciun drept asupra lor. Permisiunea de a distribui pachetele nemodificate se referă doar la munca autorilor proiectului.

### Cereri de eliminare

Dacă ești deținătorul unor drepturi (Ymir Interactive, Webzen, Gameforge, autorul unui pachet de fișiere de server sau oricine altcineva) și vrei ca ceva de aici să fie eliminat, [deschide un issue](https://github.com/TieruYT/metin2-playerbots/issues) în acest repository sau scrie pe [Discordul proiectului](https://discord.gg/DyCxXdZtnV). Este suficient să indici fișierele sau versiunile. Le vom elimina imediat, fără discuții și fără să fie nevoie de o notificare DMCA formală, deși și aceasta este, desigur, posibilă.

## 🤝 Mulțumiri

- **AzzlackSyndicate**: autorul bazei originale a portului pentru Linux, al instalatoarelor și al panoului pe care s-a construit proiectul (licența MIT, vezi [NOTICE.md](NOTICE.md)).
- **Iwakura**: sistemul de personalități al boților, lista de prețuri, nivelurile (tier-urile) obiectelor, numele magazinelor și ale breslelor, numele boților și Community Patch-urile.
- **seban latino**: Metin2 Singleplayer Panel, al doilea panou din instalare, cu hartă în timp real, profiluri, clasamente și economie.
- **ĹŌŞƬĒĶ**: ecranul de autentificare și Discord Rich Presence, pachetul de limbă, conversațiile cu boții prin șoapte, rândul cu personalitatea de deasupra botului și discul Roții Norocului.
- **Colide**: fereastra Vânătorii automate, fereastra Comunitate, depozitul, planul offline și pescuitul tovarășului, precum și grafica marcajelor [AUTO]/[AFK].
- **OskarPWA**: fereastra depozitului botului, iconițele abilităților și prima versiune a panoului GM de sub F9.
- **Tyrion**: căutarea unui anumit obiect în magazinele offline, evenimentul de Halloween și traducerile în germană, franceză, portugheză și română.
- **Uxìĕ [DSO]**: Dom Towarowy, Mantia Curajului, care atrage monștrii de pe tot ecranul, și panoul lateral al inventarului.
- **Gibon**: previzualizarea conținutului cuferelor și a drop-ului monștrilor.
- **Kiciamol**: viața țintei pe bară (inclusiv a unui jucător în luptă), panoul GM de sub F9, Wiki-ul din joc cu ghiduri, Roata Norocului, Cuferele Hexagonale, Combo până la 30 de puncte și Câmpul Șerpilor.
- **NerrVoVy**: Temnița Ciumei, Forja Vânătorului, fereastra de questuri în stil GF, licitațiile fulger din ItemShop, previzualizarea bonusurilor țintei și steagurile regatelor în chat.
- **owsap**: modelul pentru ascunderea costumelor și marcajele lui din fereastra costumelor; **holdt15**: ideea de a ascunde eșarfa.
- **Said (saido_0)**: traducerea în turcă și Calea Herboristului.
- **blasty**: comutatorul de bonusuri.
- **Piciu713**: șansa de îmbunătățire în fereastra Fierarului.
- **Kenny, Pabloo, Mur4s**: corecturi la ridicarea obiectelor în grup, la sarcinile boților din grupul unui jucător, la questul urșilor și la Inelul Teleportare.
- [DadsMmoLab/dads-mmo-lab](https://github.com/DadsMmoLab/dads-mmo-lab): inspirație pentru cercetarea agenților autonomi în jocurile MMO.
- Comunitatea de pe Discord: testele, raportările de erori și ideile din care s-a născut cea mai mare parte a acestui proiect.
