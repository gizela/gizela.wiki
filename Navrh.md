Nárvh projektu

Gizela je systém na správu, zpracování a analýzu dat z opakovaných měření v účelových geodetických sítích.
Co by měl umět

    Základní entitou je projekt který musí mít definovány některé základní parametry (elipsoid, referenční bod)
        V rámci projektu jsou pak definovány jednotlivé epochy (kampaně) k nimž existují kompletní měřená data nebo již vyrovnané souřadnice ve formátu GaMa? XML. 
    Z tohoto souboru měřených dat je odvozen jeden nebo více souborů měřených dat, které mohou být nějakým způsobem upraveny (různé varianty vyrovnání, korekce měřených dat, podmnožina všech měřených dat atd.).
    Ke každému z těchto souborů měřených dat, po uspěšném vyrovnání, náleží jeden soubor vyrovnaných dat.
        Na vlastnostech těchto souborů vyrovnaných dat (1D,2D,3D - sítě, pouze délky, poloha referenčního bodu) budou závislé i metody pro statistické analýzy, výstup výsledků atd. (např. problém čístě vektorové sítě GPS, zda nutné převádět do lokálního systému) 
    V rámci projektu mohou být též epochy, kde jsou jen vyrovnaná data (vyrovnání provedeno někde jinde, vyrovnaná data jen naimportována)
    Měřená a vyrovnaná data (redukovaná i neredukovaná do lokálního systému)
        směry
        zenitové úhly
        délky 3D
        převýšení
        vektory
        bod (souřadnice) 
    Pomocná data
        elipsoidy
        bod (XYZ,LLH)
        orientace os, měření směru
        parametry pro vyrovnání (chyby, interval spolehlivosti ...) 
    Statistické metody:
        porovnání souřadnic 
    Protokoly, analýzy ukládat nebo vždy z dat určit znova?
    Systém by měl být modulární. Základní verze sestavena z několika povinných klíčových modulů. Ostatní funkcionalita pak bude rozšiřována pomoci dalších modulů. 

Matematický model

Matematický model použit dle "Vysokohorská geodézie - Hradilek"

    Redukce měřených parametrů do lokálního systému definovaného centrálním bodem (L,L,H). Středový úhel 2gama počítán na referenční kouly.
    Vyrovnání v lokálním kartézském systému 