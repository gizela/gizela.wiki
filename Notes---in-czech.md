## Struktura tříd v projektu
###  Adresář: gizela.adj.local
třídy pro data z vyrovnání lokální geodetické sítě
####  geodetické body
* **PointBase**: základní třída (id)
* **PointLocal**: souřadnice (x, y, z, status)
* **PointLocalCovMat**: bod s kovarianční maticí. Kovarianční matice je _numpy.array_, kde se využívá pouze horní trojúhelník. 

#### seznamy souřadnic
* **PointList**: seznam souřadnic výše uvedených bodů
* **PointListCovMat**: seznam souřadnic se společnou kovarianční maticí
* **PointListEpoch**: seznam souřadnic bodů v epochách (opakovaně měřené body) s kovarianční maticí

#### třídy pro uložení celé sítě (sítě měřené v epochách)
* **NetworkAdj**: vyrovnaná síť. Používá **PointListCovMat**.
* **NetworkAdjEpoch**: vyrovnaná síť v několika epochách. Používá **PointListEpoch**.


### Adresář: import.gama-local
* **GamaLocalAdjParser**: parser xml výstupu z gama-local v.0.5. Používá třídu **NetworkAdj**


### Adresář: export.text
* **TextTable**: formátuje výstup do textových tabulek. Použité třídy: **PointList**, **PointListCovMat**, **PointListEpoch**. 
<pre>
# textový výstup do tabulek
# PL ... instance seznamu souradnic
textTable = TextTable(PL)
# tisk tabulky do souboru FILE
textTable.write(FILE)
# tisk tabulky na standartní výstup
textTable.write()
# tisk tabulky s definovaným okrajem: border, plain, noborder
textTable.write(border='plain')
# tisk tabulky stylem jiným než default
textTable.write(style='alternativ')
</pre>