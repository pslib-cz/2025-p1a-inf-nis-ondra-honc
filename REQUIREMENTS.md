# Katalog požadavků – ISŠT (Informační Systém Školní Techniky)

## 1. Účel systému a rozsah
ISŠT je webový informační systém určený pro školy, který centralizuje správu techniky půjčované studentům i učitelům. Podporuje rezervace, schvalování žádostí, výdej a vracení položek, evidenci závad a servisních zásahů a statistiky využití inventáře. Cílem je odstranit papírovou evidenci, zvýšit dohledatelnost odpovědnosti a zefektivnit provoz školní půjčovny.

### 1.1 In-scope 
- evidence inventárních položek
- rezervace / žádosti o půjčení
- schvalování rezervací správcem skladu
- výdej a vracení
- evidence závad a servisních zásahů
- přehledy a statistiky
- přihlášení přes školní účet (Microsoft 365)

### 1.2 Out-of-scope 
- účetnictví a platby (žádné peněžní transakce v systému)
- nákupní procesy a objednávky
- MDM správa zařízení (Intune/Jamf apod.)
- více skladů / poboček (pouze 1 centrální sklad)

---

## 2. Role a oprávnění (R)

### 2.1 Role
- **R-01 Student** – žádosti o rezervaci, přehled vlastních rezervací/půjček, hlášení závad.
- **R-02 Učitel** – totéž co student (případně častější půjčky, viz pravidla).
- **R-03 Správce skladu** – schvaluje žádosti, provádí výdej/vracení, spravuje inventář, řeší servis.
- **R-04 Administrátor systému** – správa uživatelů/rolí, konfigurace, audit, exporty.
- **R-05 Vedení školy (read-only)** – přístup k přehledům a statistikám.

### 2.2 Zásady přístupu
- Uživatel (Student/Učitel) vidí pouze vlastní rezervace, půjčky a své závady.
- Správce skladu a administrátor vidí provozní data napříč systémem.
- Vedení školy má pouze čtecí přístup.

---

## 3. Funkční požadavky (FR)

### A) Autentizace, uživatelé, profil
**FR-01 Přihlášení přes školní účet (SSO)**  
Systém musí umožnit přihlášení pomocí školního účtu (Microsoft 365).

**FR-02 Automatické založení profilu při prvním přihlášení**  
Při prvním přihlášení systém vytvoří uživatelský profil (jméno, e-mail, role dle pravidel školy).

**FR-03 Správa rolí**  
Administrátor musí umět uživatelům přiřazovat role (Student/Učitel/Správce skladu/Admin/Vedení).

**FR-04 Přehled uživatelského profilu**  
Uživatel musí vidět své rezervace, půjčky, historii a případné „škodní záznamy“ (viz FR-73).

---

### B) Inventář (konkrétní kusy)
**FR-10 Evidence inventární položky (kus)**  
Správce skladu/Admin musí umět vytvořit a upravit inventární položku (inventární číslo, název, typ, popis, sériové číslo, poznámky).

**FR-11 Stav položky**  
Systém musí evidovat stav: `dostupná / rezervovaná / půjčená / v servisu / vyřazená`.

**FR-12 Historie položky**  
Systém musí zobrazit historii položky: rezervace, půjčky, závady, servisní zásahy.

**FR-13 Vyřazení položky**  
Správce skladu/Admin musí umět položku vyřadit (aby nešla půjčovat), včetně důvodu vyřazení.

**FR-14 QR/štítek (volitelné)**  
Systém může vygenerovat identifikátor pro štítek (např. QR), aby šla položka rychle dohledat.

---

### C) Rezervace / žádosti o půjčení
**FR-20 Vytvoření žádosti o rezervaci**  
Student/Učitel musí umět vytvořit žádost: vybrat konkrétní položku, termín od–do, účel a poznámku.

**FR-21 Kontrola kolizí termínů**  
Systém musí zabránit vytvoření/ schválení rezervace, pokud je položka v daném čase už rezervovaná/půjčená/v servisu.

**FR-22 Stav žádosti**  
Žádost musí mít stav: `čeká na schválení / schváleno / zamítnuto / zrušeno / expirováno`.

**FR-23 Schválení / zamítnutí žádosti správcem skladu**  
Správce skladu musí umět žádost schválit nebo zamítnout a přidat komentář.

**FR-24 Zrušení žádosti uživatelem**  
Uživatel musí umět zrušit žádost/rezervaci před výdejem (pokud ještě nebyla vydána jako půjčka).

**FR-25 Notifikace v aplikaci**  
Systém musí uživateli zobrazit notifikaci o změně stavu žádosti (minimálně v rámci webu).

---

### D) Výdej a vracení 
**FR-30 Vytvoření půjčky ze schválené rezervace**  
Správce skladu musí umět změnit schválenou rezervaci na půjčku (předání položky).

**FR-31 Předávací protokol**  
Systém musí vygenerovat předávací protokol obsahující: položku, stav při převzetí, datum a účastníky.

**FR-32 Evidence vrácení**  
Správce skladu musí umět zaznamenat vrácení položky, stav při vrácení a případné poznámky.

**FR-33 Půjčka po termínu**  
Systém musí umět označit půjčky po termínu a zobrazit je správcům v přehledu.

**FR-34 Žádost o prodloužení**  
Uživatel musí umět požádat o prodloužení půjčky; správce skladu musí umět žádost schválit/zamítnout.

---

### E) Závady a servis
**FR-40 Nahlášení závady**  
Uživatel musí umět nahlásit závadu k položce (popis, datum, volitelně příloha/fotka).

**FR-41 Servisní ticket a workflow**  
Správce skladu musí umět měnit stav závady: `nová / v řešení / vyřešeno / zamítnuto / odloženo`.

**FR-42 Vazba závady na poslední půjčku**  
Systém musí umožnit dohledat, kdo měl položku naposledy půjčenou před nahlášením závady.

**FR-43 Přepnutí položky do stavu „v servisu“**  
Správce skladu musí umět dát položku do servisu, čímž se zablokuje rezervování/výdej.

**FR-44 Servisní historie**  
Systém musí uchovávat servisní historii položky (co se řešilo, kdy, kým, výsledek).

---

### F) Přehledy, statistiky, export
**FR-50 Dashboard správy skladu**  
Správce skladu musí vidět: čekající žádosti, dnešní výdeje/vrácení, půjčky po termínu, položky v servisu.

**FR-51 Statistiky využití**  
Systém musí umět zobrazit statistiky: nejpůjčovanější položky, vytížení, počet závad dle typu.

**FR-52 Export do CSV**  
Admin/Správce skladu musí umět export inventáře, půjček a závad do CSV.

**FR-53 Audit log klíčových akcí**  
Systém musí zaznamenat kdo a kdy: schválil/zamítl žádost, vydal/prevzal položku, upravil inventární položku.

---

### G) Konfigurace pravidel
**FR-60 Konfigurace pravidel půjčování**  
Administrátor musí umět nastavit: max. délku půjčky, max. počet aktivních půjček, kdo schvaluje, a pravidla omezení při incidentech.

**FR-61 Konfigurace prahů pro incidenty**  
Administrátor musí umět nastavit prahy (např. počet incidentů, součet „bodů“) a akci (omezení).

---

### H) „Škodní“ záznamy / reputace uživatele
**FR-70 Evidence incidentu (škody) při vrácení**  
Při vrácení musí správce skladu umět označit incident (např. poškozeno/chybí příslušenství/nevhodné zacházení).

**FR-71 Závažnost incidentu**  
Incident musí mít úroveň závažnosti (např. `nízká / střední / vysoká`) a popis.

**FR-72 Historie incidentů u uživatele**  
Systém musí zobrazit uživateli i správcům historii incidentů (včetně dat a stručného popisu).

**FR-73 Dopad incidentů na půjčování**  
Systém musí podporovat pravidlo: při překročení určité hranice incidentů nebo závažnosti může být uživatel automaticky omezen (např. vyžaduje ruční schválení vždy, nebo má dočasný zákaz rezervací). Konkrétní parametry nastavuje administrátor (viz FR-61).

---

## 4. Nefunkční požadavky (NFR)

### Bezpečnost a ochrana dat
**NFR-01 Autorizace rolemi**  
Přístup k funkcím a datům musí být řízen rolemi (viz kapitola 2).

**NFR-02 Šifrování komunikace**  
Systém musí používat HTTPS.

**NFR-03 Bezpečné ukládání údajů**  
Systém nesmí ukládat hesla v plaintextu.

**NFR-04 Auditovatelnost**  
Klíčové operace musí být dohledatelné přes audit log (FR-53).

**NFR-05 GDPR principy**  
Systém má minimalizovat osobní data a mít jasně definované uchování historie (např. půjčky a incidenty dle interních pravidel školy).

### Dostupnost a spolehlivost
**NFR-10 Dostupnost pro školní provoz**  
Systém má být dostupný během školního provozu a stabilní pro běžné používání.

**NFR-11 Zálohování databáze**  
Musí existovat mechanismus pravidelného zálohování a obnovy.

**NFR-12 Integrita dat**  
Systém nesmí umožnit dvojí půjčení téže položky v překrývajícím se čase.

### Výkon
**NFR-20 Odezva UI**  
Běžné operace (seznamy, detail položky) mají reagovat v řádu sekund při typické školní zátěži.

### Použitelnost a přístupnost
**NFR-30 Responzivní web**  
Systém musí být použitelný na mobilu i PC.

**NFR-31 Přístupnost**  
Dodržet základní zásady přístupnosti (kontrast, popisky formulářů, ovladatelnost klávesnicí).

**NFR-32 Jazyk**  
Primární jazyk je čeština.

### Udržovatelnost
**NFR-40 Logování chyb**  
Systém má logovat chyby a provozní události (bez úniku citlivých osobních údajů do logů).

**NFR-41 Rozšiřitelnost**  
Návrh má umožnit rozšíření (např. podpisy protokolů, více skladů, import inventáře).

---

## 5. Hlavní datové entity (pro UML/ER diagram)
- Uživatel, Role
- Inventární položka
- Rezervace/Žádost
- Půjčka
- Protokol (předání/vrácení)
- Závada (ticket), Servisní zásah
- Incident (škodní záznam)
- Notifikace
- Audit log