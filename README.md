# Credit Risk Portfolio Analysis – CreditMetrics Model

A comprehensive credit risk analysis using the CreditMetrics framework to evaluate a portfolio of three bonds. The project focuses on simulating credit migrations and defaults to estimate potential losses at a high confidence level. Implemented in R.

## Repository Contents
* `CreditMetrics.Rmd` – Source code of the analysis in R Markdown (simulation, bond valuation, and risk measures).
* `CreditMetrics.html` – The generated, ready-to-read report with full results and visualizations.
* `dane_cm.xlsx` – The input dataset containing the transition matrix, yield curves, and recovery rates.

## Main Results
The simulation of 10,000 scenarios for a diversified portfolio (A, B, and CCC rated bonds) yielded the following risk estimates at the **99.9%** confidence level:
* **Credit VaR:** Approximately 57,443 PLN – representing the maximum unexpected loss relative to the expected portfolio value.
* **Expected Shortfall (ES):** Approximately 59,752 PLN – avarage loss in 0,1% worst scenarios.

The analysis confirms the significant impact of asset correlation on the "fat tails" of the loss distribution. A comparative study showed that assuming zero correlation (perfect diversification) reduces the VaR significantly, highlighting the importance of systemic risk in credit portfolios.

## Technologies
* R (MASS, dplyr, knitr)
* R Markdown

---

# Analiza ryzyka kredytowego portfela – Model CreditMetrics

Kompleksowa analiza ryzyka kredytowego z wykorzystaniem modelu CreditMetrics dla portfela składającego się z trzech obligacji. Projekt skupia się na symulacji migracji ratingowych oraz upadłości w celu oszacowania potencjalnych strat na wysokim poziomie ufności. Zrealizowany w języku R.

## Zawartość repozytorium
* `CreditMetrics.Rmd` – Kod źródłowy analizy w formacie R Markdown (obliczenia, wycena obligacji i miary ryzyka).
* `CreditMetrics.html` – Wygenerowany, gotowy do odczytu raport z pełnymi wynikami i wizualizacjami.
* `dane_cm.xlsx` – Zbiór danych wejściowych (macierz przejść, krzywe dochodowości oraz stopy odzysku).

## Główne wyniki
Ewaluacja portfela na podstawie symulacji 10 000 scenariuszy wykazała następujące miary ryzyka na poziomie ufności **99,9%**:
* **Credit VaR:** ok. 57 443 PLN – oznaczający maksymalną nieoczekiwaną stratę względem wartości oczekiwanej portfela.
* **Expected Shortfall (ES):** ok. 59 752 PLN – wskazujący na średnią wysokość straty w 0,1% najgorszych scenariuszy.

Analiza potwierdziła istotny wpływ korelacji aktywów na występowanie tzw. "grubych ogonów" w rozkładzie strat. Badanie porównawcze wykazało, że założenie braku korelacji (pełna dywersyfikacja) znacząco obniża VaR, co podkreśla rolę ryzyka systemowego w zarządzaniu portfelem instrumentów dłużnych.

## Technologie
* R (MASS, dplyr, knitr)
* R Markdown
