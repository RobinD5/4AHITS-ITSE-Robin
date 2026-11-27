------
# Ryuk Ransomware
## Arbeitsbericht ITSE-Labor
## 4AHITS Robin Dicker 05.10.2026

------
 
# Übung Ryuk Ransomware
 
### Angreifer Ablauf
 
- Warum AES-256-CBC für das verschlüsseln der einzelnen Dateien
    symmetrischer Algorithmus -> schnelle und effiziente verschlüsselung
- Warum AES-Key für jede Datei
    Wenn jede Datei einen eigenen Schlüssel hat ist es nicht so schlimm wenn 1 Schlüssel komplimiert wird
- Warum AES key mit RSA verschlüsseln
    AES übernimmt die großen Daten -> RSA nur den AES Key damit es sicher und schnell ist
- Warum an die Datei angehängt
    Damit man weiß welche Datei zu welchem Key gehört
- Warum wird er victim rsa priv key mit AES verschlüsselt
    Damit jemand lokal auf dem PC den Schlüssel nicht einfach finden kann
- Warum wird ein globaler RSA Key verwendet um aes_victim_key zu verschlüsseln
    Dass der gleiche Schlüssel für mehrere Opfer benutzt werden kann


