# Strumenti RS485

Pagine pubbliche e profili opzionali dell'app Android «Strumenti RS485» (it.magnuspub.rs485).

- [Informativa sulla privacy](privacy.html) — https://magnuspub.github.io/StrumentiRS485-ugrades/privacy.html
- [Profili opzionali](profili.html) — https://magnuspub.github.io/StrumentiRS485-ugrades/profili.html

## Profili opzionali

La cartella `profili/` contiene profili strumento in più rispetto a quelli incorporati nell'app: si scaricano sul telefono
e si importano dalla scheda Profili («Importa profilo da file»). Richiedono la versione 1.7 dell'app o successiva.

| File | Strumento | Contenuto | Grandezze |
| --- | --- | --- | --- |
| [`siemens-pac4220-massimi-minimi.json`](profili/siemens-pac4220-massimi-minimi.json) | Siemens PAC4220 | Valori massimi e minimi memorizzati, con i comandi per azzerarli | 56 |
| [`siemens-pac4220-armoniche.json`](profili/siemens-pac4220-armoniche.json) | Siemens PAC4220 | Fondamentale e armoniche dispari fino alla 31ª di tensioni L-N e correnti | 96 |
| [`siemens-pac4220-medie.json`](profili/siemens-pac4220-medie.json) | Siemens PAC4220 | Valori medi sui due periodi di aggregazione (di fabbrica 10 secondi e 15 minuti) | 72 |
| [`siemens-pac4220-andamento-carico.json`](profili/siemens-pac4220-andamento-carico.json) | Siemens PAC4220 | Potenze medie, massime e minime dell'ultimo periodo di misura e di quello in corso | 27 |
| [`siemens-pac4220-energia-per-fase.json`](profili/siemens-pac4220-energia-per-fase.json) | Siemens PAC4220 | Contatori di energia attiva, reattiva e apparente di ogni fase, per le due tariffe | 30 |
| [`siemens-pac1600-3f-5a-massimi-minimi.json`](profili/siemens-pac1600-3f-5a-massimi-minimi.json) | Siemens PAC1600 trifase 5 A | Valori massimi (HI) e minimi (LO) memorizzati | 66 |
| [`siemens-pac1600-3f-5a-medie.json`](profili/siemens-pac1600-3f-5a-medie.json) | Siemens PAC1600 trifase 5 A | Valori medi (AV) e massimi delle medie (MD, max demand) | 66 |
| [`siemens-pac1600-3f-5a-energia-fasi-tariffe.json`](profili/siemens-pac1600-3f-5a-energia-fasi-tariffe.json) | Siemens PAC1600 trifase 5 A | Contatori di energia per tariffa e di ogni fase (totali, parziali e per tariffa) | 70 |
| [`siemens-pac1600-3f-80a-energia-fasi-tariffe.json`](profili/siemens-pac1600-3f-80a-energia-fasi-tariffe.json) | Siemens PAC1600 trifase 80 A | Contatori di energia per tariffa e di ogni fase (totali, parziali e per tariffa) | 56 |

Il formato dei profili è descritto nel README del repository dell'app. I profili sono ricavati dai manuali dei costruttori e
provati solo con il simulatore dell'app: alla prima lettura confrontare i valori con il display dello strumento.
