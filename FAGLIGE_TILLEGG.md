# Faglige tillegg til Algdat-oversikten

100 nye fagpunkter og 18 utvidede eksisterende oppføringer. Kun JSON-datasettet i HTML-filen er endret; CSS, HTML-skall, kategorier og JavaScript er uendret.

## Kildegrunnlag og nivå

Gjennomgangen bygger på lokale lysark for F1, F2a, F2b, F3–F12 og F14, pensumheftet for 2026 og de oppgitte delene av CLRS, 4. utgave. F13-lysark mangler i kildemappen; her er pensumheftets M-mål og CLRS 34.1–34.3 brukt. Problemløsningsguiden er ikke brukt som grunnlag for pensumstatus.

«Forstå» følger pensumheftets forklaring «kunne forklare», med korrekthetsmål Z4. Eksamensøving er pedagogiske forslag knyttet til læringsmål, ikke en garanti om konkrete eksamensoppgaver. Kjennekrav og støttestoff er merket særskilt i oppføringene. Tabelldobling, hashing og grunnleggende kø/stakk-stoff fra F2a er støttelitteratur. De seks relakseringsegenskapene står i pensuminnledningen til kapittel 22; de utførlige bevisene i 22.5 er utenfor delkapittelutvalget og er merket som slike. Full analyse av union–find i 19.4 er også utenfor utvalget.

Formell formulering bruker `problem`, betingelser `pre`, intuisjon/øving `idea`, bevisidé `proof`, anvendelse `space` og nivå/fallgruver `notes`. `ref` oppgir kilde. Formulering, betingelser og bevisidé gjentas i `code` for den eksisterende identifikasjonsøvelsen. Ingen nye komponenter eller korttyper er innført. De eksisterende visningsetikettene er beholdt, også «Pseudokode» for dette tekstfeltet.

## Grunnleggende algoritmer (9 nye)

- **Asymptotiske grenser / Asymptotic bounds** — Definisjoner. F1 · A4–A6 · CLRS 3.1–3.2.
- **Regneregler for asymptotikk / Asymptotic relations** — Teorem og egenskaper. F1 · A4 · CLRS teorem 3.1 og 3.2–3.3; Y6.
- **Beste, verste og forventet tid / Cases and expectation** — Definisjoner og egenskap. F1 · A5–A6; F3 C5 · CLRS 2.2 og 7.3–7.4.
- **Løkkeinvariant og terminering / Loop invariant and termination** — Bevisprinsipp. F1 · A7–A8, Z4 · CLRS 2.1.
- **Induksjon over delinstanser / Induction on subproblems** — Bevisprinsipp. F3 · C1–C2 · CLRS 2.3, 4 innledning; pensumhefte app. G.
- **Aritmetiske og geometriske summer / Arithmetic and geometric sums** — Matematiske egenskaper. F1/F3 · Y8, C6–C7 · Pensumhefte app. A; CLRS app. A.1.
- **Indikatorvariable og linearitet / Indicator variables and linearity of expectation** — Matematisk egenskap. F3/F4 · Y7 · CLRS s. 130–131, app. C.3; 7.4.
- **Rekursjon og eksplisitt stakk / Recursion and explicit stack** — Ekvivalens og invariant. F8 · H7; pensumhefte app. F–G.
- **Søkeintervall ved binærsøk / Binary-search interval invariant** — Invariant. F3 · C3 · Pensumhefte app. D.

## Sortering og utvalg (8 nye)

- **Sorteringsgrensen / Comparison-sorting lower bound** — Teorem. F4 · D1 · CLRS 8.1, teorem 8.1.
- **Stabil sortering / Stable sorting** — Definisjon og egenskap. F4 · D2–D4 · CLRS 8.2–8.3.
- **Plasseringsinvariant i tellesortering / Counting-sort placement invariant** — Invariant og egenskap. F4 · D3 · CLRS 8.2.
- **Sifferinvarianten i radikssortering / Radix-sort digit invariant** — Lemma og invariant. F4 · D4 · CLRS 8.3, lemma 8.3–8.4.
- **Bøttesorteringens forventning / Bucket-sort expected bound** — Egenskap og analyse. F4 · D5 · CLRS 8.4.
- **Sammenligningslemmaet for Quicksort / Quicksort comparison lemma** — Lemmaer og teorem. F3 · C5 · CLRS 7.4, lemma 7.1–7.3 og teorem 7.4.
- **Grenser for utvalg / Selection bounds** — Teoremer og kjennskapsresultat. F4 · D6–D7 · CLRS 9.2–9.3, teorem 9.2–9.3.
- **Nedre grenser for minimum og min–maks / Extremum comparison bounds** — Egenskaper og grenser. F4 · CLRS 9.1; Z6.

## Hauger og prioritetskøer (3 nye)

- **Haugegenskapen / Heap property** — Definisjon og egenskap. F5 · E1 · CLRS 6.1.
- **Høyde og bladantall i binærhaug / Binary-heap height and leaves** — Matematiske egenskaper. F5 · E1–E2 · CLRS 6.1–6.3.
- **Lineær haugbygging / Linear-time heap construction** — Grense og invariant. F5 · E1–E2 · CLRS 6.3.

## Binære søketrær (4 nye)

- **Binær-søketre-egenskapen / Binary-search-tree property** — Definisjon og egenskap. F5 · E4 · CLRS 12.1, teorem 12.1.
- **Høyde og operasjonsgrenser i søketrær / BST height and operation bounds** — Teoremer og egenskaper. F5 · E4–E6 · CLRS 12.2–12.3, teorem 12.2–12.3.
- **Forventet høyde i tilfeldig BST / Expected height of a randomly built BST** — Kjennskapsresultat. F5 · E5 · Lysark om tilfeldige binære søketrær.
- **Etterfølgerkarakteriseringen / BST successor characterization** — Egenskap. F5 · E4 · CLRS 12.2–12.3.

## Enkle datastrukturer (3 nye)

- **Amortisert konstant append / Amortized constant-time append** — Amortisert egenskap. F2a · B5 · CLRS 16.1 og s. 460–463 (støttelitteratur).
- **Lastfaktor og forventet hashing / Load factor and expected hashing** — Egenskap. F2a · B3 · CLRS 11.2 (støttelitteratur).
- **Stakk- og køinvarianter / LIFO and FIFO invariants** — Definisjoner og invarianter. F2a · B1; F8 · H2,H7 · CLRS 10.1 (støtte) og 20.2–20.3.

## Dynamisk programmering (6 nye)

- **Optimal delstruktur / Optimal substructure** — Definisjon og bevisprinsipp. F6 · F2,F6 · CLRS 14.3.
- **Overlappende delinstanser / Overlapping subproblems** — Egenskap. F6 · F1–F4,F7 · CLRS 14.1 og 14.3.
- **Avhengighetsinvarianten i DP / DP dependency-order invariant** — Invariant. F6 · F1–F5; F8 H5; F10 J10 · CLRS 14.3.
- **Optimalitetsrekurrens for stavkapping / Rod-cutting recurrence** — Egenskap. F6 · F8 · CLRS 14.1.
- **Optimal delstruktur for LCS / Optimal substructure of an LCS** — Teorem. F6 · F8 · CLRS 14.4, teorem 14.1.
- **Tilstandsrekurrens for 0/1-ryggsekk / 0/1-knapsack recurrence** — Egenskap. F6 · F9; F13 M2 · Pensumhefte app. E.

## Grådige algoritmer (6 nye)

- **Grådighetsegenskapen / Greedy-choice property** — Definisjon og korrekthetsprinsipp. F7 · G1–G2 · CLRS 15.2.
- **Tidligste sluttid er trygt / Earliest-finish-time choice** — Teorem. F7 · G3 · CLRS 15.1, teorem 15.1.
- **Verditetthet i kontinuerlig ryggsekk / Fractional-knapsack exchange property** — Egenskap. F7 · G3 · CLRS 15.2.
- **Prefiksfrihet og fulle kodetrær / Prefix-free codes and full trees** — Egenskaper. F7 · G4 · CLRS 15.3.
- **Søskenlemmaet for Huffman / Huffman greedy-choice lemma** — Lemma. F7 · G4 · CLRS 15.3, lemma 15.2.
- **Sammentrekningslemmaet for Huffman / Huffman optimal-substructure lemma** — Lemma og teorem. F7 · G4 · CLRS 15.3, lemma 15.3 og teorem 15.4.

## Graftraversering (15 nye)

- **Ekvivalente trekriterier / Equivalent tree characterizations** — Matematiske ekvivalenser. F5 · E3; F8 H8; F9 I2 · CLRS app. B.5, teorem B.2 (forkunnskap).
- **Gradssummer og representasjonsgrenser / Degree sums and graph representation** — Matematiske egenskaper. F8 · H1 · CLRS 20.1; app. B.4.
- **Nåbarhet med vilkårlig kø / Reachability with an arbitrary queue** — Invariant og korrekthetsegenskap. F8 · H8–H9 · Pensumhefte app. F.
- **Sti eller blokkerende snitt / Path–cut alternative** — Ekvivalens på forelesningsnivå. F8 · Lysark «En forsmak på dualitet»; H9.
- **BFS-køens laginvariant / BFS queue-layer invariant** — Lemmaer og korollar. F8 · H2 · CLRS 20.2, lemma 20.3 og korollar 20.4.
- **BFS finner korteste stier / BFS shortest-path theorem** — Teorem og lemma. F8 · H2,H8 · CLRS 20.2, teorem 20.5 og lemma 20.6.
- **Parentesteoremet / Parenthesis theorem** — Teorem. F8 · H3 · CLRS 20.3, teorem 20.7.
- **Intervallkriteriet for etterkommere / Nesting of descendants’ intervals** — Korollar. F8 · H3–H4 · CLRS 20.3, korollar 20.8.
- **Hvit-sti-teoremet / White-path theorem** — Teorem. F8 · H3 · CLRS 20.3, teorem 20.9.
- **DAG-kriteriet i DFS / DFS back-edge criterion** — Lemma og ekvivalens. F8 · H4–H5 · CLRS 20.4, lemma 20.11.
- **Eksistens og avslutningsrekkefølge / Topological-order theorem** — Teorem og ekvivalens. F8 · H5 · CLRS 20.4, teorem 20.12.
- **Sterk sammenheng og kondensasjon / Strong connectivity and condensation** — Egenskaper og lemma. F8 · H6 · CLRS 20.5, lemma 20.13.
- **Avslutningslemmaet for SCC / SCC finishing-time lemma** — Lemma og korollar. F8 · H6 · CLRS 20.5, lemma 20.14 og korollar 20.15.
- **Komponentinvarianten i Kosaraju / Kosaraju component invariant** — Teorem og invariant. F8 · H6 · CLRS 20.5, teorem 20.16.
- **BFS-kantulikheten / BFS edge-distance inequality** — Lemma og egenskap. F8 · H2 · CLRS 20.2, lemma 20.1–20.2.

## Disjunkte mengder og MST (7 nye)

- **Ranginvarianten i disjunkte mengder / Union-by-rank invariant** — Invariant og grense. F9 · I1 · CLRS 19.3 (detaljert analyse i 19.4 er utenfor pensum).
- **Amortisert union–find-grense / Disjoint-set forest bound** — Kjennskapsresultat. F9 · I1 · CLRS 19.3; bevis i 19.4 utenfor pensum.
- **Trygg-kant-invarianten / Safe-edge invariant** — Definisjon og invariant. F9 · I3–I4 · CLRS 21.1.
- **Snittegenskapen og trygg lett kant / Safe light-edge theorem** — Teorem. F9 · I3–I4 · CLRS 21.1, teorem 21.1.
- **Lett kant ut av en komponent / Light edge leaving a component** — Korollar. F9 · I4–I6 · CLRS 21.1, korollar 21.2.
- **Syklusegenskapen / Cycle property** — Avledet egenskap. F9 · I4,Z4 · CLRS 21.1, bytteargument; øving 21.1-5.
- **Unik lett kant og unikt MST / Unique light edge and MST uniqueness** — Avledede egenskaper. F9 · I2–I4 · CLRS 21.1 og øving 21.1-6.

## Korteste veier (14 nye)

- **Delstier av korteste stier / Subpaths of shortest paths** — Lemma. F10 · J2 · CLRS kap. 22 innledning, lemma 22.1.
- **Eksistens av korteste vei / Shortest-path existence conditions** — Egenskap og nødvendige/tilstrekkelige betingelser. F10 · J2–J4 · CLRS kap. 22 innledning.
- **Trekantulikheten / Triangle inequality** — Egenskap (lemma i beviskapitlet). F10 · J7 · CLRS kap. 22 innledning; bevis i 22.5 lemma 22.10 (bevisdel utenfor oppgitt delkapittelutvalg).
- **Øvre-grense-egenskapen / Upper-bound property** — Invariant (lemma). F10 · J6–J7 · CLRS kap. 22 innledning; lemma 22.11 i 22.5 (bevisdel utenfor utvalget).
- **Ingen-sti-egenskapen / No-path property** — Korollar. F10 · J7 · CLRS kap. 22 innledning; korollar 22.12 i 22.5 (bevisdel utenfor utvalget).
- **Den lokale relakseringsulikheten / Local relaxation inequality** — Egenskap (lemma). F10 · J6–J7 · CLRS Relax i kap. 22 innledning; lemma 22.13 i 22.5 (bevisdel utenfor utvalget).
- **Konvergensegenskapen / Convergence property** — Egenskap (lemma). F10 · J7 · CLRS kap. 22 innledning; lemma 22.14 i 22.5 (bevisdel utenfor utvalget).
- **Sti-relakseringsegenskapen / Path-relaxation property** — Egenskap (lemma). F10 · J7 · CLRS kap. 22 innledning; lemma 22.15 i 22.5 (bevisdel utenfor utvalget).
- **Forgjenger-delgraf-egenskapen / Predecessor-subgraph property** — Egenskap (lemma). F10 · J5,J7 · CLRS kap. 22 innledning; lemma 22.16–22.17 i 22.5 (bevisdel utenfor utvalget).
- **Bellman–Ford: pass og negative sykler / Bellman–Ford correctness** — Teorem og invariant. F10 · J8 · CLRS 22.1, lemma 22.2, korollar 22.3 og teorem 22.4.
- **DAG-relaksering og negative vekter / DAG shortest-path correctness** — Teorem. F10 · J9–J10 · CLRS 22.2, teorem 22.5.
- **Dijkstras mengdeinvariant / Dijkstra settled-set invariant** — Teorem og invariant. F10 · J11 · CLRS 22.3, teorem 22.6 og korollar 22.7.
- **Mellomnodeinvarianten i Floyd–Warshall / Floyd–Warshall intermediate-vertex invariant** — DP-egenskap og invariant. F11 · K1–K2 · CLRS 23.2.
- **Boolsk sti-rekurrens / Transitive-closure recurrence** — Ekvivalens og invariant. F11 · K3 · CLRS 23.2.

## Flyt og matching (12 nye)

- **Kapasitetskrav og flytbevaring / Flow feasibility constraints** — Definisjon og invariant. F12 · L1 · CLRS 24.1.
- **Restkapasitet og oppheving / Residual capacity and cancellation** — Definisjon og egenskaper. F12 · L2–L4 · CLRS 24.1–24.2.
- **Forøkningslemmaet / Flow augmentation lemma** — Lemma og korollar. F12 · L3–L5,L8 · CLRS 24.2, lemma 24.2 og korollar 24.3.
- **Flyt over snitt og svak dualitet / Cut-flow identity and weak duality** — Lemma og korollar. F12 · L6–L7 · CLRS 24.2, lemma 24.4 og korollar 24.5.
- **Maks-flyt/min-snitt-teoremet / Max-flow min-cut theorem** — Teorem og tre ekvivalente utsagn. F12 · L7–L10 · CLRS 24.2, teorem 24.6.
- **Heltallsteoremet / Integrality theorem** — Teorem. F12 · L12 · CLRS 24.3, teorem 24.10.
- **Ford–Fulkersons kapasitetsavhengighet / Ford–Fulkerson termination bound** — Grense og betingelser. F12 · L8–L9 · CLRS 24.2.
- **Monotone BFS-avstander / Edmonds–Karp distance monotonicity** — Lemma. F12 · L9,Z6 · CLRS 24.2, lemma 24.7.
- **Begrenset gjenbruk av kritiske kanter / Critical-edge bound** — Bevisresultat i teorem 24.8. F12 · L9,Z6 · CLRS 24.2, beviset til teorem 24.8.
- **Forøknings- og tidsgrensen i Edmonds–Karp / Edmonds–Karp augmentation bound** — Teorem og kjøretidsgrense. F12 · L9,Z6 · CLRS 24.2, teorem 24.8.
- **Bipartitt matching og heltallsflyt / Bipartite matching–flow equivalence** — Lemma og korollar. F12 · L11–L13 · CLRS 24.3, lemma 24.9 og korollar 24.11.
- **Alternerende forøkning i matching / Matching augmentation property** — Egenskap. F8/F12 · L4–L5,L11 · CLRS 24.3.

## NP-problemer og reduksjoner (13 nye)

- **Transitivitet for polynomiske reduksjoner / Transitivity of polynomial reductions** — Egenskap. F13/F14 · M6,N1 · CLRS 34.3, øving 34.3-2.
- **Polynomisk løsbarhet følger reduksjonen bakover / Polynomial-time transfer** — Lemma. F13/F14 · M6,N1 · CLRS 34.3, lemma 34.3.
- **P, NP, NP-hard og NP-komplett / Complexity-class relations** — Definisjoner og relasjoner. F13 · M1,M3–M9 · CLRS 34.1–34.3.
- **Komplementklassen co-NP / co-NP and complement** — Definisjon og egenskaper. F13 · M5,M9 · CLRS 34.2.
- **Konsekvensen av et lett NP-komplett problem / NP-complete in P theorem** — Teorem og ekvivalens. F13 · M7–M9 · CLRS 34.3, teorem 34.4.
- **Én reduksjon er nok / NP-completeness transfer lemma** — Lemma. F14 · N1 · CLRS 34.4, lemma 34.8.
- **Polynomisk verifikasjon kan krets-simuleres / Verifier-to-circuit simulation** — Lemma og teorem. F14 (F13-lysbilder mangler lokalt) · M12,N2 · CLRS 34.3, lemma 34.5–34.6 og teorem 34.7.
- **Inputlengde og pseudopolynomialitet / Input length and pseudopolynomial time** — Egenskap og begrepsskille. F6/F13 · F9,M1–M2 · Pensumhefte app. E, særlig s. 34–35.
- **Klikk, uavhengig mengde og nodedekke / Clique–independent-set–cover equivalence** — Ekvivalens. F14 · N2–N3 · CLRS 34.5.1–34.5.2, teorem 34.11–34.12.
- **Vektnegasjon mellom korte og lange enkle stier / Weight-negation equivalence** — Reduksjonsegenskap. F10/F13 · J3–J4,N5 · CLRS kap. 22 innledning; F14 henviser til forrige forelesning.
- **Kodingsinvarians for P / Polynomially related encodings** — Lemma. F13 · M1,M3 · CLRS 34.1, lemma 34.1.
- **Polynomisk aksept og avgjørelse / Polynomial acceptance and decision** — Teorem. F13 · M4–M5 · CLRS 34.1, teorem 34.2.
- **NP er lukket nedover under Karp-reduksjoner / NP downward closure** — Avledet egenskap. F13 · M5–M7 · CLRS 34.3, avledet fra definisjonene; øving 34.3-4.

## Utvidede eksisterende oppføringer

- **Masterteoremet (rekurrensanalyse)** — F3 · C6 · CLRS 4.5, teorem 4.1.
- **DFS-kantklassifisering** — F8 · H4 · CLRS 20.3, teorem 20.10.
- **Optimering → terskelproblem** — F13 · M10 · Pensumhefte B.2 (støtte til læringsmål); CLRS 34 innledning.
- **Søk ↔ beslutning (selvreduksjon)** — F13 · M11 · Pensumhefte B.2 (støttelitteratur).
- **Perfect Hashing (statisk)** — F2a · B4 · CLRS 11.3.1 (støttelitteratur).
- **MST-Prim** — F9 · I6 · CLRS 21.2.
- **MST-Kruskal** — F9 · I5 · CLRS 21.2.
- **Find-Min-Cut etter maksimal flyt** — F12 · L10 · CLRS 24.2, teorem 24.6.
- **Super-source / Super-sink** — F12 · L2,L13 · CLRS 24.1.
- **Transformasjon av antiparallelle kanter** — F12 · L2 · CLRS 24.1.
- **SAT** — F14 · N2–N3 · CLRS 34.4, teorem 34.9.
- **3-CNF-SAT** — F14 · N2–N3 · CLRS 34.4, teorem 34.10.
- **CLIQUE** — F14 · N2–N3 · CLRS 34.5.1, teorem 34.11.
- **VERTEX-COVER** — F14 · N2–N3 · CLRS 34.5.2, teorem 34.12.
- **HAM-CYCLE** — F14 · N2–N3 · CLRS 34.5.3, teorem 34.13.
- **TSP (beslutningsvariant)** — F14 · N2–N3 · CLRS 34.5.4, teorem 34.14.
- **SUBSET-SUM** — F14 · N2–N3 · CLRS 34.5.5, teorem 34.15.
- **0/1-Knapsack (NP-hardhet)** — F14 · N4 · Pensumhefte app. E; F14-lysark etter SUBSET-SUM.

## Bevaring og kontroll

Alle 102 opprinnelige oppføringer beholder ID, kategori og eksisterende tekst. Utvidelser er lagt etter den opprinnelige teksten. Gamle øvingsnøkler i localStorage er beholdt. Totalt er det nå 202 oppføringer i de samme 12 kategoriene. Den opprinnelige HTML-filen i skolemappen synkroniseres med repoets index.html.
