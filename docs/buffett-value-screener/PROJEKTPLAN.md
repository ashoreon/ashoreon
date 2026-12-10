# Projektplan: „Moat & Margin" – Quantitativer Buffett-Value-Screener mit Telegram-Signalen

> **Dokumenttyp:** Projekt-Blaupause / Sprint-0-Grundlage
> **Stand:** 10.12.2026 · **Version:** 1.0
> **Zielgruppe:** Entwicklerteam, Product Owner, Quant-Analyst, Compliance

---

## Inhaltsverzeichnis

0. [Executive Summary](#0-executive-summary)
1. [Teil 1 – Strategie-Operationalisierung & Datenmodell (Das „Was")](#teil-1--strategie-operationalisierung--datenmodell-das-was)
2. [Teil 2 – Technische Architektur & Implementierung (Das „Wie")](#teil-2--technische-architektur--implementierung-das-wie)
3. [Teil 3 – Signalgenerierung & Telegram-Bot (Der „Output")](#teil-3--signalgenerierung--telegram-bot-der-output)
4. [Teil 4 – Validierung, Testing & Risikomanagement](#teil-4--validierung-testing--risikomanagement-die-qualitätssicherung)
5. [Teil 5 – Projektorganisation, Roadmap & Sprint 1](#teil-5--projektorganisation-roadmap--sprint-1)
6. [Anhang](#anhang)

---

## 0. Executive Summary

| Aspekt | Festlegung |
|---|---|
| **Ziel** | Systematische Identifikation fundamental starker, unterbewerteter Unternehmen nach Buffett-Prinzipien; **keine** Kursprognose. |
| **Output** | Kauf-, Verkaufs- und Watchlist-Signale per Telegram-Bot (erstellt via @BotFather). |
| **Takt** | Fundamentaldaten: täglicher Delta-Abruf (neue Filings), Kurse: täglich nach Börsenschluss, Signal-Lauf: täglich 22:30 UTC. |
| **Universum (MVP)** | US-Aktien (NYSE/NASDAQ), Marktkapitalisierung > 2 Mrd. USD, ohne Finanzwerte/REITs/Versorger (Sonderlogik ab Phase 2). Phase 2: Europa (STOXX 600), DACH. |
| **Kern-Stack** | Python 3.12, pandas, SQLAlchemy 2.0 + Alembic, httpx (async), python-telegram-bot v21, PostgreSQL 16, Docker Compose, Hosting in der EU. |
| **Datenstrategie** | Survivorship-Bias-freie, Point-in-Time-Fundamentaldaten für das Backtesting (Empfehlung: Sharadar/Nasdaq Data Link für US, EODHD oder Eulerpool für Europa/Produktivbetrieb). |
| **Kritischer Pfad** | Datenanbieter-Entscheidung → Datenmodell → Kennzahlen-Engine → Backtest-Validierung → **erst dann** Signalversand an echte Nutzer. |
| **Regulatorik** | Juristische Prüfung (WpHG/MAR/KWG, BaFin-Erlaubnispflicht) **vor** öffentlichem Launch zwingend. |

**Leitprinzip:** *„It's far better to buy a wonderful company at a fair price than a fair company at a wonderful price."* – Das System priorisiert daher **Qualität vor Billigkeit**: Erst wenn ein Unternehmen die Qualitätsfilter besteht, wird die Bewertung überhaupt betrachtet.

---

# Teil 1 – Strategie-Operationalisierung & Datenmodell (Das „Was")

## 1.1 Quantifizierung der Warren-Buffett-Strategie

### 1.1.1 Übersetzung qualitativer Prinzipien in messbare KPIs

Buffetts Prinzipien sind qualitativ. Wir übersetzen sie in **Proxy-Kennzahlen**, die über **lange Zeiträume (5–10 Jahre)** betrachtet werden, denn ein Burggraben zeigt sich nicht in einem einzelnen Jahr, sondern in der **Beständigkeit** von Renditen.

| Buffett-Prinzip | Was er meint | Quantitativer Proxy (KPI) | Begründung |
|---|---|---|---|
| **Wirtschaftlicher Burggraben (Moat)** | Dauerhafter Wettbewerbsvorteil, Preissetzungsmacht | • ROIC 10J-Median & -Minimum<br>• Stabilität der Bruttomarge (Variationskoeffizient)<br>• Stabilität der operativen Marge<br>• ROIC − WACC (Economic Spread) | Ohne Moat werden Überrenditen durch Wettbewerb wegkonkurriert. Dauerhaft hoher ROIC + stabile Margen = Indiz für Preissetzungsmacht. |
| **Verständliches, beständiges Geschäft** | „Circle of Competence", vorhersehbare Erträge | • Umsatz-Volatilität (Std.-Abw. YoY-Wachstum)<br>• Anzahl Verlustjahre in 10J<br>• R²-Wert einer linearen Regression auf log(EPS) bzw. log(FCF) | Vorhersagbarkeit ist Voraussetzung für eine belastbare DCF-Bewertung. |
| **Kompetentes, aktionärsfreundliches Management** | Kluge Kapitalallokation, Ehrlichkeit | • Inkrementeller ROIC (ΔNOPAT / ΔInvestiertes Kapital)<br>• Entwicklung der Aktienanzahl (Buybacks vs. Verwässerung)<br>• Goodwill-Abschreibungen (Indiz für überteuerte Übernahmen)<br>• Accruals Ratio (Gewinnqualität)<br>• Insider-Anteil (optional, Phase 2) | Gutes Management reinvestiert zu hohen Renditen oder gibt Kapital zurück – und verwässert Aktionäre nicht. |
| **Konservative Finanzierung** | Keine Abhängigkeit von Fremdkapital | • Debt-to-Equity<br>• Net Debt / EBITDA<br>• Zinsdeckungsgrad (EBIT / Zinsaufwand) | „Only when the tide goes out do you discover who's been swimming naked." |
| **Cash-Generierung / Owner Earnings** | Echtes, entnehmbares Geld statt Buchgewinn | • FCF-Wachstum (CAGR)<br>• FCF-Konsistenz (Jahre mit positivem FCF)<br>• FCF-Conversion (FCF / Nettogewinn) | Owner Earnings sind die Basis seiner Bewertung (Berkshire-Brief 1986). |
| **Langfristiger Wert & Preis** | Kaufen mit Sicherheitsmarge | • Innerer Wert (DCF auf Owner Earnings)<br>• Margin of Safety<br>• KGV, KBV, FCF-Rendite als Plausibilitäts-Checks | Selbst das beste Unternehmen ist zu einem überhöhten Preis eine schlechte Investition. |

### 1.1.2 Kennzahlen-Definitionen (verbindliche Formeln)

Alle Kennzahlen werden **auf Jahresbasis (Fiscal Year)** und zusätzlich **TTM (Trailing Twelve Months)** berechnet. Für die Qualitätsbewertung zählen die mehrjährigen Werte.

| Kennzahl | Formel | Hinweise |
|---|---|---|
| **NOPAT** | EBIT × (1 − effektiver Steuersatz) | Steuersatz auf [0 %; 35 %] begrenzen; bei Ausreißern 21 % (US) bzw. landesüblicher Satz. |
| **Investiertes Kapital (IC)** | Eigenkapital + verzinsliche Finanzschulden + Leasingverbindlichkeiten − überschüssige Liquidität | Überschüssige Liquidität = Cash − 2 % des Umsatzes (operativer Mindestbestand). Durchschnitt aus Anfangs- und Endbestand. |
| **ROIC** | NOPAT / Ø IC | Kernkennzahl für den Moat. |
| **ROE** | Nettogewinn / Ø Eigenkapital | Nur aussagekräftig in Kombination mit Verschuldungsfilter (ROE lässt sich durch Leverage „aufblähen"). Negatives EK → ROE = n. a., Unternehmen nur über ROIC bewerten. |
| **Debt-to-Equity (D/E)** | (Kurzfristige + langfristige Finanzschulden + Leasing) / Eigenkapital | Bei negativem Eigenkapital (z. B. durch massive Buybacks, etwa bei Markenartiklern) Fallback auf Net Debt / EBITDA. |
| **Net Debt / EBITDA** | (Finanzschulden − Cash) / EBITDA | Ergänzend, robuster bei negativem EK. |
| **Zinsdeckungsgrad** | EBIT / Zinsaufwand | Zinsaufwand ≈ 0 → Wert auf 100 kappen (schuldenfrei). |
| **Free Cash Flow (FCF)** | Operativer Cashflow − Investitionen (CapEx) | |
| **Owner Earnings (vereinfacht)** | Nettogewinn + D&A − Erhaltungs-CapEx ± Δ Working Capital | Erhaltungs-CapEx-Schätzung nach *Greenwald*: CapEx − (Wachstums-CapEx), Wachstums-CapEx ≈ (PP&E/Umsatz) × ΔUmsatz. Für MVP: **FCF als konservativer Proxy**. |
| **FCF-CAGR** | (FCF_t / FCF_{t−n})^(1/n) − 1 | Nur wenn Start- und Endwert > 0; sonst Regressionsansatz (Steigung der linearen Regression über n Jahre / Ø FCF). |
| **KGV (P/E)** | Marktkapitalisierung / Nettogewinn TTM | Zusätzlich *normalisiertes* KGV: Kurs / Ø EPS der letzten 5 Jahre (glättet Zyklen, Shiller-Logik). |
| **KBV (P/B)** | Marktkapitalisierung / Eigenkapital | Bei asset-light Geschäftsmodellen wenig aussagekräftig → nur weiches Kriterium. |
| **FCF-Rendite** | FCF TTM / Enterprise Value | Plausibilitäts-Check gegen das DCF. |
| **Accruals Ratio** | (Nettogewinn − Operativer Cashflow) / Ø Bilanzsumme | Hohe positive Werte = schwache Gewinnqualität. |
| **Bruttomargen-Stabilität** | Standardabweichung / Mittelwert der Bruttomarge über 10 J | Niedriger = stärkerer Moat. |

### 1.1.3 Konkreter Screening-Kriterienkatalog

Das Screening ist **zweistufig**:

1. **Stufe A – Harte Ausschlussfilter (K.-o.-Kriterien):** Wer hier durchfällt, wird nicht weiter betrachtet.
2. **Stufe B – Qualitäts-Score (0–100):** Gewichtete Bewertung zur Rangfolge der Kandidaten.

Anschließend folgt die **Bewertungsstufe (Teil 1.1.4)**.

#### Stufe A – Harte Filter (alle müssen erfüllt sein)

| # | Kategorie | Kriterium | Schwellenwert (Default, konfigurierbar) |
|---|---|---|---|
| A1 | Datenbasis | Historie verfügbarer Jahresabschlüsse | ≥ 8 Jahre (ideal 10) |
| A2 | **Profitabilität** | **ROIC**, Median der letzten 10 Jahre | **≥ 12 %** |
| A3 | **Profitabilität** | **ROIC**, Minimum der letzten 5 Jahre | **≥ 8 %** |
| A4 | **Profitabilität** | **ROE**, Durchschnitt der letzten 10 Jahre | **≥ 15 %** |
| A5 | **Verschuldung** | **Debt-to-Equity** (aktuell) | **≤ 0,5** (Fallback Net Debt/EBITDA ≤ 2,0) |
| A6 | **Verschuldung** | **Zinsdeckungsgrad** (Ø 3 Jahre) | **≥ 8×** |
| A7 | **Cashflow** | Jahre mit positivem **FCF** (von 10) | **≥ 9** |
| A8 | **Cashflow** | **FCF-CAGR** über 10 Jahre | **≥ 5 % p. a.** |
| A9 | **Cashflow** | FCF-Stabilität: max. Rückgang in einem Jahr | **≤ 30 %** (höchstens 1 Ausnahme) |
| A10 | Ertragsqualität | Verlustjahre (Nettogewinn < 0) in 10 J | **0** |
| A11 | Ertragsqualität | Accruals Ratio (Ø 3 J) | **≤ 5 %** |
| A12 | Management | Veränderung der Aktienanzahl über 5 J | **≤ +2 %** (keine nennenswerte Verwässerung) |
| A13 | Liquidität | Ø Tagesumsatz (Handelsvolumen) | ≥ 5 Mio. USD |

#### Stufe B – Qualitäts-Score (Ranking der Kandidaten)

| Faktor | Gewicht | Messung (Perzentil-Rang im Universum, 0–100) |
|---|---|---|
| ROIC-Niveau (10J-Median) | 20 % | höher = besser |
| ROIC-Konstanz (Std.-Abw.) | 10 % | niedriger = besser |
| Bruttomargen-Stabilität | 10 % | niedriger VK = besser |
| FCF-Wachstum (CAGR) | 15 % | höher = besser |
| FCF-Vorhersagbarkeit (R² log-FCF) | 10 % | höher = besser |
| Bilanzstärke (D/E, Zinsdeckung kombiniert) | 15 % | konservativer = besser |
| Inkrementeller ROIC (5 J) | 10 % | höher = besser |
| Kapitalrückgabe (Rückgang Aktienanzahl) | 5 % | höher = besser |
| Gewinnqualität (Accruals, FCF-Conversion) | 5 % | besser = höher |

**Qualitäts-Score ≥ 60** → Unternehmen kommt auf die **„Wonderful Companies"-Liste** (Watchlist).

#### Bewertungs-Plausibilitätsfilter (weich, ergänzend zum DCF)

Buffett hat sich bewusst von reinen Graham-Kennzahlen (niedriges KBV) gelöst. KGV und KBV dienen daher **nicht als Haupttreiber**, sondern als **Sanity-Check gegen Modellfehler** im DCF:

| # | Kriterium | Schwellenwert |
|---|---|---|
| V1 | **KGV** (TTM) | ≤ 25 **und** ≤ eigener 10J-Median-KGV × 1,1 |
| V2 | **Normalisiertes KGV** (Kurs / Ø EPS 5 J) | ≤ 22 |
| V3 | **KBV** | ≤ 5 (nur Warnhinweis bei Überschreitung, kein Ausschluss, da asset-light Unternehmen strukturell hohe KBVs haben) |
| V4 | **FCF-Rendite** (FCF / EV) | ≥ 4 % |

> Ein DCF-Kaufsignal, bei dem V1 **oder** V4 verletzt ist, wird als **„Modellkonflikt"** markiert und nicht automatisch versendet, sondern zur manuellen Prüfung in eine Review-Queue gestellt.

#### Sektor-Ausnahmen

| Sektor | Problem | Behandlung |
|---|---|---|
| Banken, Versicherungen | ROIC/D/E nicht sinnvoll (Fremdkapital ist Rohstoff) | MVP: ausgeschlossen. Phase 2: eigenes Modell (ROE, ROA, Combined Ratio, Tier-1-Quote, P/TBV). |
| REITs | FCF/Gewinn durch Abschreibungen verzerrt | MVP: ausgeschlossen. Phase 2: FFO/AFFO-basiert. |
| Versorger | Reguliert, hohe Verschuldung strukturell | MVP: ausgeschlossen. |
| Rohstoff-/Zykliker | Stark schwankende Erträge | Werden durch A7–A10 meist automatisch ausgefiltert (gewollt). |

### 1.1.4 Margin of Safety & Berechnung des inneren Wertes

#### Konzept

Die **Margin of Safety (Sicherheitsmarge)** – von Benjamin Graham geprägt, von Buffett als „die drei wichtigsten Worte des Investierens" bezeichnet – ist der Abstand zwischen dem geschätzten inneren Wert und dem Marktpreis:

```
Margin of Safety (MoS) = (Innerer Wert − Marktpreis) / Innerer Wert
```

Sie dient als **Puffer gegen Schätzfehler**: Jede Bewertung beruht auf Annahmen über die Zukunft, die falsch sein können. Je größer die MoS, desto mehr darf schiefgehen, ohne dass Kapital dauerhaft verloren geht.

#### Methode: Zweistufiges DCF-Modell auf Basis von Owner Earnings (FCF)

**Schritt 1 – Basis-Cashflow (FCF₀):**
Konservativ normalisiert: `FCF₀ = min(FCF_TTM, Ø FCF der letzten 3 Jahre × (1 + g_hist))`
→ Verhindert, dass ein einmaliges Rekordjahr den Wert aufbläht.

**Schritt 2 – Wachstumsrate Stufe 1 (Jahre 1–10):**

```
g₁ = min( FCF-CAGR_10J,  FCF-CAGR_5J,  ROIC_Median × Reinvestitionsquote_Ø,  15 % )
```

- Die **Fundamentalwachstums-Formel** `g = ROIC × Reinvestitionsquote` stellt sicher, dass Wachstum ökonomisch gedeckt ist.
- Harte Obergrenze 15 %; Untergrenze 0 %.
- **Fade-Mechanismus:** Lineares Abschmelzen von g₁ in Jahr 6–10 auf g₂ (realistischer als ein abrupter Sprung).

**Schritt 3 – Wachstumsrate Stufe 2 (ewige Rente, Terminal Value):**
`g₂ = 2,5 %` (≈ langfristiges nominales BIP-Wachstum, **niemals > Diskontsatz − 5 %-Punkte**).

**Schritt 4 – Diskontierungssatz:**
Buffett verwendet bewusst **keinen CAPM-basierten WACC**, sondern einen festen Mindestrenditeanspruch, orientiert am risikofreien Zins plus Aufschlag.

```
r = max( 10 %,  Rendite 10J-Staatsanleihe + 6 %-Punkte )
```

**Schritt 5 – Barwertberechnung:**

```
                10    FCF₀ · Π(1+gₜ)            FCF₁₀ · (1 + g₂)
   IV_EK  =     Σ    ─────────────────    +    ─────────────────────
               t=1       (1 + r)^t              (r − g₂) · (1 + r)^10

   IV_EK  = IV_operativ + Cash − Finanzschulden − Leasingverbindlichkeiten − Minderheiten
   IV/Aktie = IV_EK / verwässerte Aktienanzahl
```

**Schritt 6 – Szenarioanalyse (Pflicht):**
Drei Szenarien, gewichtet zu einem erwarteten inneren Wert:

| Szenario | g₁ | r | Gewicht |
|---|---|---|---|
| Bear | g₁ × 0,5 | r + 1 %-P. | 25 % |
| Base | g₁ | r | 50 % |
| Bull | min(g₁ × 1,25; 15 %) | r − 0,5 %-P. | 25 % |

→ Für das **Kaufsignal** zählt der **gewichtete Wert**; zusätzlich muss der Kurs ≤ **Bear-Case-Wert** sein (Option, konfigurierbar „strict mode").

**Schritt 7 – Cross-Check mit unabhängigem Modell:**
**Earnings Power Value (EPV, Greenwald):** `EPV = normalisierter NOPAT / r` (Wert ohne Wachstum). Liegt der DCF-Wert > 3 × EPV, wird ein Warnflag gesetzt (Wert hängt übermäßig an Wachstumsannahmen).

**Schritt 8 – Konfidenzmaß:**
`Konfidenz = f(R² der FCF-Regression, Historienlänge, Abweichung DCF vs. EPV)` → Ausgabe als **Hoch / Mittel / Niedrig** in der Telegram-Nachricht.

#### Auslösung durch die Margin of Safety

| Zone | Bedingung | Aktion |
|---|---|---|
| 🟢 **Kaufzone** | MoS **≥ 30 %** (Kurs ≤ 70 % des inneren Wertes) | **Kaufsignal** (sofern alle Filter bestanden) |
| 🟡 **Beobachtungszone** | 15 % ≤ MoS < 30 % | „Annäherungs-Alert" (optional, für Watchlist-Abonnenten) |
| ⚪ **Fair bewertet** | −50 % < MoS < 15 % | Kein Signal; Halten bestehender Positionen |
| 🔴 **Überbewertet** | Kurs > 2 × innerer Wert (MoS ≤ −100 %) | Verkaufssignal-Kriterium (siehe 3.1) |

**Adaptive MoS (Phase 2):** Die geforderte Sicherheitsmarge kann an die Konfidenz gekoppelt werden: Hohe Konfidenz → 25 %, Mittel → 30 %, Niedrig → 40 %.

---

## 1.2 Datenbeschaffung (Data Sourcing)

### 1.2.1 Anforderungen an die Daten

| Anforderung | Warum kritisch |
|---|---|
| **Survivorship-Bias-Freiheit** | Datensätze, die nur heute existierende Unternehmen enthalten, ignorieren Pleiten, Übernahmen und Delistings. Ein Backtest darauf überschätzt die Rendite systematisch (in der Literatur häufig um 1–4 %-Punkte p. a.). Wir benötigen **delistete Unternehmen inkl. ihrer letzten Kurse und Delisting-Renditen**. |
| **Point-in-Time (PIT)** | Die Daten müssen so vorliegen, wie sie **zum damaligen Zeitpunkt bekannt** waren (Veröffentlichungsdatum des Filings, Originalwerte vor späteren Restatements). Ansonsten entsteht **Look-Ahead-Bias**. |
| **Historientiefe** | ≥ 20 Jahre Fundamentaldaten (10 J Lookback für Kennzahlen + ≥ 10 J Backtest-Zeitraum). Ideal ab 1998/2000, um Dotcom-Crash und Finanzkrise abzudecken. |
| **Bereinigte Kurse** | Split- und dividendenbereinigt (Total Return), plus unbereinigte Kurse für die Marktkapitalisierung zum Stichtag. |
| **Historische Index-Zusammensetzung** | Für einen realistischen Universumsfilter (z. B. „war zum Zeitpunkt t im Russell 1000"). |
| **Standardisierung** | Einheitliches Kontenschema über Unternehmen und Jahre (z. B. Umgang mit Leasing nach IFRS 16 / ASC 842). |
| **API & Lizenz** | Saubere REST-API, Python-Zugriff, Lizenz, die **Ableitungen (Signale) an Dritte** erlaubt (Redistribution-Klausel prüfen!). |

### 1.2.2 Anbietervergleich

> ⚠️ **Preise sind Richtwerte (Stand Recherche, ohne Gewähr)** und müssen in Sprint 1 durch Angebotsanfragen verifiziert werden. Insbesondere **kommerzielle Nutzung / Weitergabe abgeleiteter Signale** ist bei fast allen Anbietern ein separater, teurerer Lizenztyp.

| Anbieter | Abdeckung | Survivorship-frei / PIT | API & Python | Kosten (Richtwert) | Bewertung für dieses Projekt |
|---|---|---|---|---|---|
| **Eulerpool** | Global, starker Fokus auch auf Europa/DACH; Fundamentaldaten, Kurse, Schätzungen | Delistete Titel teilweise vorhanden; PIT-Eigenschaften müssen vertraglich/technisch geprüft werden | REST-API mit Dokumentation; kein offizielles Python-SDK → eigener Client nötig | Mittleres Preissegment, API-Zugang i. d. R. höhere Tarifstufe | ✅ **Guter Kandidat für Produktivbetrieb mit EU-Abdeckung**, deutscher Anbieter (Support, DSGVO-Nähe). Für Backtesting PIT-Qualität verifizieren. |
| **Koyfin** | Global, sehr gute Visualisierung, Screener | Für Nutzer-Analyse gedacht | **Keine öffentliche Daten-API** für programmatischen Massenabruf | Abo für Endnutzer | ❌ **Nicht geeignet** als Datenquelle für eine automatisierte Pipeline. Nützlich für das Analysten-Team zur **manuellen Validierung** von Signalen. |
| **TIKR** | Global (basiert auf S&P Capital IQ-Daten), lange Historie | Gute Datenqualität | **Keine offizielle API**; Scraping verstößt gegen die Nutzungsbedingungen | Günstiges Endnutzer-Abo | ❌ **Nicht geeignet** für die Pipeline. Ebenfalls nur als **manuelles Prüfwerkzeug**. |
| **Sharadar (via Nasdaq Data Link)** | US-Aktien (~ 14.000+ Unternehmen inkl. delisteter), ab ca. 1998 | ✅ **Survivorship-bias-frei**, enthält delistete Titel; Dimensionen „as reported" (ARQ/ARY) mit Filing-Datum → PIT-fähig | ✅ Sehr gute Doku, offizielles Python-Paket `nasdaq-data-link`, Bulk-Download | Niedriger bis mittlerer dreistelliger USD-Betrag pro Monat für Core-US-Fundamentals + Kurse; kommerzielle Lizenz teurer | ✅✅ **Empfehlung für Backtesting (US) und MVP.** Bestes Preis-Leistungs-Verhältnis für bias-freie US-Daten. |
| **EODHD (EOD Historical Data)** | Global (> 70 Börsen), Fundamentals, delistete Ticker | Delistete Titel verfügbar; PIT nur eingeschränkt (eher „latest restated") | ✅ Gute Doku, Python-Wrapper vorhanden | Günstig (zweistelliger USD-Betrag/Monat für All-in-One) | ✅ **Kostengünstige Option für Europa/Global** im Produktivbetrieb; für Backtesting nur mit Vorsicht (Restatement-Bias). |
| **Financial Modeling Prep (FMP)** | Global, breite Endpunkt-Palette | Delisted-Liste vorhanden, Datenqualität bei Randwerten schwankend | ✅ Einfache REST-API, gut für Prototyping | Günstig | 🟡 **Gut für Prototyping/Sprint 1**, nicht als alleinige Quelle für Backtesting. |
| **Norgate Data** | US, AU, CA – Kurse | ✅ Exzellent survivorship-frei, **historische Indexmitgliedschaften** | Python-Paket (Windows-gebunden) | Mittel (Jahresabo) | 🟡 Exzellent für **Kurse & Universum**, Fundamentaldaten aber begrenzt. Ergänzung, nicht Ersatz. |
| **CRSP + Compustat (via WRDS)** | US (CRSP), Global (Compustat) | ✅✅ **Goldstandard** der Forschung (Point-in-Time-Snapshots, Delisting-Renditen) | Python über WRDS-Bibliothek | Sehr hoch (fünf- bis sechsstellig p. a.), primär akademisch lizenziert | 🟡 Ideal, aber für ein Startup meist unerschwinglich. Option bei Kooperation mit Hochschule. |
| **Bloomberg / LSEG (Refinitiv) / FactSet / S&P Capital IQ** | Global, institutionell | ✅ PIT-Datenbanken verfügbar | ✅ Professionelle APIs/SDKs | Sehr hoch (Enterprise) | ❌ Für MVP überdimensioniert; relevant erst bei institutioneller Skalierung. |
| **SEC EDGAR XBRL (Company Facts API)** | US, ab ca. 2009 strukturiert | Original-Filings = **inhärent PIT**; delistete Firmen enthalten | ✅ Kostenlos, offene API | **Kostenlos** | 🟡 Wertvolle **kostenlose Validierungsquelle** und Fallback; hoher Normalisierungsaufwand (uneinheitliche XBRL-Tags). |

### 1.2.3 Empfehlung (Entscheidungsvorlage für Sprint 1)

**Hybride Datenstrategie:**

| Zweck | Primärquelle | Sekundär/Validierung |
|---|---|---|
| **Backtesting US** | **Sharadar Core US Fundamentals + Equity Prices** (survivorship-frei, PIT via ARQ-Dimension & `datekey`) | SEC EDGAR XBRL für Stichproben-Abgleich |
| **Produktivbetrieb US** | Sharadar (tägliches Update) | FMP als Failover |
| **Produktivbetrieb Europa (Phase 2)** | **Eulerpool** oder EODHD (Entscheidung nach Datenqualitäts-PoC) | — |
| **Manuelle Signal-Validierung** | Koyfin / TIKR (Analysten-Lizenzen) | — |

**Entscheidungskriterien für den PoC (Spike in Sprint 1)** – gewichtete Scorecard:

| Kriterium | Gewicht |
|---|---|
| Survivorship-Bias-Freiheit & PIT-Fähigkeit | 30 % |
| Datenqualität (Abgleich von 20 Stichproben-Unternehmen × 10 Jahre gegen 10-K) | 25 % |
| Lizenz erlaubt Weitergabe abgeleiteter Signale | 20 % |
| Kosten (TCO 12 Monate) | 15 % |
| API-Doku, Rate Limits, Python-Ergonomie | 10 % |

**Architektonische Absicherung:** Ein **Provider-Adapter-Pattern** (siehe 2.1) entkoppelt die Engine vom Anbieter, sodass ein Wechsel nur einen neuen Adapter erfordert.

---

# Teil 2 – Technische Architektur & Implementierung (Das „Wie")

## 2.1 Systemarchitektur-Entwurf

### 2.1.1 Übersicht

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          SCHEDULER / ORCHESTRIERUNG                             │
│              (APScheduler im MVP → Prefect ab Phase 2)                          │
│   22:00 UTC Kurse │ 06:00 UTC Fundamentals-Delta │ 22:30 UTC Signal-Lauf        │
└────────┬───────────────────────────┬──────────────────────────────┬─────────────┘
         │                           │                              │
         ▼                           ▼                              ▼
┌──────────────────┐      ┌──────────────────────────┐     ┌────────────────────────┐
│ (1) DATEN-       │      │ (2) SCREENING- &         │     │ (3) TELEGRAM-          │
│ INGESTION        │      │ SIGNAL-ENGINE            │     │ NOTIFICATION-SERVICE   │
│                  │      │                          │     │                        │
│ ┌──────────────┐ │      │ ┌──────────────────────┐ │     │ ┌────────────────────┐ │
│ │Provider-     │ │      │ │ Metrics Calculator   │ │     │ │ Outbox-Poller      │ │
│ │Adapter       │ │      │ │ (ROIC, ROE, FCF …)   │ │     │ │ (liest signals     │ │
│ │ ├ Sharadar   │ │      │ └──────────┬───────────┘ │     │ │  mit status=NEW)   │ │
│ │ ├ Eulerpool  │ │      │            ▼             │     │ └─────────┬──────────┘ │
│ │ ├ FMP        │ │      │ ┌──────────────────────┐ │     │           ▼            │
│ │ └ EDGAR      │ │      │ │ Screener             │ │     │ ┌────────────────────┐ │
│ └──────┬───────┘ │      │ │ (Filter A, Score B)  │ │     │ │ Message Renderer   │ │
│        ▼         │      │ └──────────┬───────────┘ │     │ │ (Jinja2 → HTML)    │ │
│ ┌──────────────┐ │      │            ▼             │     │ │ + Disclaimer       │ │
│ │Validierung   │ │      │ ┌──────────────────────┐ │     │ └─────────┬──────────┘ │
│ │(pydantic,    │ │      │ │ Valuation (DCF, EPV, │ │     │           ▼            │
│ │ Plausibilität│ │      │ │ Szenarien)           │ │     │ ┌────────────────────┐ │
│ │ & Ausreißer) │ │      │ └──────────┬───────────┘ │     │ │ Rate-Limited Sender│ │
│ └──────┬───────┘ │      │            ▼             │     │ │ (≤ 25 msg/s,       │ │
│        ▼         │      │ ┌──────────────────────┐ │     │ │  Retry, 429-Handl.)│ │
│ ┌──────────────┐ │      │ │ Signal Generator     │ │     │ └─────────┬──────────┘ │
│ │Normalisierung│ │      │ │ (State Machine,      │ │     │           │            │
│ │(Kontenschema,│ │      │ │  Hysterese, Dedup)   │ │     │ ┌─────────┴──────────┐ │
│ │ Währung, PIT)│ │      │ └──────────┬───────────┘ │     │ │ Bot-Command-Handler│ │
│ └──────┬───────┘ │      │            │             │     │ │ /start /subscribe  │ │
└────────┼─────────┘      └────────────┼─────────────┘     │ │ /info /watchlist … │ │
         │                             │                   │ └────────────────────┘ │
         ▼                             ▼                   └───────────┬────────────┘
┌─────────────────────────────────────────────────────────────────────┴────────────┐
│                     (4) PostgreSQL 16  (Schemas: raw | core | analytics | bot)    │
└──────────────────────────────────────────────────────────────────────────────────┘
         ▲                                                             │
         │                                                             ▼
  Finanzdaten-API(s)                                         Telegram Bot API
                                                           (api.telegram.org)

  Querschnitt: Logging (structlog) · Metriken (Prometheus) · Fehler (Sentry) · Secrets (.env/Vault)
  Offline:     Backtesting-Modul (nutzt dieselbe Engine-Bibliothek, liest PIT-Daten)
```

**Architekturprinzipien:**

- **Modularer Monolith als Startpunkt:** Ein gemeinsames Python-Package (`moatmargin`) mit klaren Sub-Modulen; deploybar als **3 Container** (ingestion-worker, engine-worker, telegram-bot). Kein Overhead echter Microservices, aber spätere Trennung möglich.
- **Kommunikation über die Datenbank (Outbox-Pattern):** Die Engine schreibt Signale in `analytics.signals`; der Bot-Service liest neue Signale und markiert sie als versendet. Kein Message-Broker im MVP nötig → einfacher Betrieb, transaktionale Sicherheit.
- **Reine Funktionen in der Engine:** Kennzahlen- und DCF-Berechnungen sind seiteneffektfrei (`DataFrame in → DataFrame out`) und damit **identisch im Live-Betrieb und im Backtest** nutzbar. Das ist die wichtigste Maßnahme gegen „Backtest/Live-Drift".
- **Idempotenz:** Jeder Job ist wiederholbar (Upserts, Run-IDs), ohne Duplikate zu erzeugen.
- **Reproduzierbarkeit:** Jedes Signal speichert die `engine_version`, die `config_hash` und die Input-Datenstände (`as_of_date`).

### 2.1.2 Modul 1 – Daten-Ingestion

| Aspekt | Spezifikation |
|---|---|
| **Aufgabe** | Abruf, Validierung, Normalisierung und Persistierung von Stammdaten, Fundamentaldaten, Kursen, Corporate Actions, Zinssätzen (Diskontsatz) und Wechselkursen. |
| **Provider-Adapter** | Abstrakte Klasse `FundamentalsProvider` mit Methoden `list_universe(as_of)`, `get_financials(ticker, since)`, `get_prices(tickers, start, end)`, `get_corporate_actions(...)`. Pro Anbieter eine Implementierung. |
| **Ablauf** | 1. **Extract:** async HTTP (httpx) mit Retry/Backoff (tenacity), Rate-Limit-Throttling. 2. **Land:** Rohantwort unverändert als JSONB in `raw.api_responses` (Audit, Re-Processing ohne erneute API-Kosten). 3. **Validate:** pydantic-Modelle + Plausibilitätsregeln (Bilanzsumme = Passiva ± 1 %, keine negativen Umsätze, Sprünge > 10× markieren). 4. **Normalize:** Mapping auf internes Kontenschema, Währungsumrechnung in Berichtswährung + USD, Kennzeichnung `filing_date` (PIT). 5. **Load:** Upsert in `core.*`-Tabellen. |
| **Inkrementell** | Täglicher Delta-Abruf über `last_updated`-Filter des Anbieters; vollständiger Re-Sync wöchentlich am Wochenende. |
| **Datenqualitäts-Report** | Nach jedem Lauf: Anzahl neuer Filings, Validierungsfehler, fehlende Kurse → in `ops.ingestion_runs` + Alert bei Schwellenwertüberschreitung. |

### 2.1.3 Modul 2 – Screening- & Signal-Engine

| Komponente | Verantwortung |
|---|---|
| `metrics/` | Berechnung aller Kennzahlen aus 1.1.2 je Unternehmen und Geschäftsjahr → `analytics.metrics_annual`. |
| `screening/` | Anwendung der harten Filter (Stufe A) und des Qualitäts-Scores (Stufe B) → `analytics.screening_results`. Konfiguration via YAML (`config/strategy.yaml`), versioniert. |
| `valuation/` | DCF (3 Szenarien), EPV, Konfidenz → `analytics.valuations`. |
| `signals/` | **Zustandsautomat** je Unternehmen (siehe 3.1.4), erzeugt Signale nur bei **Zustandswechsel** → `analytics.signals`. |
| `explain/` | Erzeugt pro Signal eine strukturierte Begründung (welche Kriterien erfüllt, Kennzahlenwerte) als JSONB – Basis für die Telegram-Nachricht und für Nachvollziehbarkeit. |

### 2.1.4 Modul 3 – Telegram-Notification-Service

| Aspekt | Spezifikation |
|---|---|
| **Bot-Erstellung** | Via **@BotFather**: `/newbot` → Name & Username vergeben → **Token** sicher speichern (Secret, nie im Repo). Anschließend `/setdescription`, `/setabouttext`, `/setuserpic`, `/setcommands` (Befehlsliste, s. u.), `/setprivacy` (für Gruppen: enabled). |
| **Bibliothek** | `python-telegram-bot` v21+ (asyncio-basiert, `Application`, `JobQueue`). |
| **Betriebsmodus** | MVP: **Long Polling** (keine öffentliche URL nötig). Produktion: **Webhook** hinter Reverse Proxy (Caddy/Traefik, TLS) mit `secret_token`-Prüfung. |
| **Versand** | Outbox-Poller alle 60 s: liest `analytics.signals WHERE status='NEW'`, rendert Nachricht, versendet an alle passenden Abonnenten (`bot.subscriptions`), protokolliert in `bot.deliveries`. |
| **Rate Limits** | Telegram erlaubt ca. 30 Nachrichten/s global und ca. 1 Nachricht/s pro Chat (Gruppen: ca. 20/min). → Token-Bucket mit 25 msg/s, Behandlung von `RetryAfter` (HTTP 429), Retry bei Netzwerkfehlern, Dead-Letter nach 5 Fehlversuchen. Nutzer, die den Bot blockiert haben (`Forbidden`), werden automatisch deaktiviert. |
| **Befehle** | `/start` (Onboarding + Disclaimer-Akzeptanz), `/subscribe [buy\|sell\|watch\|all]`, `/unsubscribe`, `/watchlist` (aktuelle Kandidaten), `/info <TICKER>` (Kennzahlen-Steckbrief), `/signals` (letzte 10 Signale), `/methodik` (Erklärung der Strategie), `/disclaimer`, `/settings` (Sprache, Märkte, stille Stunden), `/deletedata` (DSGVO-Löschung). |
| **Kanal-Option** | Zusätzlich Broadcast in einen **Telegram-Channel** möglich (ein Versand statt N Einzelnachrichten → skaliert besser). |

### 2.1.5 Modul 4 – Datenbankschema (PostgreSQL)

**Schemas:** `raw` (Rohdaten), `core` (bereinigte Stammdaten & Fundamentals), `analytics` (Kennzahlen, Bewertungen, Signale), `bot` (Nutzer & Versand), `ops` (Betrieb).

```
┌──────────────┐ 1   n ┌─────────────────────┐        ┌──────────────────┐
│ core.        │──────▶│ core.financial_      │        │ core.prices_     │
│ companies    │       │ statements           │        │ daily            │
│              │──────────────────────────────────────▶│                  │
└──────┬───────┘       └─────────────────────┘        └──────────────────┘
       │ 1
       │ n
┌──────▼───────────┐   ┌──────────────────────┐   ┌───────────────────┐
│ analytics.       │   │ analytics.           │   │ analytics.        │
│ metrics_annual   │   │ valuations           │──▶│ signals           │
└──────────────────┘   └──────────────────────┘   └─────────┬─────────┘
                                                            │ 1
                                                            │ n
                        ┌───────────────────┐   ┌───────────▼─────────┐
                        │ bot.users         │──▶│ bot.deliveries      │
                        │  └ subscriptions  │   └─────────────────────┘
                        └───────────────────┘
```

```sql
-- =========================================================
-- Schema-Entwurf v1 (wird in Sprint 1 per Alembic migriert)
-- =========================================================
CREATE SCHEMA IF NOT EXISTS raw;
CREATE SCHEMA IF NOT EXISTS core;
CREATE SCHEMA IF NOT EXISTS analytics;
CREATE SCHEMA IF NOT EXISTS bot;
CREATE SCHEMA IF NOT EXISTS ops;

-- ---------- RAW: unveränderte API-Antworten ----------
CREATE TABLE raw.api_responses (
    id              BIGSERIAL PRIMARY KEY,
    provider        TEXT        NOT NULL,
    endpoint        TEXT        NOT NULL,
    request_params  JSONB       NOT NULL,
    payload         JSONB       NOT NULL,
    fetched_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    run_id          UUID        NOT NULL
);

-- ---------- CORE: Stammdaten ----------
CREATE TABLE core.companies (
    company_id      SERIAL PRIMARY KEY,
    provider_id     TEXT        NOT NULL,           -- permanente ID des Anbieters (nicht Ticker!)
    ticker          TEXT        NOT NULL,
    isin            CHAR(12),
    name            TEXT        NOT NULL,
    exchange        TEXT,
    country         CHAR(2),
    currency        CHAR(3)     NOT NULL,
    sector          TEXT,
    industry        TEXT,
    gics_code       TEXT,
    listed_date     DATE,
    delisted_date   DATE,                           -- NULL = aktiv; essenziell gegen Survivorship-Bias
    delisting_reason TEXT,                          -- bankruptcy | acquisition | other
    is_active       BOOLEAN GENERATED ALWAYS AS (delisted_date IS NULL) STORED,
    UNIQUE (provider_id)
);

-- Tickerwechsel historisieren (Ticker sind nicht stabil!)
CREATE TABLE core.ticker_history (
    company_id      INT  REFERENCES core.companies,
    ticker          TEXT NOT NULL,
    valid_from      DATE NOT NULL,
    valid_to        DATE,
    PRIMARY KEY (company_id, valid_from)
);

-- ---------- CORE: Fundamentaldaten (Point-in-Time) ----------
CREATE TABLE core.financial_statements (
    statement_id        BIGSERIAL PRIMARY KEY,
    company_id          INT         NOT NULL REFERENCES core.companies,
    period_type         TEXT        NOT NULL CHECK (period_type IN ('FY','Q','TTM')),
    fiscal_year         SMALLINT    NOT NULL,
    fiscal_period       TEXT        NOT NULL,       -- FY, Q1..Q4
    period_end_date     DATE        NOT NULL,
    filing_date         DATE        NOT NULL,       -- Datum der Veröffentlichung -> PIT-Schlüssel
    is_restated         BOOLEAN     NOT NULL DEFAULT false,
    currency            CHAR(3)     NOT NULL,
    -- Gewinn- und Verlustrechnung
    revenue             NUMERIC(20,2),
    gross_profit        NUMERIC(20,2),
    ebit                NUMERIC(20,2),
    ebitda              NUMERIC(20,2),
    interest_expense    NUMERIC(20,2),
    income_tax          NUMERIC(20,2),
    pretax_income       NUMERIC(20,2),
    net_income          NUMERIC(20,2),
    eps_diluted         NUMERIC(14,4),
    shares_diluted      NUMERIC(20,0),
    d_and_a             NUMERIC(20,2),
    -- Bilanz
    total_assets        NUMERIC(20,2),
    total_equity        NUMERIC(20,2),
    cash_and_equiv      NUMERIC(20,2),
    short_term_debt     NUMERIC(20,2),
    long_term_debt      NUMERIC(20,2),
    lease_liabilities   NUMERIC(20,2),
    goodwill            NUMERIC(20,2),
    ppe_net             NUMERIC(20,2),
    working_capital     NUMERIC(20,2),
    minority_interest   NUMERIC(20,2),
    -- Kapitalflussrechnung
    operating_cf        NUMERIC(20,2),
    capex               NUMERIC(20,2),
    dividends_paid      NUMERIC(20,2),
    share_buybacks      NUMERIC(20,2),
    goodwill_impairment NUMERIC(20,2),
    source_provider     TEXT        NOT NULL,
    ingested_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (company_id, period_type, fiscal_period, fiscal_year, filing_date)
);
CREATE INDEX ix_fs_pit ON core.financial_statements (company_id, filing_date);

-- ---------- CORE: Kurse ----------
CREATE TABLE core.prices_daily (
    company_id      INT     NOT NULL REFERENCES core.companies,
    trade_date      DATE    NOT NULL,
    open            NUMERIC(14,4),
    high            NUMERIC(14,4),
    low             NUMERIC(14,4),
    close           NUMERIC(14,4) NOT NULL,         -- unbereinigt (für Marktkapitalisierung)
    adj_close       NUMERIC(14,4) NOT NULL,         -- split- & dividendenbereinigt (für Renditen)
    volume          BIGINT,
    shares_outstanding NUMERIC(20,0),
    market_cap      NUMERIC(22,2),
    PRIMARY KEY (company_id, trade_date)
);
-- Optional: TimescaleDB-Hypertable bei > 100 Mio. Zeilen

CREATE TABLE core.corporate_actions (
    company_id      INT  REFERENCES core.companies,
    action_date     DATE NOT NULL,
    action_type     TEXT NOT NULL,                  -- split | dividend | spinoff | delisting
    value           NUMERIC(18,6),
    PRIMARY KEY (company_id, action_date, action_type)
);

CREATE TABLE core.macro_rates (
    rate_date       DATE NOT NULL,
    series          TEXT NOT NULL,                  -- z. B. US10Y, DE10Y
    value           NUMERIC(8,5) NOT NULL,
    PRIMARY KEY (rate_date, series)
);

CREATE TABLE core.fx_rates (
    rate_date       DATE    NOT NULL,
    base_ccy        CHAR(3) NOT NULL,
    quote_ccy       CHAR(3) NOT NULL,
    rate            NUMERIC(18,8) NOT NULL,
    PRIMARY KEY (rate_date, base_ccy, quote_ccy)
);

-- ---------- ANALYTICS: Kennzahlen ----------
CREATE TABLE analytics.metrics_annual (
    company_id          INT      NOT NULL REFERENCES core.companies,
    fiscal_year         SMALLINT NOT NULL,
    as_of_date          DATE     NOT NULL,           -- PIT: ab wann war die Kennzahl bekannt
    roic                NUMERIC(10,5),
    roe                 NUMERIC(10,5),
    debt_to_equity      NUMERIC(10,4),
    net_debt_ebitda     NUMERIC(10,4),
    interest_coverage   NUMERIC(10,2),
    fcf                 NUMERIC(20,2),
    fcf_margin          NUMERIC(10,5),
    gross_margin        NUMERIC(10,5),
    operating_margin    NUMERIC(10,5),
    accruals_ratio      NUMERIC(10,5),
    incremental_roic    NUMERIC(10,5),
    share_count_change  NUMERIC(10,5),
    engine_version      TEXT     NOT NULL,
    PRIMARY KEY (company_id, fiscal_year, as_of_date)
);

CREATE TABLE analytics.screening_results (
    run_id              UUID     NOT NULL,
    company_id          INT      NOT NULL REFERENCES core.companies,
    as_of_date          DATE     NOT NULL,
    passed_hard_filters BOOLEAN  NOT NULL,
    failed_criteria     TEXT[],                      -- z. B. {A5,A7}
    quality_score       NUMERIC(5,2),
    factor_scores       JSONB,                       -- Einzelscores je Faktor
    config_hash         CHAR(64) NOT NULL,
    PRIMARY KEY (run_id, company_id)
);

CREATE TABLE analytics.valuations (
    valuation_id        BIGSERIAL PRIMARY KEY,
    company_id          INT      NOT NULL REFERENCES core.companies,
    as_of_date          DATE     NOT NULL,
    method              TEXT     NOT NULL,           -- DCF_2STAGE | EPV
    iv_bear             NUMERIC(14,4),
    iv_base             NUMERIC(14,4),
    iv_bull             NUMERIC(14,4),
    iv_weighted         NUMERIC(14,4) NOT NULL,
    price               NUMERIC(14,4) NOT NULL,
    margin_of_safety    NUMERIC(8,5)  NOT NULL,
    discount_rate       NUMERIC(6,4)  NOT NULL,
    growth_stage1       NUMERIC(6,4)  NOT NULL,
    growth_terminal     NUMERIC(6,4)  NOT NULL,
    confidence          TEXT CHECK (confidence IN ('HIGH','MEDIUM','LOW')),
    assumptions         JSONB    NOT NULL,           -- vollständige Inputs für Reproduzierbarkeit
    engine_version      TEXT     NOT NULL,
    UNIQUE (company_id, as_of_date, method)
);

CREATE TYPE analytics.signal_type   AS ENUM ('BUY','SELL','WATCH','HOLD_REVIEW');
CREATE TYPE analytics.signal_status AS ENUM ('NEW','REVIEW','APPROVED','SENT','SUPPRESSED','FAILED');

CREATE TABLE analytics.signals (
    signal_id           BIGSERIAL PRIMARY KEY,
    company_id          INT      NOT NULL REFERENCES core.companies,
    signal_type         analytics.signal_type   NOT NULL,
    signal_reason       TEXT[]   NOT NULL,           -- z. B. {MOS_30} oder {SELL_OVERVALUED_100}
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    as_of_date          DATE     NOT NULL,
    price_at_signal     NUMERIC(14,4) NOT NULL,
    intrinsic_value     NUMERIC(14,4) NOT NULL,
    margin_of_safety    NUMERIC(8,5)  NOT NULL,
    quality_score       NUMERIC(5,2),
    valuation_id        BIGINT REFERENCES analytics.valuations,
    explanation         JSONB    NOT NULL,           -- strukturierte Begründung
    status              analytics.signal_status NOT NULL DEFAULT 'NEW',
    engine_version      TEXT     NOT NULL,
    config_hash         CHAR(64) NOT NULL
);
-- Deduplizierung: max. ein Signal pro Unternehmen, Typ und Tag
CREATE UNIQUE INDEX ux_signal_dedup ON analytics.signals (company_id, signal_type, as_of_date);

-- Zustandsautomat je Unternehmen (Hysterese)
CREATE TABLE analytics.company_signal_state (
    company_id          INT PRIMARY KEY REFERENCES core.companies,
    state               TEXT NOT NULL,               -- NEUTRAL | WATCH | BUY_ACTIVE | SELL_ACTIVE
    since               DATE NOT NULL,
    last_signal_id      BIGINT REFERENCES analytics.signals
);

-- ---------- BOT: Nutzer & Versand ----------
CREATE TABLE bot.users (
    user_id             BIGSERIAL PRIMARY KEY,
    telegram_chat_id    BIGINT   NOT NULL UNIQUE,
    language            CHAR(2)  NOT NULL DEFAULT 'de',
    disclaimer_accepted_at TIMESTAMPTZ,              -- Pflicht vor erstem Signal
    disclaimer_version  TEXT,
    is_active           BOOLEAN  NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deactivated_at      TIMESTAMPTZ
);
-- Hinweis: bewusst KEIN Speichern von Name/Username (Datensparsamkeit, DSGVO)

CREATE TABLE bot.subscriptions (
    user_id             BIGINT REFERENCES bot.users ON DELETE CASCADE,
    signal_type         analytics.signal_type NOT NULL,
    market              TEXT NOT NULL DEFAULT 'US',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, signal_type, market)
);

CREATE TABLE bot.deliveries (
    delivery_id         BIGSERIAL PRIMARY KEY,
    signal_id           BIGINT NOT NULL REFERENCES analytics.signals,
    user_id             BIGINT NOT NULL REFERENCES bot.users ON DELETE CASCADE,
    status              TEXT   NOT NULL,             -- SENT | FAILED | BLOCKED
    telegram_message_id BIGINT,
    attempts            SMALLINT NOT NULL DEFAULT 0,
    last_error          TEXT,
    sent_at             TIMESTAMPTZ,
    UNIQUE (signal_id, user_id)                      -- Idempotenz: nie doppelt senden
);

-- ---------- OPS ----------
CREATE TABLE ops.job_runs (
    run_id              UUID PRIMARY KEY,
    job_name            TEXT NOT NULL,
    started_at          TIMESTAMPTZ NOT NULL,
    finished_at         TIMESTAMPTZ,
    status              TEXT NOT NULL,
    stats               JSONB
);
```

**Wichtige Designentscheidungen im Schema:**

- **`provider_id` statt Ticker als Schlüssel:** Ticker werden recycelt und wechseln; ohne stabile ID entstehen falsche Zeitreihen.
- **`filing_date` + `as_of_date`:** Ermöglichen Abfragen „Was wusste man am Tag X?" → Grundvoraussetzung für ein lookahead-freies Backtesting.
- **`delisted_date`:** Delistete Unternehmen werden **niemals gelöscht**.
- **`assumptions` / `explanation` als JSONB:** Volle Nachvollziehbarkeit jedes Signals (Audit, Regulatorik, Debugging).

## 2.2 Technologie-Stack-Empfehlung

| Ebene | Technologie | Begründung |
|---|---|---|
| **Sprache** | **Python 3.12** | De-facto-Standard für Quant-Analysen; reifes Ökosystem; 3.12 mit deutlichen Performance-Verbesserungen und guter Typisierung. |
| **Datenanalyse** | **pandas 2.x** (PyArrow-Backend), **NumPy** | Standard für tabellarische Finanzdaten; Arrow-Backend spart Speicher. Optional **Polars** für Backtests mit großen Kursdatenmengen. |
| **Datenbankzugriff** | **SQLAlchemy 2.0** (ORM + Core), **psycopg 3**, **Alembic** | Typisierte Modelle, Bulk-Upserts über Core, versionierte Migrationen. |
| **HTTP / API** | **httpx** (async) + **tenacity** (Retry/Backoff) + **aiolimiter** | Moderne async-API, HTTP/2, saubere Timeouts. (aiohttp ist gleichwertig; httpx bietet zusätzlich eine identische Sync-API für Skripte/Tests.) |
| **Validierung & Config** | **pydantic v2**, **pydantic-settings**, YAML-Strategiekonfiguration | Schema-Validierung von API-Daten; typsichere Konfiguration aus Umgebungsvariablen. |
| **Telegram** | **python-telegram-bot v21+** | Asynchron, aktiv gepflegt, vollständige Bot-API-Abdeckung inkl. JobQueue, Rate-Limiter (`AIORateLimiter`), Webhook-Support. |
| **Templating** | **Jinja2** | Nachrichtenvorlagen getrennt vom Code; mehrsprachig (de/en). |
| **Scheduling** | **APScheduler** (MVP) → **Prefect 3** (ab Phase 2) | APScheduler: minimal, kein Zusatzdienst. Prefect: Observability, Retries, Abhängigkeiten zwischen Jobs, wenn Pipeline wächst. |
| **Backtesting** | Eigene **vektorisierte Engine** auf pandas (nutzt dieselben `metrics`/`valuation`-Module); **quantstats** für Reporting | Fertige Frameworks (Backtrader, Zipline) sind kurs-/tradingorientiert und PIT-Fundamentaldaten-unfreundlich; eine schlanke Eigenentwicklung garantiert Identität von Live- und Backtest-Logik. |
| **Datenbank** | **PostgreSQL 16** (optional **TimescaleDB**-Extension für Kurse) | ACID, JSONB, Window Functions für Zeitreihen-Kennzahlen, Partitionierung; reif und kostenlos. |
| **Containerisierung** | **Docker** + **Docker Compose** (MVP) | Reproduzierbare Umgebungen dev = prod; 3 App-Container + DB. |
| **Hosting** | **Hetzner Cloud** oder **DigitalOcean (Region Frankfurt)**; Alternative **AWS eu-central-1** (ECS Fargate + RDS) | MVP: 1 VM (4 vCPU, 8–16 GB RAM) + verwaltete DB oder DB-Container mit Backups – Kosten gering. **EU-Region** wegen DSGVO. AWS sinnvoll, sobald Managed Services/Skalierung wichtiger sind als Kosten. |
| **CI/CD** | **GitHub Actions** | Lint, Typcheck, Tests, Docker-Build, Push in Registry (GHCR), Deployment per SSH/Compose bzw. ECS. |
| **Code-Qualität** | **ruff** (Lint + Format), **mypy** (strict für `engine`), **pre-commit** | Schnell, einheitlich. |
| **Tests** | **pytest**, **pytest-asyncio**, **hypothesis** (Property-based für Kennzahlen), **testcontainers** (echte Postgres-Instanz in Tests) | Finanzformeln brauchen Edge-Case-Abdeckung (negatives EK, Null-Zinsen …). |
| **Observability** | **structlog** (JSON-Logs), **Sentry** (Fehler), **Prometheus + Grafana** (Job-Laufzeiten, Signalanzahl, Versandquote), **Healthchecks.io** (Cron-Überwachung) | Stille Fehler (z. B. Ingestion bricht ab, keine Signale mehr) müssen sofort auffallen. |
| **Secrets** | `.env` nur lokal; in Prod **Docker Secrets** bzw. **AWS Secrets Manager / Doppler** | Bot-Token & API-Keys niemals im Repo. |
| **Paketverwaltung** | **uv** | Sehr schnelle, reproduzierbare Abhängigkeitsauflösung mit Lockfile. |

### Repository-Struktur (Vorschlag)

```
moatmargin/
├── pyproject.toml
├── uv.lock
├── docker-compose.yml
├── docker/
│   ├── ingestion.Dockerfile
│   ├── engine.Dockerfile
│   └── bot.Dockerfile
├── config/
│   ├── strategy.yaml            # Schwellenwerte, Gewichte, MoS (versioniert!)
│   └── logging.yaml
├── migrations/                  # Alembic
├── src/moatmargin/
│   ├── common/                  # settings, db session, logging, types
│   ├── ingestion/
│   │   ├── providers/           # base.py, sharadar.py, eulerpool.py, fmp.py, edgar.py
│   │   ├── validation.py
│   │   ├── normalization.py
│   │   └── jobs.py
│   ├── engine/
│   │   ├── metrics/             # profitability.py, leverage.py, cashflow.py, quality.py
│   │   ├── screening/           # filters.py, scoring.py
│   │   ├── valuation/           # dcf.py, epv.py, scenarios.py, confidence.py
│   │   ├── signals/             # state_machine.py, rules.py, explain.py
│   │   └── jobs.py
│   ├── backtest/                # universe.py, portfolio.py, runner.py, report.py
│   └── bot/
│       ├── app.py               # Application, Handlers
│       ├── handlers/            # start.py, subscribe.py, info.py, ...
│       ├── outbox.py
│       └── templates/           # buy_de.html.j2, sell_de.html.j2, disclaimer_de.txt
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/                # Golden-Files: echte 10-K-Daten ausgewählter Firmen
└── notebooks/                   # Exploration (nicht produktiv)
```

---

# Teil 3 – Signalgenerierung & Telegram-Bot (Der „Output")

## 3.1 Definition der Signale

### 3.1.1 Kaufsignal 🟢

Ein **Kaufsignal** wird erzeugt, wenn **alle** folgenden Bedingungen am Bewertungsstichtag erfüllt sind:

| # | Bedingung | Regel |
|---|---|---|
| K1 | **Qualität** | Unternehmen besteht **alle harten Filter A1–A13** |
| K2 | **Qualitäts-Score** | Score **≥ 60** |
| K3 | **Margin of Safety** | Aktueller Kurs liegt **mindestens 30 % unter dem gewichteten inneren Wert** (MoS ≥ 30 %) |
| K4 | **Bestätigung** | MoS ≥ 30 % an **mindestens 3 aufeinanderfolgenden Handelstagen** (filtert Kursausreißer/Datenfehler) |
| K5 | **Plausibilität** | Bewertungs-Checks V1 (KGV) und V4 (FCF-Rendite) erfüllt – sonst Status `REVIEW` statt `NEW` |
| K6 | **Aktualität** | Letztes Filing ist **≤ 15 Monate** alt; Kursdaten ≤ 2 Handelstage alt |
| K7 | **Keine Datenwarnung** | Keine offenen Validierungsfehler für dieses Unternehmen |
| K8 | **Zustand** | Unternehmen ist **nicht** bereits im Zustand `BUY_ACTIVE` (keine Wiederholungen) |

> **Formal:** `BUY ⇔ K1 ∧ K2 ∧ K3 ∧ K4 ∧ K5 ∧ K6 ∧ K7 ∧ K8`

### 3.1.2 Verkaufssignal 🔴

Buffett verkauft selten („Our favorite holding period is forever"). Verkaufssignale sind daher **bewusst restriktiv** und unterscheiden **drei Kategorien** – jedes Signal nennt die auslösende Kategorie explizit:

| # | Kategorie | Bedingung | Begründung |
|---|---|---|---|
| **S1** | **Fundamentale Verschlechterung („These gebrochen")** | **Mindestens zwei** der folgenden Punkte in **zwei aufeinanderfolgenden Geschäftsjahren** (Nachhaltigkeit statt Einmaleffekt):<br>• ROIC < 10 % **oder** Rückgang des ROIC um > 40 % ggü. 10J-Median<br>• FCF negativ **oder** FCF-Rückgang > 30 % ggü. 3J-Durchschnitt<br>• Debt-to-Equity > 1,0 **oder** Zinsdeckungsgrad < 4×<br>• Bruttomarge sinkt um > 5 %-Punkte ggü. 5J-Durchschnitt (Moat-Erosion)<br>• Verwässerung > 5 % p. a. | Der Burggraben erodiert – der ursprüngliche Kaufgrund existiert nicht mehr. Wichtigste und „Buffett-konformste" Verkaufsregel. |
| **S2** | **Extreme Überbewertung** | Marktpreis **> 200 % des inneren Wertes** (Kurs übersteigt IV um > 100 %) an **≥ 10 aufeinanderfolgenden Handelstagen** | Selbst Buffett hat bei Exzessen verkauft. Die hohe Schwelle verhindert, dass gute Unternehmen zu früh verkauft werden. |
| **S3** | **Bilanz-/Governance-Alarm (sofort)** | • Testat verweigert / eingeschränkt, Bilanzrestatement wegen Unregelmäßigkeiten<br>• Zinsdeckungsgrad < 2× (Insolvenzrisiko)<br>• Goodwill-Abschreibung > 20 % des Eigenkapitals in einem Jahr | Ereignisgetriebene Warnung; verlangt sofortige Prüfung. Wird als `HOLD_REVIEW` mit hoher Priorität versendet, nicht als automatisches „Verkaufen". |
| *S4 (optional, Phase 2)* | *Opportunitätskosten* | *Position ist fair bewertet (MoS < 0 %) und ein neues Kaufsignal mit MoS > 40 % liegt im selben Sektor vor* | *Kapitalumschichtung in bessere Gelegenheit – nur für Portfolio-Feature relevant.* |

> **Formal:** `SELL ⇔ (S1 ∨ S2 ∨ S3) ∧ Zustand ∈ {BUY_ACTIVE, WATCH}`
> Verkaufssignale werden nur für Unternehmen erzeugt, für die zuvor ein Kaufsignal oder Watchlist-Eintrag bestand (das System „verfolgt" seine Empfehlungen).

### 3.1.3 Watchlist-Signal 🟡 (ergänzend)

Unternehmen besteht K1 + K2, aber 15 % ≤ MoS < 30 %. → Optionale Benachrichtigung „Nähert sich der Kaufzone". Erhöht den Nutzwert, da echte Kaufsignale **selten** sind (realistisch: wenige pro Quartal, gehäuft in Marktkorrekturen).

### 3.1.4 Signal-Zustandsautomat (verhindert „Flackern")

```
                 Filter A+B bestanden & 15% ≤ MoS < 30%
     ┌──────────┐ ─────────────────────────────────────▶ ┌──────────┐
     │ NEUTRAL  │                                        │  WATCH   │
     └──────────┘ ◀───────────────────────────────────── └────┬─────┘
          ▲          Filter verletzt ODER MoS < 10%           │ MoS ≥ 30% (3 Tage) & K1–K8
          │          (Hysterese: Austritt erst < 10%)         ▼
          │                                             ┌────────────┐
          │      Filter verletzt (1 Jahr) & MoS < 0%    │ BUY_ACTIVE │──┐
          ├──────────────────────────────────────────── └─────┬──────┘  │ MoS fällt < 30%:
          │                                                   │         │ KEIN neues Signal
          │                                 S1 ∨ S2 ∨ S3      ▼         │ (Position halten)
          │                                             ┌────────────┐◀─┘
          └──────────── nach 180 Tagen Cooldown ─────── │SELL_ACTIVE │
                                                        └────────────┘
```

- **Hysterese:** Eintritt in die Kaufzone bei MoS ≥ 30 %, Rückfall nach NEUTRAL erst bei MoS < 10 %.
- **Cooldown:** Nach einem Verkaufssignal 180 Tage kein neues Kaufsignal für dasselbe Unternehmen (außer MoS ≥ 50 %).
- **Kein „Verkaufen", nur weil die MoS schrumpft:** Ein Kaufsignal bei MoS 35 %, das auf MoS 10 % steigt, ist ein Erfolg, kein Verkaufsgrund.

## 3.2 Gestaltung der Telegram-Nachricht

**Gestaltungsprinzipien:** Wichtigste Information zuerst (Signal, Unternehmen, MoS) · Zahlen statt Adjektive · Begründung in 3–5 Stichpunkten · max. ca. 20 Zeilen (mobil lesbar) · **Disclaimer in jeder Nachricht** · Parse-Mode **HTML** (robuster als MarkdownV2, das viele Sonderzeichen escapen muss) · Inline-Buttons für Details.

### 3.2.1 Kaufsignal (exaktes Format)

```
🟢 KAUFSIGNAL · Value-Screener

🏢 Musterfirma Inc. (MSTR) · NYSE
🏷 Sektor: Konsumgüter

💰 Kurs:            84,20 USD
📐 Innerer Wert:   128,50 USD  (Spanne 97–151)
🛡 Sicherheitsmarge: 34,5 %  ✅ (Ziel ≥ 30 %)
🎯 Modell-Konfidenz: Hoch

📊 Warum dieses Unternehmen?
• ROIC Ø 10 J: 21,4 %  (min. 16,8 %)
• ROE Ø 10 J: 27,1 %
• FCF-Wachstum: 9,2 % p. a., 10/10 Jahre positiv
• Debt/Equity: 0,28 · Zinsdeckung: 24×
• KGV: 16,3 (10J-Median 21,0) · KBV: 3,1

⭐ Qualitäts-Score: 78/100

🗓 Datenstand: 10.12.2026 (Schlusskurs) · Filing: 10-K FY2026
🆔 Signal #2026-1210-0042

⚠️ Keine Anlageberatung. Datengestütztes, automatisiertes
Signal ohne Berücksichtigung Ihrer persönlichen Situation.
Totalverlust möglich. /disclaimer

[📈 Details] [🧮 DCF-Annahmen] [🔕 Ticker stummschalten]
```

*(Werte sind illustrativ, „Musterfirma Inc." ist ein fiktives Unternehmen.)*

**Jinja2-Template (HTML-Parse-Mode) – Auszug `buy_de.html.j2`:**

```jinja
🟢 <b>KAUFSIGNAL</b> · Value-Screener

🏢 <b>{{ c.name | e }} ({{ c.ticker }})</b> · {{ c.exchange }}
🏷 Sektor: {{ c.sector | e }}

💰 Kurs: <code>{{ s.price | money(c.currency) }}</code>
📐 Innerer Wert: <code>{{ v.iv_weighted | money(c.currency) }}</code> (Spanne {{ v.iv_bear | num0 }}–{{ v.iv_bull | num0 }})
🛡 Sicherheitsmarge: <b>{{ s.mos | pct1 }}</b> ✅ (Ziel ≥ {{ cfg.mos_buy | pct0 }})
🎯 Modell-Konfidenz: {{ v.confidence | confidence_de }}

📊 <b>Warum dieses Unternehmen?</b>
{% for line in explanation.highlights %}• {{ line | e }}
{% endfor %}
⭐ Qualitäts-Score: <b>{{ s.quality_score | int }}/100</b>

🗓 Datenstand: {{ s.as_of_date | date_de }} · Filing: {{ explanation.filing_ref }}
🆔 Signal #{{ s.public_id }}

<i>{{ disclaimer_short }}</i>
```

### 3.2.2 Verkaufssignal (exaktes Format)

```
🔴 VERKAUFSSIGNAL · Value-Screener

🏢 Musterfirma Inc. (MSTR) · NYSE
📌 Auslöser: S1 – Fundamentale Verschlechterung (These gebrochen)

💰 Kurs:          91,10 USD
📐 Innerer Wert: 79,40 USD  (zuvor 128,50 USD)
📉 Bewertung:    15 % über innerem Wert

🔍 Was hat sich verändert? (2 Geschäftsjahre in Folge)
• ROIC: 21,4 % → 8,9 %  ❌
• FCF: −38 % ggü. 3J-Durchschnitt  ❌
• Bruttomarge: −6,2 %-Punkte  ❌
• Debt/Equity: 0,28 → 0,61  ⚠️

🔗 Ursprüngliches Kaufsignal: #2025-0314-0007 (14.03.2025, 62,30 USD)
🗓 Datenstand: 10.12.2026

⚠️ Keine Anlageberatung. Datengestütztes, automatisiertes
Signal ohne Berücksichtigung Ihrer persönlichen Situation.
Totalverlust möglich. /disclaimer
```

### 3.2.3 Watchlist-Alert (Kurzformat)

```
🟡 WATCHLIST · Musterfirma Inc. (MSTR)
Sicherheitsmarge 22,1 % – nähert sich der Kaufzone (≥ 30 %).
Kurs 99,80 USD · Innerer Wert 128,10 USD · Score 78/100
⚠️ Keine Anlageberatung. /disclaimer
```

### 3.2.4 Onboarding-Flow (`/start`)

1. Begrüßung + Kurzbeschreibung der Methodik (3 Sätze).
2. **Vollständiger Risikohinweis** (siehe 4.2) mit Inline-Button **„✅ Ich habe den Risikohinweis gelesen und akzeptiere ihn"**.
3. Erst nach Bestätigung: Abo-Auswahl (Kauf / Verkauf / Watchlist / Alle). Zeitstempel und Disclaimer-Version werden in `bot.users` gespeichert.
4. Bei jeder Änderung des Disclaimers (neue Version) → erneute Bestätigung erforderlich, bevor weitere Signale zugestellt werden.

---

# Teil 4 – Validierung, Testing & Risikomanagement (Die „Qualitätssicherung")

## 4.1 Backtesting-Strategie

### 4.1.1 Zielsetzung

Das Backtesting soll **nicht** die Parameter mit der höchsten historischen Rendite finden (das wäre **Overfitting**), sondern eine einzige Frage beantworten:

> **Hätte die regelbasierte Buffett-Logik über verschiedene Marktphasen hinweg robust eine risikoadjustierte Mehrrendite bzw. ein besseres Verlustprofil gegenüber dem Markt geliefert – und ist dieses Ergebnis stabil gegenüber vernünftigen Parameteränderungen?**

### 4.1.2 Grundregeln gegen Verzerrungen

| Bias | Gegenmaßnahme |
|---|---|
| **Survivorship-Bias** | Ausschließlich die in 1.2 identifizierten **survivorship-freien Datensätze** (Sharadar inkl. delisteter Titel). Universum wird **zu jedem Rebalancing-Zeitpunkt neu** gebildet aus allen damals gelisteten Unternehmen. Delistete Positionen erhalten ihre **tatsächliche Delisting-Rendite** (bei Insolvenz konservativ −100 %, falls kein letzter Kurs verfügbar; bei Übernahme der Übernahmepreis). |
| **Look-Ahead-Bias** | Fundamentaldaten werden erst ab `filing_date` verwendet (+ 1 Handelstag Puffer). Fehlt das Filing-Datum: Periodenende + **90 Tage** (10-K) bzw. + 45 Tage (10-Q). Kurse: Signal am Schlusskurs Tag t, Ausführung zum **Eröffnungskurs Tag t+1**. Zinssätze für den Diskontsatz nur bis Tag t. |
| **Restatement-Bias** | Verwendung der **„as reported"**-Werte (nicht nachträglich korrigiert). |
| **Data-Snooping / Overfitting** | Parameter (Schwellenwerte) werden **vor** dem Backtest aus der Literatur/Buffett-Logik festgelegt (dieses Dokument) und **eingefroren**. Out-of-Sample-Holdout bleibt bis zum Schluss unangetastet. |
| **Transaktionskosten** | 10 Basispunkte Kommission+Spread pro Trade (Large Caps), 25 bps für Mid Caps; Slippage-Sensitivität mit 2× Kosten. |
| **Liquidität / Kapazität** | Nur Titel mit ausreichendem Handelsvolumen (A13); Positionsgröße ≤ 1 % des Ø Tagesvolumens. |

### 4.1.3 Prozess (Schritt für Schritt)

```
 1. Datenaufbereitung  ──▶  2. PIT-Universum je Monat  ──▶  3. Engine (identischer Code wie Live)
                                                                     │
 6. Robustheitstests   ◀──  5. Performance-Analyse     ◀──  4. Portfolio-Simulation
        │
        ▼
 7. Out-of-Sample-Validierung  ──▶  8. Go/No-Go-Entscheidung
```

1. **Datenaufbereitung:** Laden der Historie ab 1998; Datenqualitätschecks; Stichprobenabgleich gegen Original-10-K.
2. **PIT-Universum:** Monatlich: alle zu diesem Zeitpunkt gelisteten US-Aktien > 2 Mrd. USD (inflationsbereinigt), ohne ausgeschlossene Sektoren.
3. **Engine-Lauf:** Für jeden Monatsultimo werden Kennzahlen, Score, DCF und Signale **mit exakt dem Produktionscode** berechnet (`engine` als Bibliothek).
4. **Portfolio-Simulation (Regelwerk):**
   - Kauf bei BUY-Signal, Verkauf bei SELL-Signal (S1/S2/S3).
   - Gleichgewichtung, max. 25 Positionen, max. 25 % pro Sektor; nicht investiertes Kapital in kurzlaufenden Staatsanleihen (T-Bills).
   - Variante B: „Buy & Hold forever" (nie verkaufen) als Referenz für die Wirksamkeit der Verkaufsregeln.
5. **Performance-Analyse** – Kennzahlen im Vergleich zu **S&P 500 Total Return**, **gleichgewichtetem Universum** und **Value-Faktor-Index**:

| Kategorie | Metriken |
|---|---|
| Rendite | CAGR, kumulierte Rendite, rollierende 5-Jahres-Renditen |
| Risiko | Volatilität, **Maximum Drawdown**, Drawdown-Dauer, Downside Capture Ratio |
| Risikoadjustiert | Sharpe Ratio, Sortino Ratio, Calmar Ratio, Information Ratio |
| Signalqualität | **Trefferquote** (Anteil Kaufsignale mit positiver Überrendite nach 1/3/5 J), Ø Überrendite je Signal, Anzahl Signale p. a. |
| Faktor-Exposure | Regression gegen Fama-French-5-Faktoren + Momentum → Ist das Alpha nur verstecktes Value-/Quality-Beta? |
| Umsetzbarkeit | Turnover p. a., Haltedauer Ø, Kosten-Drag |

6. **Robustheitstests (Kern der Validierung):**
   - **Sub-Perioden:** Dotcom-Crash (2000–2002), Finanzkrise (2007–2009), Value-Durststrecke (2017–2020), Covid-Crash (2020), Zinswende (2022). Strategie sollte **in Abschwüngen weniger verlieren** – das ist die zentrale Erwartung an Buffett-Logik.
   - **Parameter-Sensitivität:** Variation jeder Schwelle um ±20 % (z. B. MoS 25/30/35 %, ROIC 10/12/14 %). Darstellung als **Heatmap**. Ein robustes Ergebnis zeigt eine **„Hochebene"**, keinen „Gipfel".
   - **Walk-Forward-Analyse:** Rollierende Fenster (z. B. 10 J Kalibrierung / 3 J Test).
   - **Bootstrap / Monte Carlo:** Resampling der Signale zur Schätzung von Konfidenzintervallen der Überrendite.
   - **Deflated Sharpe Ratio** (Bailey & López de Prado) unter Berücksichtigung der Anzahl getesteter Varianten.
   - **Rebalancing-Datum-Varianz:** Monatsultimo vs. Monatsmitte (Ergebnis darf nicht vom Stichtag abhängen).
7. **Out-of-Sample:** Holdout-Zeitraum (z. B. 2020–2025) wird **einmalig** am Ende ausgewertet. Danach: **Paper-Trading** (Live-Signale ohne Nutzerversand) über mindestens **3 Monate**.
8. **Go/No-Go-Kriterien (Vorschlag):**
   - Max. Drawdown ≤ Benchmark-Drawdown in mind. 3 von 5 Krisenphasen.
   - Sharpe ≥ Benchmark über den Gesamtzeitraum **und** im Out-of-Sample.
   - Ergebnis bleibt bei ±20 % Parametervariation positiv.
   - Ø Kaufsignal-Überrendite nach 3 Jahren > 0 mit statistischer Signifikanz (p < 0,10).
   - **Wichtig:** Ein „No-Go" ist ein legitimes Ergebnis. Dann werden Kriterien überarbeitet – mit neuem Holdout.

### 4.1.4 Weitere Teststrategie (Software)

| Ebene | Inhalt | Werkzeug |
|---|---|---|
| **Unit-Tests** | Jede Kennzahlenformel inkl. Edge Cases (negatives EK, Zinsaufwand 0, FCF-Vorzeichenwechsel, fehlende Jahre) | pytest, hypothesis |
| **Golden-File-Tests** | 10 reale Referenzunternehmen: Kennzahlen werden gegen manuell aus 10-K berechnete Werte geprüft (Toleranz 0,5 %) | pytest + Fixtures |
| **DCF-Tests** | Analytische Testfälle (z. B. konstantes Wachstum → Gordon-Growth-Formel muss exakt reproduziert werden) | pytest |
| **Integrationstests** | Ingestion → DB → Engine → Signal mit Testcontainer-Postgres und gemockter Provider-API | testcontainers, respx |
| **Bot-Tests** | Rendering aller Templates (Länge < 4.096 Zeichen, HTML valide), Handler-Logik, Rate-Limiter | pytest-asyncio |
| **Data-Quality-Tests** | Laufende Checks in Produktion (Vollständigkeit, Ausreißer, Aktualität) | eigene Checks / Great Expectations (Phase 2) |
| **Regressionstests** | Bei jeder Engine-Änderung: Backtest-Kennzahlen vs. letzter freigegebener Version; Abweichungen > Schwelle blockieren den Merge | CI-Job |

### 4.1.5 Risikoregister (Projekt)

| Risiko | Wahrscheinl. | Auswirkung | Gegenmaßnahme |
|---|---|---|---|
| Lizenz erlaubt keine Weitergabe abgeleiteter Signale | Mittel | Hoch | Lizenzprüfung als Sprint-1-Aufgabe; schriftliche Bestätigung des Anbieters |
| **Regulatorische Einstufung** als Anlageberatung / Anlageempfehlung | Mittel | **Sehr hoch** | Rechtsgutachten vor Launch (s. 4.2.3) |
| Datenfehler erzeugt falsches Kaufsignal | Mittel | Hoch | Validierung, K4/K5/K7, Review-Queue, Kill-Switch |
| Backtest zeigt keine Robustheit | Mittel | Hoch | Go/No-Go-Gate vor Nutzerversand; ehrliche Kommunikation |
| Zu wenige Signale (Nutzer verlieren Interesse) | Hoch | Mittel | Watchlist-Alerts, `/info`, Wochenreport, Ausweitung auf Europa |
| Anbieter-Ausfall / API-Änderung | Mittel | Mittel | Adapter-Pattern, Failover-Provider, Raw-Layer |
| Bot-Token-Leak | Niedrig | Hoch | Secret-Management, Token-Rotation via BotFather (`/revoke`) |

## 4.2 Risikomanagement & Disclaimer

### 4.2.1 Vollständiger Risikohinweis (bei `/start`, `/disclaimer` und auf der Methodik-Seite)

> **⚠️ WICHTIGER RISIKOHINWEIS – BITTE VOLLSTÄNDIG LESEN**
>
> Dieser Bot stellt **ausschließlich automatisiert erzeugte, datengestützte Signale** auf Grundlage eines regelbasierten Bewertungsmodells zur Verfügung, das sich an öffentlich bekannten Prinzipien des Value Investings orientiert. Er steht in **keiner Verbindung zu Warren Buffett oder Berkshire Hathaway**.
>
> **Die Signale stellen keine Anlageberatung, keine Anlageempfehlung im Sinne einer persönlichen Empfehlung und keine Aufforderung zum Kauf oder Verkauf von Wertpapieren dar.** Ihre persönlichen finanziellen Verhältnisse, Anlageziele, Ihr Anlagehorizont, Ihre Risikobereitschaft und Ihre Erfahrung werden **nicht** berücksichtigt.
>
> Die Berechnungen beruhen auf Daten Dritter, die **fehlerhaft, unvollständig oder verspätet** sein können, sowie auf Modellannahmen (z. B. Wachstums- und Diskontierungsraten), die sich als **falsch** erweisen können. Ein berechneter „innerer Wert" ist eine **Schätzung, keine Tatsache**.
>
> **Wertentwicklungen der Vergangenheit und Backtest-Ergebnisse sind kein verlässlicher Indikator für zukünftige Ergebnisse.** Investitionen in Aktien sind mit erheblichen Risiken verbunden, **bis hin zum Totalverlust des eingesetzten Kapitals**.
>
> Treffen Sie Anlageentscheidungen ausschließlich auf Grundlage eigener Prüfung und ziehen Sie gegebenenfalls eine **unabhängige, qualifizierte Anlageberatung** hinzu. Eine Haftung für Verluste, die aus der Nutzung der Signale entstehen, ist – soweit gesetzlich zulässig – ausgeschlossen.
>
> Die Betreiber und an der Entwicklung beteiligte Personen können selbst Positionen in den genannten Wertpapieren halten. *(Konkrete Interessenkonflikt-Offenlegung je nach Rechtsgutachten.)*

### 4.2.2 Kurz-Disclaimer (Pflicht in **jeder** Bot-Nachricht)

```
⚠️ Keine Anlageberatung. Datengestütztes, automatisiertes Signal ohne
Berücksichtigung Ihrer persönlichen Situation. Totalverlust möglich. /disclaimer
```

**Technische Durchsetzung:** Der Disclaimer wird **nicht** im Template selbst gepflegt, sondern vom `MessageRenderer` zwingend angehängt. Ein Unit-Test stellt sicher, dass **keine** ausgehende Nachricht (Signal, `/info`, `/watchlist`, Fehlermeldung mit Inhalt) ohne Disclaimer-Footer erzeugt werden kann.

### 4.2.3 Regulatorische & operative Schutzmaßnahmen

| Maßnahme | Beschreibung |
|---|---|
| **Rechtsgutachten (Pflicht vor öffentlichem Launch)** | Prüfung durch eine auf Kapitalmarktrecht spezialisierte Kanzlei: Fällt der Dienst unter **Anlageberatung** (§ 2 Abs. 8 Nr. 10 WpHG / § 1 Abs. 1a KWG, Erlaubnispflicht nach § 32 KWG bzw. WpIG)? Gelten Pflichten für **Anlageempfehlungen nach Art. 20 MAR** (Darstellung, Offenlegung von Interessenkonflikten)? Ist eine Bezahlversion zulässig? Ergebnis bestimmt Disclaimer-Endfassung und Geschäftsmodell. |
| **Keine Personalisierung** | Signale sind für alle Abonnenten identisch; keine Abfrage persönlicher Finanzdaten; keine individuellen Positionsgrößen-Empfehlungen. |
| **Transparenz** | Öffentliche Methodik-Seite; jedes Signal nennt Annahmen und Datenstand. |
| **Kill-Switch** | Feature-Flag `SIGNALS_ENABLED`; Admin-Befehl `/admin_pause` (nur für Admin-Chat-IDs) stoppt sofort jeden Versand. |
| **Vier-Augen-Prinzip (Startphase)** | In den ersten 3 Monaten nach Launch: Kaufsignale gehen in Status `REVIEW` und werden von einem Analysten (z. B. per Abgleich mit Koyfin/TIKR) freigegeben. |
| **Korrekturprozess** | Fehlerhaftes Signal → Korrektur-Nachricht an alle Empfänger (über `bot.deliveries` nachvollziehbar) + Post-Mortem. |
| **DSGVO** | Datensparsamkeit (nur `chat_id`, Sprache, Abos); Datenschutzerklärung; `/deletedata`; Hosting in der EU; Auftragsverarbeitungsverträge mit Hostern. |
| **Audit-Trail** | Jedes Signal ist über `engine_version`, `config_hash`, `assumptions` reproduzierbar. |

---

# Teil 5 – Projektorganisation, Roadmap & Sprint 1

## 5.1 Team & Rollen (Vorschlag)

| Rolle | FTE | Verantwortung |
|---|---|---|
| Product Owner | 0,5 | Backlog, Priorisierung, Abnahme, Stakeholder (Compliance) |
| Quant-Analyst / Financial Engineer | 1,0 | Kennzahlen-Definitionen, DCF, Backtest-Design, Golden Files |
| Backend-/Data-Engineer | 1,5 | Ingestion, Datenmodell, Engine-Implementierung, Performance |
| Bot-/DevOps-Engineer | 0,5–1,0 | Telegram-Service, CI/CD, Docker, Hosting, Monitoring |
| Compliance / Rechtsberatung (extern) | punktuell | Rechtsgutachten, Disclaimer, DSGVO |

## 5.2 Roadmap (2-Wochen-Sprints)

| Phase | Sprints | Ziel / Ergebnis | Meilenstein |
|---|---|---|---|
| **0 – Setup & Entscheidungen** | Sprint 1 | Repo, CI, DB-Schema, Datenanbieter-PoC, Bot-Skelett, erste Kennzahlen | **M1:** Datenanbieter entschieden, „Walking Skeleton" läuft end-to-end |
| **1 – Kern-Engine** | Sprint 2–3 | Alle Kennzahlen, Screening A+B, DCF/EPV, Golden-File-Tests | **M2:** Engine liefert reproduzierbare Watchlist für das US-Universum |
| **2 – Signale & Bot** | Sprint 4 | Zustandsautomat, Signal-Generator, Templates, Onboarding, Abos, Outbox | **M3:** Interne Alpha – Team erhält echte Signale |
| **3 – Backtesting** | Sprint 5–6 | PIT-Backtester, Robustheitstests, Report | **M4: Go/No-Go-Gate** |
| **4 – Härtung & Compliance** | Sprint 7 | Monitoring, Kill-Switch, Review-Queue, Rechtsgutachten eingearbeitet, Lasttest | **M5:** Closed Beta (≤ 50 Nutzer), Paper-Trading-Phase |
| **5 – Launch** | Sprint 8 | Webhook-Betrieb, Methodik-Seite, Datenschutz, öffentlicher Start | **M6:** Public Launch |
| **6 – Ausbau** | danach | Europa/DACH (Eulerpool/EODHD), Finanzwerte-Modell, adaptive MoS, Wochenreport, Web-Dashboard | — |

## 5.3 Sprint 1 – Direkt umsetzbarer Startpunkt

**Sprint-Ziel:** *„Ein Walking Skeleton läuft end-to-end: Für 10 Referenzunternehmen werden echte Fundamentaldaten abgerufen, in PostgreSQL gespeichert, ROIC/ROE/D/E/Zinsdeckung/FCF-CAGR berechnet, und ein Test-Telegram-Bot sendet auf `/info <TICKER>` einen Kennzahlen-Steckbrief inkl. Disclaimer. Die Entscheidung für den Datenanbieter ist getroffen."*

**Dauer:** 2 Wochen · **Kapazität (Annahme):** ca. 40 Story Points

### Sprint-1-Backlog

| ID | User Story / Aufgabe | Akzeptanzkriterien | SP | Owner |
|---|---|---|---|---|
| **S1-01** | *Als Entwickler möchte ich ein lauffähiges Repository mit Projektstruktur, damit alle sofort produktiv arbeiten können.* | • Struktur gemäß 2.2 angelegt, `uv` + `pyproject.toml`<br>• ruff, mypy, pytest, pre-commit konfiguriert<br>• GitHub-Actions-Pipeline: Lint → Typecheck → Test grün<br>• README mit Setup-Anleitung | 3 | DevOps |
| **S1-02** | *Als Entwickler möchte ich eine lokale Umgebung per `docker compose up`.* | • Services: `postgres:16`, `ingestion`, `engine`, `bot`<br>• `.env.example` ohne echte Secrets<br>• Healthchecks für DB | 3 | DevOps |
| **S1-03** | *Als Data Engineer möchte ich das DB-Schema v1 als Alembic-Migration.* | • Schemas `raw`, `core`, `analytics`, `bot`, `ops` gemäß 2.1.5 (mind. `companies`, `financial_statements`, `prices_daily`, `metrics_annual`, `signals`, `users`, `subscriptions`, `deliveries`)<br>• `alembic upgrade head` / `downgrade` funktionieren in CI | 5 | Backend |
| **S1-04** | **Spike:** *Als PO möchte ich eine fundierte Entscheidung für den Datenanbieter.* | • Testzugänge Sharadar, Eulerpool, EODHD, FMP beantragt<br>• Scorecard gemäß 1.2.3 ausgefüllt<br>• Datenqualitäts-Abgleich für 10 Referenzunternehmen × 5 Jahre gegen 10-K<br>• **Lizenzfrage „Weitergabe abgeleiteter Signale" schriftlich geklärt**<br>• Architecture Decision Record (ADR-001) im Repo | 8 | Quant + PO |
| **S1-05** | *Als Data Engineer möchte ich ein Provider-Interface und einen ersten Adapter, damit Fundamentaldaten automatisiert geladen werden.* | • Abstrakte Klasse `FundamentalsProvider`<br>• Adapter für den PoC-Favoriten (Default: Sharadar)<br>• Rohdaten landen in `raw.api_responses`, normalisierte Daten in `core.*`<br>• Retry/Backoff, Rate-Limit-Handling, idempotente Upserts<br>• Integrationstest mit gemockter API | 8 | Backend |
| **S1-06** | *Als Quant möchte ich die Kernkennzahlen als getestete, reine Funktionen.* | • ROIC, ROE, D/E (inkl. Fallback Net Debt/EBITDA), Zinsdeckungsgrad, FCF, FCF-CAGR gemäß 1.1.2<br>• Edge Cases (negatives EK, Zinsen = 0, negativer Start-FCF) abgedeckt<br>• **Golden-File-Test** für mind. 3 Referenzunternehmen (Toleranz 0,5 %)<br>• Ergebnisse in `analytics.metrics_annual` | 8 | Quant + Backend |
| **S1-07** | *Als Nutzer möchte ich mit einem Telegram-Bot interagieren können.* | • Test-Bot via @BotFather erstellt, Token als Secret hinterlegt<br>• `/start` zeigt Begrüßung + vollständigen Disclaimer + Akzeptanz-Button; Akzeptanz wird gespeichert<br>• `/info <TICKER>` liefert Kennzahlen-Steckbrief aus der DB<br>• `/disclaimer` funktioniert<br>• **Jede** Nachricht enthält den Kurz-Disclaimer (Unit-Test) | 5 | Bot |
| **S1-08** | *Als PO möchte ich, dass die Strategie-Parameter versioniert und konfigurierbar sind.* | • `config/strategy.yaml` mit allen Schwellenwerten aus 1.1.3 / 3.1<br>• pydantic-Validierung, `config_hash` wird berechnet | 2 | Backend |
| **S1-09** | *Als PO möchte ich das rechtliche Risiko frühzeitig adressieren.* | • Anfrage an Fachkanzlei für Kapitalmarktrecht versendet (Fragenkatalog aus 4.2.3)<br>• Disclaimer v0.1 im Repo (`bot/templates/disclaimer_de.txt`) | 1 | PO |

**Summe: 43 SP** (leicht über Kapazität → S1-08 und S1-09 sind bei Engpass in Sprint 2 verschiebbar, S1-04 hat höchste Priorität).

### Definition of Done (gilt für alle Stories)

- [ ] Code im Main-Branch über Pull Request mit mindestens einem Review gemergt
- [ ] CI grün (ruff, mypy, pytest); Testabdeckung der `engine` ≥ 90 %
- [ ] Keine Secrets im Code oder in der Git-Historie
- [ ] Öffentliche Funktionen mit Docstrings; Finanzformeln mit Quellenangabe/Formel im Docstring
- [ ] Alembic-Migrationen vorwärts **und** rückwärts getestet
- [ ] Jede nutzerseitige Bot-Ausgabe enthält den Disclaimer
- [ ] Relevante Entscheidungen als ADR dokumentiert

### Sprint-1-Zeremonien & Artefakte

| Termin | Inhalt |
|---|---|
| Tag 1 | Sprint Planning (dieses Dokument als Grundlage), Zugänge beantragen (Datenanbieter, Hosting, BotFather) |
| Täglich | 15-min Daily |
| Tag 5 | Zwischenstand Daten-PoC → Vorentscheidung Anbieter |
| Tag 9 | Sprint Review: Live-Demo `/info AAPL` (o. ä.) im Test-Bot; ADR-001 vorstellen |
| Tag 10 | Retrospektive; Refinement Sprint 2 (Screening A+B, DCF) |

### Offene Entscheidungen für den PO (bis Ende Sprint 1)

1. Datenanbieter (ADR-001) und Budgetfreigabe.
2. Hosting: Hetzner/DigitalOcean (günstig, einfach) vs. AWS (Managed Services).
3. Geschäftsmodell (kostenlos / Freemium / Abo) – beeinflusst Lizenz- und Regulierungsfragen.
4. Startuniversum: nur US oder direkt US + DACH.

---

## Anhang

### A. Beispiel `config/strategy.yaml`

```yaml
version: "1.0.0"
universe:
  markets: [US]
  min_market_cap_usd: 2_000_000_000
  min_avg_daily_value_usd: 5_000_000
  excluded_sectors: [Financials, Real Estate, Utilities]

hard_filters:
  min_history_years: 8
  roic_median_10y_min: 0.12
  roic_min_5y_min: 0.08
  roe_avg_10y_min: 0.15
  debt_to_equity_max: 0.5
  net_debt_ebitda_max_fallback: 2.0
  interest_coverage_min: 8.0
  fcf_positive_years_min: 9        # von 10
  fcf_cagr_10y_min: 0.05
  fcf_max_yearly_drop: 0.30
  loss_years_max: 0
  accruals_ratio_max: 0.05
  share_count_change_5y_max: 0.02

quality_score:
  min_score: 60
  weights:
    roic_level: 0.20
    roic_stability: 0.10
    gross_margin_stability: 0.10
    fcf_growth: 0.15
    fcf_predictability: 0.10
    balance_sheet: 0.15
    incremental_roic: 0.10
    capital_return: 0.05
    earnings_quality: 0.05

valuation:
  method: DCF_2STAGE
  years_stage1: 10
  fade_start_year: 6
  growth_cap: 0.15
  terminal_growth: 0.025
  discount_rate_floor: 0.10
  discount_rate_spread_over_10y: 0.06
  scenarios:
    bear: {growth_mult: 0.5, rate_add: 0.01, weight: 0.25}
    base: {growth_mult: 1.0, rate_add: 0.0,  weight: 0.50}
    bull: {growth_mult: 1.25, rate_add: -0.005, weight: 0.25}
  epv_crosscheck_max_ratio: 3.0

signals:
  buy:
    margin_of_safety_min: 0.30
    confirmation_days: 3
    max_filing_age_months: 15
    sanity:
      pe_max: 25
      fcf_yield_min: 0.04
  watch:
    margin_of_safety_min: 0.15
    exit_below: 0.10
  sell:
    overvaluation_price_to_iv: 2.0
    overvaluation_confirmation_days: 10
    deterioration_min_conditions: 2
    deterioration_consecutive_years: 2
    cooldown_days: 180
```

### B. Glossar

| Begriff | Erklärung |
|---|---|
| **ROIC** | Return on Invested Capital – Rendite auf das gesamte im operativen Geschäft gebundene Kapital. |
| **ROE** | Return on Equity – Eigenkapitalrendite. |
| **FCF** | Free Cash Flow – operativer Cashflow abzüglich Investitionen. |
| **Owner Earnings** | Buffetts Konzept des Gewinns, der Eigentümern tatsächlich zur Verfügung steht. |
| **DCF** | Discounted Cash Flow – Barwert zukünftiger Zahlungsströme. |
| **EPV** | Earnings Power Value – Wert der heutigen nachhaltigen Ertragskraft ohne Wachstum. |
| **MoS** | Margin of Safety – Sicherheitsmarge zwischen innerem Wert und Preis. |
| **PIT** | Point-in-Time – Daten so, wie sie zum jeweiligen historischen Zeitpunkt bekannt waren. |
| **Survivorship-Bias** | Verzerrung durch ausschließliche Betrachtung heute noch existierender Unternehmen. |
| **Look-Ahead-Bias** | Verzerrung durch Verwendung von Informationen, die zum Entscheidungszeitpunkt noch nicht verfügbar waren. |
| **Hysterese** | Unterschiedliche Ein- und Austrittsschwellen, um ständiges Hin- und Herspringen von Signalen zu verhindern. |
| **ADR** | Architecture Decision Record – dokumentierte Architekturentscheidung. |

### C. Literatur & Quellen zur Methodik

- Berkshire Hathaway, Aktionärsbriefe (insb. 1986: „Owner Earnings"; 1992: Wachstum & Wert)
- B. Graham: *The Intelligent Investor* (Kap. 20: „Margin of Safety")
- B. Greenwald et al.: *Value Investing: From Graham to Buffett and Beyond* (EPV, Erhaltungs-CapEx)
- A. Frazzini, D. Kabiller, L. H. Pedersen: *Buffett's Alpha* (Financial Analysts Journal, 2018) – Quality, Low-Risk und Leverage als Erklärung von Buffetts Rendite
- M. López de Prado: *Advances in Financial Machine Learning* (Backtest-Overfitting, Deflated Sharpe Ratio)
- A. Damodaran: *Investment Valuation* (DCF, Fundamentalwachstum g = ROIC × Reinvestitionsquote)

---

*Dieses Dokument ist ein lebendes Artefakt. Änderungen an Strategie-Parametern erfolgen ausschließlich über Pull Requests auf `config/strategy.yaml` und werden mit einer neuen Versionsnummer sowie einem erneuten Backtest-Regressionslauf dokumentiert.*
