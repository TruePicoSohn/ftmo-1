# ftmo-1 – Marktdaten fuer die Backtests (Sicherung)

Gehoert zum Arbeits-Repo `TruePicoSohn/chat-trading` (Runde r784). Nur Rohdaten, keine Strategien.

- Quelle: HistData.com, kostenlose 1-Minuten-Kerzen (ASCII M1, Bid-Kurse), 2013-01 bis 2026-10/11.
- Zeit: Spalte `t` = echte UTC-Sekunde (Kerzenbeginn). HistData-Etiketten wurden wie die Tick-Daten korrigiert
  (`lesen.histdata_echt_utc` im Repo BTC: bis 2018 New-Yorker Ortszeit mit Sommerzeit, ab 2019 London-Zeit - 5 h).
  Geprueft gegen die Tick-Minuten von USDJPY (2015, 2018, 2021, 2026: Versatz 0, Sommer = Winter) und an den
  Boersen-Eroeffnungen der Indizes (groesste Bewegung genau zur Eroeffnungsminute).
- Spalten: t, o, h, l, c. Eine Datei je Markt und Jahr: `histdata_m1/<SYMBOL>_1m/<SYMBOL>_1m_<Jahr>.parquet`.
- Maerkte: Yen-Kreuze (EURJPY GBPJPY AUDJPY CADJPY CHFJPY NZDJPY), USDJPY, Majors (GBPUSD AUDUSD USDCAD USDCHF NZDUSD),
  Crosses (EURGBP EURCHF EURAUD EURCAD GBPAUD GBPCAD GBPCHF AUDCAD AUDNZD AUDCHF NZDCAD),
  Indizes (NSXUSD=US100, SPXUSD=US500, GRXEUR=GER40, FRXEUR=FRA40, UKXGBP=UK100, JPXJPY=JP225, AUXAUD=AUS200,
  HKXHKD=HK50, UDXUSD=Dollar-Index; ETXEUR=EU50 nur 2013-2019, HistData liefert ab 2020 nichts).
- Liste mit Minutenzahl und SHA-256 je Datei: `DATEIEN.csv`.
- Neu laden: `python3 backtest/nacht/r784a_hd_m1_laden.py <symbol> ...` im Repo chat-trading.
