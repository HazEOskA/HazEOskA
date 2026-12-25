<p align="center">
  <img src="./download.jpg" width="100%" alt="Bartosz OSA Osinski — graffiti train, Google nsjail contributions and OSA engineering portfolio" />
</p>


<div align="center">

<img src="./assets/osa-ghost/osa-logo.png" width="104" alt="Logo OSA — HazEOskA" />

# BARTOSZ „OSA” OSIŃSKI

### FOUNDER · SYSTEMS ARCHITECT · AI RUNTIME ENGINEER

**O S A — Operational Systems Architecture**  
*Projektuję środowiska, w których agent nie tylko odpowiada — ale wykonuje zadania w określonych granicach, zapisuje zdarzenia i przedstawia weryfikowalne dowody.*

[![OSA TECH](https://img.shields.io/badge/OSA-TECH-FFD700?style=for-the-badge&labelColor=0D1117)](https://osatechgpt.dev/)
[![Proof First](https://img.shields.io/badge/CLAIM_%E2%89%A0_PROOF-00E676?style=for-the-badge&labelColor=0D1117)](https://github.com/HazEOskA/osa-proof)
[![GitHub](https://img.shields.io/badge/GITHUB-HAZEOSKA-FFFFFF?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117)](https://github.com/HazEOskA)
[![Architecture](https://img.shields.io/badge/ARCHITECTURE-CONTRACT_FIRST-FFD700?style=for-the-badge&labelColor=0D1117)](#doktryna-inżynieryjna)

**[🌐 Portfolio OsaTechGPT](https://osatechgpt.dev/)** · **[🧾 OSA Proof](https://github.com/HazEOskA/osa-proof)**

</div>

## Najmocniejsze dowody · Selected engineering work

- **[OSA Proof](https://github.com/HazEOskA/osa-proof)** · Agent wykonuje krok, a odbiorca może sprawdzić kwit zamiast ufać samemu „gotowe”. [Zielony test CI z rzeczywistym SDK Mastra](https://github.com/HazEOskA/osa-proof/actions/runs/38604981339) potwierdza przepływ SDK → HTTP → kwit w środowisku testowym. Osobno: [raport dwóch wykonanych zadań i odsyłacze do Solana Devnet](https://github.com/HazEOskA/osa-proof/blob/8681e2c7a30d9fee0d7b0c424685c9539c29f63e/docs/STATUS_2026-11-27.md). To nie jest Mainnet ani potwierdzenie bieżącej produkcji.
- **[Google nsjail](https://github.com/google/nsjail) · 2 PR-y scalone upstream.** [#334](https://github.com/google/nsjail/pull/334) zatrzymuje start, gdy nie można nałożyć jawnie wymaganej ochrony montowania. [#337](https://github.com/google/nsjail/pull/337) poprawia przepełnienie przy przeliczaniu limitów zasobów.
- **[Boxfork](https://github.com/mvplab-ai/boxfork) · 3 PR-y scalone upstream.** [#207](https://github.com/mvplab-ai/boxfork/pull/207) zachowuje oznaczenie daemona na woluminach; [#208](https://github.com/mvplab-ai/boxfork/pull/208) obsługuje zmianę rozmiaru terminala podczas otwierania sesji; [#209](https://github.com/mvplab-ai/boxfork/pull/209) poprawia zamykanie połączeń w narzędziu testowym TLS.
- **[AnyPS5 #25816](https://github.com/boykopovar/AnyPS5/pull/25816) · Scalony upstream.** Dodałem ścisłą walidację flag `recovered` i `incomplete` w podsumowaniach raportów oraz testy regresji. Tekst `"false"` nie jest już traktowany jak wartość `true`.
- **[NeurOSA ↔ OSA Proof](https://github.com/HazEOskA/neurosa-human-brain/pull/16)** · Scalone po obu stronach: runtime One i import kontekstu w [NeurOSA #16](https://github.com/HazEOskA/neurosa-human-brain/pull/16), kontrakt HISTORY i lokalny panel pamięci w [OSA Proof #82](https://github.com/HazEOskA/osa-proof/pull/82). To dowód zmian w kodzie, nie zdalnego działania na telefonie.
- **[Agent Proof Runtime](https://github.com/HazEOskA/agent-proof-runtime)** · Oddzielny projekt do weryfikacji Proof Bundle. [Raport pojedynczej próby lokalnej](https://github.com/HazEOskA/agent-proof-runtime/blob/6135391d866afab5da7b708316147431b0f625e1/docs/LIVE_VALIDATION.md) dokumentuje wynik `LOCAL_VERIFIED` i brak zewnętrznego zakotwiczenia (`UNANCHORED`).

[Portfolio](https://osatechgpt.dev/) · [Devpost](https://devpost.com/HazEOskA)

<p align="center">
  <img src="./assets/banery/01-osa-ghost.jpg" width="100%" alt="Baba Jaga / Ghost OSA" />
  <br />
  <img src="./assets/ilustracje/osa-city-hero.jpg" width="100%" alt="OSA City — architektura agentów AI, runtime i warstwa dowodowa" />
</p>



```text
$ whoami
  → Bartosz Osiński · HazEOskA · OsaTechGPT
$ design_principle
  → CONTRACT → EXECUTION → EVIDENCE → VERIFICATION
$ release_gate
  → NO EVIDENCE ≠ PASS
$ engineering_mode
  → READ → AUDIT → PLAN → APPROVAL → EXECUTE → VERIFY
```

> **Nie buduję kolejnego chatbota. Buduję warstwę wykonywania, nadzoru i weryfikacji pracy agentów AI.**

---

## Ekosystem OSA

**To nie jest jedna aplikacja ani pojedynczy framework.** OSA obejmuje runtime agentów, pamięć, kontrolę dostępu, analitykę, automatyzację, narzędzia dla operatora i odrębną warstwę dowodową. Projekty mają różne poziomy dojrzałości — tabela poniżej nie jest deklaracją, że wszystkie działają produkcyjnie.

<p align="center">
  <img src="./assets/banery/02-osa-city.jpg" width="100%" alt="Baba Jaga / NeurOSA" />
  <br />
  <img src="./assets/ilustracje/osa-city-ecosystem.jpg" width="100%" alt="Mapa ekosystemu OSA — runtime, control plane, brain i proof" />
</p>



| Warstwa / produkt | Co rozwiązuje | Repo / materiał |
|:--|:--|:--|
| **🐝 OSA CORE** | Kernel pracy, organizer, misje, polityki, narzędzia i moduły: Prompt God, Lead Engine, Global Research, Radar | **[HazEOskA/OSA](https://github.com/HazEOskA/OSA)** |
| **🧾 OSA Proof** | Team Graph → mission → runtime → tracing → evidence → `ProofReceipt` → verifier | **[osa-proof](https://github.com/HazEOskA/osa-proof)** |
| **⚙️ APR / Agent Proof Runtime** | Kontrakty wykonania, odbiór i niezależna weryfikacja pracy agenta | **[agent-proof-runtime](https://github.com/HazEOskA/agent-proof-runtime)** |
| **🧠 NeurOSA** | Docelowo: wspólna, trwała pamięć dla agentów przez connector i Brain API | [neurosa-human-brain](https://github.com/HazEOskA/neurosa-human-brain) |
| **☁️ Cloud Workspace** | Jeden pulpit operatora dla infrastruktury, testów, kosztów i ścieżki deployu | **[osa-cloud-workspace](https://github.com/HazEOskA/osa-cloud-workspace)** |
| **🛡️ Guardian OS** | Multi-agent analysis, decyzje, strategia i kontrola ryzyka | **[guardian-os](https://github.com/HazEOskA/guardian-os)** |
| **🕵️ Sherlock OSA** | OSINT na danych publicznych, korelacja źródeł, evidence graph i raporty | **[Sherlock OSA](https://github.com/HazEOskA/OSINT-AGENT-SHERLOCK-OSA)** |
| **🎓 OSA Academy** | Edukacja od podstaw do samodzielnego budowania systemów AI | Projekt w przygotowaniu; brak potwierdzonego publicznego repo |
| **🔧 Execution Force** | Rejestr umiejętności, uprawnienia, adaptery i operacje agentów | **[osa-execution-force-skills](https://github.com/HazEOskA/osa-execution-force-skills)** |
| **🌍 Agent World** | Eksperymenty i narzędzia agentowe dla Web3 | **[osa-agent-world](https://github.com/HazEOskA/osa-agent-world)** |

**Hydra / Jeverson / Production OS** należą do szerszej mapy prac, ale ich wewnętrznych repozytoriów nie przedstawiam jako publicznych.

---

## Architektura: od zadania do dowodu

Poniższy schemat przedstawia **docelowy przepływ architektoniczny**. Nie jest deklaracją, że wszystkie integracje z zewnętrznymi modelami przeszły test produkcyjny end-to-end.

```mermaid
flowchart TD
    A["Operator / zadanie"] --> B["Kontrakt i polityki"]
    B --> C["Team Graph + Mission"]
    C --> D["OSA Runtime / Agent Executor"]
    D --> E["Events + Tracing"]
    E --> F["Evidence + ProofReceipt"]
    F --> G{"Independent Verifier"}
    G -->|"VERIFIED"| H["Odbiór / audyt / replay"]
    G -->|"FAILED / INCOMPLETE"| I["Diagnoza / stop / poprawka"]
    J["NeurOSA · pamięć"] -.-> C
    K["Guardian · permissions"] -.-> D
    L["Cloud Control Plane"] -.-> D
```

```text
MISSION       — co ma zostać wykonane?
RUN           — która instancja i który wykonawca?
EVENTS        — co wydarzyło się podczas wykonania?
EVIDENCE      — jakie artefakty potwierdzają wynik?
PROOF RECEIPT — jaki jest zakres dowodu i wynik weryfikatora?
VERDICT       — VERIFIED / FAILED / INCOMPLETE / UNKNOWN
```

**Model może zaproponować rezultat. Nie może sam przyznać sobie wiarygodnego PASS.** Hash i `ProofReceipt` pomagają wykazać integralność oraz historię zarejestrowanych artefaktów — nie gwarantują prawdziwości dowolnego twierdzenia modelu.

<p align="center">
  <img src="./assets/banery/03-mission-flow.jpg" width="100%" alt="OSA / Operating Flow" />
  <br />
  <img src="./assets/ilustracje/osa-operating-flow.jpg" width="100%" alt="OSA operating flow — od intencji do działania i weryfikacji" />
</p>

---

## Proof Board — CLAIM ≠ PROOF

Zamiast procentów sukcesu bez metodologii: **odsyłam do kodu, dokumentacji, testów i rzeczywistych ograniczeń**. Statusy odnoszą się do publicznych materiałów dostępnych przy przygotowaniu tego README, nie do ponownie wykonanych tutaj testów.

| Obszar | Co można sprawdzić | Status opisany w źródłach |
|:--|:--|:--|
| **OSA Core** | Kernel, API, runtime, organizer, testy i workflow CI | Publiczne repo; gotowość poszczególnych modułów nie jest tu oceniana |
| **OSA Proof** | Schemat `ProofReceipt`, fixture, release gates, audyt, sample bundle | Publiczne artefakty i CI; opisane bramki wydania `v0.1.0` to osobny zakres |
| **Sherlock OSA** | Kod źródeł OSINT, policy gates, dokumentacja i workflow CI | Publiczne repo i dokumentacja |
| **OSA Academy** | Repo nowego produktu edukacyjnego | **EARLY** — brak potwierdzonego publicznego repo |
| **OSA ARCADE** | Samodzielny plik HTML5 z trzema trybami | **OFFLINE** — trzy gry w pliku lokalnym, bez GitHub Pages |

🔎 **Najważniejszy artefakt:** [OSA Proof — release gates i ograniczenia](https://github.com/HazEOskA/osa-proof/blob/release/osa-proof-v0.1.0/docs/release-v0.1.0/BRAMKI.md) · [Przykładowy evidence bundle](https://github.com/HazEOskA/osa-proof/blob/release/osa-proof-v0.1.0/docs/evidence/release-v0.1.0/preview-open-desktop-bundle.json) · [Kod OSA Core](https://github.com/HazEOskA/OSA)

<p align="center">
  <img src="./assets/banery/04-proof-board.jpg" width="100%" alt="Ghost OSA / Proof District" />
  <br />
  <img src="./assets/ilustracje/osa-proof-repo-street.jpg" width="100%" alt="Proof District — repozytoria, zdarzenia i artefakty weryfikacyjne" />
</p>

---

## Doktryna inżynieryjna



```yaml
contract_first: true         # wymagania i granice przed kodem
human_approval: required     # mutacje i deploye nie wynikają z samej rozmowy
least_privilege: true        # minimalne uprawnienia i separacja sekretów
anti_drift: default          # kontrola zakresu i zmian kontraktu
claim_is_not_proof: true     # deklaracja nie jest dowodem wykonania
evidence_before_pass: true  # brak dowodu oznacza UNKNOWN, nie sukces
rollback_and_replay: design  # odtwarzalność oraz kontrolowany powrót
cloud_portability: goal     # architektura nie powinna wiązać z jednym dostawcą
```

**Pipeline:** `READ → EVIDENCE → PLAN → APPROVAL → EXECUTE → VERIFY → STOP`

> *System ma być audytowalny również wtedy, gdy agent się myli, model zawodzi albo integracja jest niedostępna.*

---

## 🕹️ OSA ARCADE — trzy gry, jeden bohater

<div align="center">

### 🐝 NAPAKOWANA OSA

**Bicepsy. Sześciopak. Skrzydła. Żądło. Zero taryfy ulgowej.**

[![OSO-FLAPPY](https://img.shields.io/badge/OSO--FLAPPY-HONEY_FLIGHT-00E676?style=for-the-badge&labelColor=0D1117)](#gry-i-sterowanie)
[![OSA-RUNNER](https://img.shields.io/badge/OSA--RUNNER-NIGHT_SPRINT-FFD700?style=for-the-badge&labelColor=0D1117)](#gry-i-sterowanie)
[![PAC-OSA](https://img.shields.io/badge/PAC--OSA-HONEY_MAZE-E63946?style=for-the-badge&labelColor=0D1117)](#gry-i-sterowanie)

`HTML5 Canvas` · `JavaScript` · `WebAudio` · `localStorage` · `0 dependencies`

**STATUS: TRZY GRY OFFLINE · BEZ POTWIERDZONEGO WDROŻENIA WWW**

</div>





### Gry i sterowanie

| Tryb | Zasada | Sterowanie desktop |
|:--|:--|:--|
| **🐝 OSO-FLAPPY** | Lecisz między miodowymi przeszkodami, zdobywasz punkty za minięte plastry | `1` → `SPACJA` / `↑` |
| **🦖 OSA-RUNNER** | Nocny sprint i skoki nad przeszkodami, prędkość rośnie | `2` → `SPACJA` / `↑` |
| **👑 PAC-OSA** | Zbierasz złote kropki miodu w labiryncie, unikasz dwóch duchów | `3` → `← ↑ → ↓` |

`ESC` — powrót do menu. Dźwięki generuje WebAudio, a osobiste rekordy zapisuje przeglądarka przez `localStorage`.

**Uruchomienie z paczki:** otwórz [OSA-ARCADE.html](./OSA-ARCADE.html) w przeglądarce. Nie wymaga internetu, bibliotek ani builda. Flappy i Runner obsługują dotknięcie planszy, a PAC-OSA ma przyciski kierunku. Jeśli przeglądarka blokuje `localStorage`, rekord pozostaje w bieżącej sesji.

**Dlaczego brak przycisku „GRAJ TERAZ”?** Link `hazeoska.github.io/osa-arcade` nie wskazuje jeszcze potwierdzonego wdrożenia. Przycisk powinien pojawić się dopiero po publikacji repo, GitHub Pages i teście na desktopie oraz Androidzie.

**Następny poziom (plan, nie implementacja):** finalny sprite sheet napakowanej osy oraz finałowy boss fight **KING GHOST** w PAC-OSA.

### 🏆 HALL OF FAME

| Gra | Rekord | Zapis |
|:--|:--:|:--|
| OSO-FLAPPY | *lokalny* | `osa_best_flappy` |
| OSA-RUNNER | *lokalny* | `osa_best_dino` |
| PAC-OSA | *lokalny* | `osa_best_pac` |

*Brak globalnego leaderboardu. Wyniki nie są synchronizowane pomiędzy urządzeniami.*

### 🐍 Bonus Round — Snake vs Commits



Snake w formie animowanej siatki commitów może wrócić tutaj po odtworzeniu gałęzi generującej SVG. Wskazana wcześniej ścieżka `HazEOskA/HazEOskA:output/github-contribution-grid-snake.svg` nie była dostępna przy przygotowaniu README — dlatego nie wstawiam niedziałającej grafiki.

---

## Stack & sposób budowania

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

</div>

```text
PROJECT INTAKE
    ↓
MARKET ANGLE → FEATURE MAP → DESIGN DIRECTION
    ↓
ARCHITECTURE LOCK
    ↓
REPO → BUILD → TEST → CODE REVIEW
    ↓
DEPLOY (APPROVED) → POST-DEPLOY VALIDATION
    ↓
LAUNCH PACK → CHANGELOG / DECISIONS
```

**Ważne:** stack pokazuje technologie używane lub rozwijane w różnych częściach ekosystemu. Nie wszystkie narzędzia występują w każdej aplikacji. Docelowo rozwiązania mają być przenośne między chmurami i własną infrastrukturą.

---

## 📚 Półka inżyniera



| Temat | Książki |
|:--|:--|
| **Architektura oprogramowania** | *The Pragmatic Programmer* · *Clean Architecture* · *Designing Data-Intensive Applications* |
| **Systemy i niezawodność** | *Site Reliability Engineering* · *The Phoenix Project* · *Thinking in Systems* |
| **AI & modele** | *Build a Large Language Model (From Scratch)* · *Artificial Intelligence: A Modern Approach* |
| **Skupienie & produkt** | *Deep Work* · *The Lean Startup* · *Zero to One* |

**Własne pisanie:** *Na nasz obraz* — autorski projekt książkowy związany z technologią, AI i człowiekiem. Informacje o publikacjach i artefaktach podaję osobno, gdy są dostępne do sprawdzenia.

> *Książka bez notatek to tylko dekoracja regału. Kod bez dowodu jest tylko deklaracją.*

---

## Telemetria GitHub

<div align="center">

<a href="https://github.com/HazEOskA">
  <img src="https://github-readme-stats.vercel.app/api?username=HazEOskA&show_icons=true&theme=chartreuse-dark&hide_border=true" height="158" alt="Statystyki aktywności GitHub HazEOskA, zewnętrzny widget" />
</a>
<a href="https://github.com/HazEOskA?tab=repositories">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HazEOskA&layout=compact&theme=chartreuse-dark&hide_border=true" height="158" alt="Języki repozytoriów HazEOskA, zewnętrzny widget" />
</a>

<sub>Widżety pochodzą z usług zewnętrznych. Nie są raportami jakości kodu ani weryfikacją wykonania.</sub>

</div>

---

## Współpraca / kontakt

Buduję technologie dla środowisk, gdzie liczą się **kontrola wykonywania, integracje z realnymi narzędziami, bezpieczeństwo, odtwarzalność oraz jasne kryteria odbioru**.

Jeśli interesują Cię systemy agentowe AI, runtime governance, MCP, automatyzacja workflow lub dowody wykonania — przejrzyj repozytoria i porównaj obietnice z kodem.

<div align="center">

<p align="center">
  <img src="./assets/banery/05-the-stack.jpg" width="100%" alt="OSA / Stack District" />
  <br />
  <img src="./assets/ilustracje/osa-stack-district.jpg" width="100%" alt="OSA Stack District — infrastruktura i komponenty inżynieryjne" />
</p>



### OSA — BUILD. VERIFY. OPERATE.

[![WEBSITE](https://img.shields.io/badge/ENTER-OSATECHGPT.DEV-00E676?style=for-the-badge&labelColor=0D1117)](https://osatechgpt.dev/)
[![PORTFOLIO](https://img.shields.io/badge/OPEN-ENGINEERING_PORTFOLIO-FFD700?style=for-the-badge&labelColor=0D1117)](https://osatechgpt.dev/)
[![REPOS](https://img.shields.io/badge/EXPLORE-GITHUB_REPOS-FFFFFF?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117)](https://github.com/HazEOskA?tab=repositories)

**„Sprawdź, nie wierz.”** 🐝

<img src="https://komarev.com/ghpvc/?username=HazEOskA&style=flat-square&color=00E676&label=PROFILE+VIEWS" alt="Licznik odwiedzin profilu GitHub — usługa zewnętrzna" />

</div>

