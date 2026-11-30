---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Egyedi 2D fizikai motor játékokhoz -->
<!-- 5x1 -->
# Egyedi 2D fizikai motor játékokhoz – Specifikáció és Terv

**Szerző:** Galambos Bence 

**Neptun:** D0EWY6

**Témavezető:** Novák Péter

**Projektazonosító:** 2026-NP-05 

---

<!-- @slide A specifikáció összefoglalása -->
## A specifikáció összefoglalása
<!--@scale 70%-->
- **Célkitűzés:** Egy kompakt, saját forráskódú 2D merevtest-fizikai játékmotor megvalósítása és ellenőrzött kísérletekkel történő validálása.
- **Fő komponensek:** 
  - Szimulációs ciklus és numerikus integráció (Semi-Implicit Euler / Verlet).
  - Szétválasztott ütközésdetektáló pipeline (*broad phase* előszűrés és *narrow phase* SAT alapú pontos vizsgálat).
  - Ütközési válasz: impulzus alapú dinamika, restitúció, súrlódás, forgás és behatolási hiba elleni pozíció-korrekció.
- **Validáció:** Ismert kimenetű tesztesetek, numerikus stabilitás vizsgálata különböző Δt időlépések mellett, valamint testszámfüggő teljesítménymérések.

---

<!-- @slide Fő felhasználói utak és követelmények -->

## Fő felhasználói utak és követelmények
<!--@scale 70%-->
- **Use Case - Tesztjelenet futtatása és mérése:**
  1. A fejlesztő/felhasználó betölt vagy létrehoz egy ellenőrzött tesztjelenetet (pl. egymásra halmozott dobozok, lejtőn guruló testek).
  2. Beállítja a szimulációs paramétereket (gravitáció, időlépés Δt, restitúciós együtthatók).
  3. A rendszer elindítja a szimulációs ciklust (integráció → broad phase → narrow phase → ütközési válasz és kényszermegoldó).
  4. A vizuális felület mutatja a mozgást, a rendszer pedig rögzíti a teljesítménymérőszámokat (pl. behatolási hiba, energiaviselkedés, FPS).
- **Követelmények:** Determinisztikus viselkedés, valós idejű futás (min. 60 FPS alacsony/közepes testszámnál), tiszta Git verziókezelés (titkos kulcsok nélkül).

---

<!-- @slide Kezdeti technikai javaslat -->

## Kezdeti technikai javaslat
<!--@scale 70%-->
- **Architektúra:** Moduláris felépítés – különválasztott Math Core (vektorok, transzformációk), dinamikai integrátor, ütközésdetektáló pipeline és kényszermegoldó.
- **Technológiai Stack:** 
  - *Programozási nyelv:* C#, amely tiszta és hatékony objektumorientált struktúrát biztosít a fizikai mag számára.
  - *Megjelenítés / Interakció:* Unity játékmotor kizárólag vizuális renderelésre, ablakkezelésre és input kezelésre; a fizikai alrendszer teljes egészében saját implementáció.
- **Verziókövetés:** Git & GitHub repó, reprodukálható tesztesetekkel.

---

<!-- @slide A 2. félév megvalósítási terve -->

## A 2. félév megvalósítási terve
<!--@scale 70%-->
- **1. Mérföldkő (Matematika & Mag):** A `Vector2` osztály, a `RigidBody` adatszerkezet és a Semi-Implicit Euler integrátor megírása és egységtesztelése.
- **2. Mérföldkő (Ütközésdetekció):** Az AABB-alapú *broad phase* előszűrés és a konvex sokszögekhez illeszkedő SAT (*narrow phase*) algoritmus implementálása.
- **3. Mérföldkő (Ütközési Válasz & Kényszerek):** Impulzus alapú dinamika, súrlódás, restitúció, valamint a behatolási hibát korrigáló pozíció-korrekció beépítése.
- **4. Mérföldkő (Validáció & Mérések):** Tesztjelenetek futtatása, numerikus stabilitás (energiadrift, Δt hatások) és skálázhatósági mérések végrehajtása.

---

<!-- @slide Nyitott kockázatok és következő lépések -->

## Nyitott kockázatok és következő lépések
<!--@scale 70%-->
- **Kockázat 1 (Numerikus instabilitás / Drift):** Nagyobb időlépésnél vagy egymásra tornyozott testeknél a rendszer instabillá válhat. *Megoldás:* Sub-stepping (részidőlépések) bevezetése és Baumgarte-féle pozíció-korrekció alkalmazása.
- **Kockázat 2 (Teljesítménybeli szűk keresztmetszet):** A naiv O(N^2) pár-összehasonlítás lassíthatja a motort sok test esetén. *Megoldás:* Hatékonyabb térbeli előszűrés (*broad phase*) kidolgozása.
- **Következő lépések:** A repó véglegesítése, a Math Core kódolásának megkezdése és az első vizuális Unity tesztjelenet felhúzása.
