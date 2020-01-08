SZE-GIVK GKLB_INTM038 (Gépi Látás) Dobókocka számláló projekt

## 1. Feladat leírás
Adott képek feldolgozása, amik dobókockákat ábrázolnak. A feldolgozás módja: több transzformáció végrehajtása a képen, hogy a lehető legnagyobb hatékonysággal megállapítható legyen a dobókockákon található pöttyök száma. A kiszűrt pöttyök detektálása és megszámlálása, az eredmény kiírása.

## 2. Felhasznált technológiák
- Python (3.8.0)
- OpenCV (4.1.2)
- Visual Studio Code editor ( 1.41.1)
- Numpy (1.17.4)

## 3. Alkalmazás bemutatása

**3.1 Jellege:** konzolos alkalmazás a feldolgozott képek grafikus megjelenítésével

**3.2 Bemenet:** egy könyvtárban lévő, dobókockákat ábrázoló fényképek/3D modellek

**3.3 Feldolgozás:** 

3.3.1 Szükséges library-k importálása ( CV2, OS, sys, numpy)

3.3.2 Megadott könyvtárban lévő fájlnevek beolvasása listába

3.3.3 A lista elemein for ciklussal végig haladva, meghivatkozzuk a detect függvényt, paraméterként átadva a fájlok elérési útvonalát.

3.3.4 A kereső algoritmus (detect függvény) futtatása

3.3.5 Az összes elem feldolgozása után várakozás felhasználói beavatkozásra (billentyűzet), az alkalmazás bezárása

**3.4 Kimenet:** a feldolgozott képek megjelenítése, a találatok körvonalával és számával

## 4. Kereső algoritmus specifikálása

- eredeti kép beolvasása (img0 változó)
- eredeti kép szürkeárnyalatossá transzformálása (`cv2.COLOR_BGR2GRAY` függvény, img1 változó)
- simítás transzformáció (`cv2.medianBlur` függvény, img2 változó)
- bináris küszöbölés transzformáció (`cv2.threshold` függvény, img3 változó)
- alakzat-kereső algoritmus futtatása (`cv2.SimpleBlobDetector_Params` függvény, dots változó)
- ha az algoritmus által talált alakzatokat tartalmazó lista elemeinek száma nagyobb, mint nulla, az alakzatok körvonalának rajzolása és az alakzatok számának kiírása a képre (im_with_keypoints)
- ha az algoritmus nem talál zárt alakzatokat, amik megfelelnek a beállított paramétereknek, a bináris képen invertálás végrehajtása és az algoritmus újból futtatása, módosított paraméterekkel (alap felvetés: világos felszínű kockán sötét pöttyök keresése)
- kép megjelenítése az alakzatok körvonalával és a találatok számával (im_with_keypoints)
- várakozás felhasználói beavatkozásra (billentyűzet). Ha a leütött gomb az "Esc", megszakítja az alkalmazás futását.
## 5. Tesztelés
A kereső algoritmus paramétereinek optimalizálásával 88,34%-os (60/53) találati arány volt elérhető, a rendelkezésre álló minták feldolgozása során.

**A változtatott paraméterek:**
- Simítás transzformáció, kernel mérete `img2 = cv2.medianBlur(img1, 19)`
- Bináris küszöbölés alsó határa `ret, img3 = cv2.threshold(img2, 100, 255, 0)`
- Alakzat-kereső algoritmusnál az alakzat területének alsó határa `params.minArea = 100` és ovalitása `params.minCircularity = 0.2`.

