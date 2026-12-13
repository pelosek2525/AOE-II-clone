Chci postavit vlastní prohlížečovou středověkou RTS hru silně inspirovanou **Age of Empires II** (klasický izometrický pocit, detailní středověká architektura, čitelné siluety, postupný vývoj až k plnému Singleplayer Skirmishi proti chytrému AI na generovaných mapách).

Použij prosím skill `blender-threejs-3d-pipeline` — **žádné placeholder válce ani holé kostky z Three.js**. Všechny budovy, jednotky, stromy a herní prvky chci modelovat reprodukovatelně v headless Blenderu (Python -> `.glb`), texturovat generovanými WebP PBR/painterly texturami a vizuálně kontrolovat (Cycles preview + screenshoty živé scény v prohlížeči).

### 1. Vizuální směr a pocit ze hry (AoE II DNA)
- **Kamera:** Klasický izometrický RTS pocit — nízké FOV (teleobjektivní perspektiva ~28–32° nebo izometrický úhel ~40°), pevný elegantní náklon, plynulý zoom (kolečko), posun mapy přes WASD / šipky / tažení prostředním tlačítkem / klik na minimapu.
- **Výtvarný styl:** Detailní historický středověk (kámen, hrázděné zdivo, zvětralé dřevo, doškové/břidlicové/terakotové střechy, výrazné týmové barvy modrá vs. červená na štítech, praporech a střechách). Teplé odpolední slunce, ostré měkké stíny, vysoký kontrast mezi jednotkami a terénem.
- **Terén a čitelnost:** Procedurálně generovaná Skirmish mapa (louky, mírné kopce, husté lesy, prašné cesty, řeka s brodem, ložiska zlata a kamene, keře). Budovy mají kamenné podezdívky, aby na svazích nikdy nelevitovaly.

### 2. Architektura připravená na růst (Vite + TypeScript + Three.js)
Navrhni čistou modulární strukturu v Gitu tak, aby šlo v dalších fázích bez přepisování přidat ekonomiku (vesničané, 4 suroviny, stavění, 4 éry) a Skirmish AI:
- **Oddělená simulace (`src/sim/`):** Deterministický fixed-timestep herní tick, mapová mřížka (walkability, výšky, obsazenost budovami), pathfinding (A* + vyhýbání/separace jednotek), jednotky, formace, bojový systém (armor/damage bonusy, projektily), připravené rozhraní pro ekonomiku a AI hráče.
- **Renderer (`src/render/`):** Three.js scéna, sdílený registr PBR WebP materiálů (s podporou dynamického přebarvení `Mat_TeamColor` podle frakce), `InstancedMesh` pro stromy/trávu/šípy/props, výběrové kroužky, HP bary, vizuální efekty zásahů a šípů.
- **Asset pipeline (`scripts/blender/`, `scripts/textures/`):** Každý model má svůj Python skript a preview render v `public/assets/previews/`.
- **UI & Audio (`src/ui/`, `src/audio/`):** Klasický přehledný středověký RTS HUD (spodní panel výběru jednotek/formací/akcí, interaktivní minimapa s viewport rámečkem, horní lišta připravená na suroviny a populaci) + procedurální/WebAudio zvuky výběru, pochodu, řinčení mečů a letu šípů.

### 3. Rozsah FÁZE 1 (první hratelný milník — Vizuální & bojový základ)
Neřeš ještě vesničany, těžbu ani komplexní AI ekonomiku. Zaměř se na to, aby **první milník vypadal skvěle a skvěle se hrál jako taktický středověký sandbox / skirmish bitva**:
1. **Generovaná mapa (seedovatelná)** s terénem, cestami, stromy (instanced 2–3 druhy dub/borovice), kameny, zlatou žilou a řekou s brodem.
2. **První sada Blender budov (4–5 kusů):** Town Center, Kasárna (Barracks), Střelnice (Archery Range), Středověký dům (House), Strážní věž (Watch Tower) — každá s podezdívkou, prapory v barvě týmu a vizuálně ověřeným Cycles preview.
3. **4 odlišné animované bojové jednotky (Blender modely + čitelné animace chůze, útoku a smrti):**
   - Šermíř (meč + štít v týmové barvě)
   - Kopiník (dlouhé kopí, bonus proti jízdě)
   - Lučištník (luk + toulec, střílí fyzikální balistické šípy)
   - Rytíř na koni (obrněný kůň + kopí/meč, rychlý nájezd)
4. **Klasické RTS ovládání & boj:**
   - Levý klik / tažení (box select), dvojklik vybere všechny viditelné jednotky stejného typu, `Ctrl+1..9` pro kontrolní skupiny.
   - Pravý klik: pohyb do formace (linie / čtverec / rozptýlená) nebo útok na cíl, klávesa `A` = Attack-Move, `S` = Stop, `H` = Hold Ground.
   - Funkční souboj modrá (hráč) vs. červená (základní taktická obrana/protiútok na druhé straně mapy) s možností z kasáren/střelnice trénovat posily pro testování velkých bitev (50–100+ jednotek plynule).

### 4. Jak začni
Nejdřív vytvoř krátký `docs/ARCHITECTURE.md` a `docs/ROADMAP.md` (Fáze 1: Vizuál & boj -> Fáze 2: Vesničané, suroviny & stavění -> Fáze 3: Éry, technologie & hradby -> Fáze 4: Plný Skirmish proti chytrému AI) a stručně mi potvrď plán. Pak postav projekt krok za krokem od Fáze 1 a ověř výsledek vizuálně v prohlížeči.
