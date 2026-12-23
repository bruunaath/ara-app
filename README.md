# ara.

Aplicació web progressiva (PWA) minimalista i gratuïta per reduir l'ús impulsiu del mòbil. Dissenyada amb estètica de papereria analògica, zero soroll visual i privacitat local al 100 %.

Connectada amb les **Automatitzacions de Dreceres d'iOS**, intercepta les obertures automàtiques de xarxes socials, les transforma en una decisió conscient i calcula el temps real que passes present fora de les apps vigilades.

**Accés en directe:** `https://bruunaath.github.io/ara-app/`

---

## Principis de disseny

- **Calma visual:** Paleta suau de paper cru i tinta, tipografia editorial (`Newsreader`, `Karla` i `IBM Plex Mono`) i absència de gamificació agressiva o notificacions invasives.
- **Privacitat per defecte:** Sense comptes, sense servidors i sense rastrejadors. Tot l'historial es desa exclusivament al `localStorage` del navegador.
- **Intervenció basada en evidència:** Combina pausa respiratòria, fricció progressiva, registre de detonants i alternatives concretes fora de la pantalla.

---

## Guia de l'aplicació

### 1. Avui
El resum tranquil de la jornada:
- **Presència d'avui (%):** Percentatge del temps que portes desperta avui fora de les apps vigilades. Es recalcula automàticament cada minut:
  $$\text{Presència (\%)} = \frac{\text{Minuts desperta fins ara} - \text{Minuts en apps vigilades}}{\text{Minuts desperta fins ara}} \times 100$$
- **Objectiu diari i Ratxa silenciosa:** Permet ajustar el límit diari (`30m` – `5h`) tocant directament la xifra. La ratxa suma un dia cada cop que tanques la jornada per sota de l'objectiu.
- **Patrons de la setmana (desplegable):** Analitza els últims 7 dies per detectar el **detonant principal** i la **franja horària crítica**, i inclou botons ràpids (`-15m`, `+15m`, `+30m`, `+1h`) per fer ajustos manuals si cal.

### 2. Pausa
El cor de l'app. S'obre automàticament quan salta una drecera d'iOS o manualment des de la barra inferior:
- **Respiració amb fricció progressiva:** Cercle guiat (*Inhala... / Sostén... / Exhala...*) amb durada base configurable (`6s`, `8s` o `12s`). Si repeteixes intents sobre la mateixa app dins d'una finestra de 30 minuts, la pausa s'allarga automàticament (`+4s` al 2n intent, `+9s` a partir del 3r).
- **Detonant i alternativa única:** Marques què t'ha portat a obrir l'app (*Inèrcia, Avorriment, Cansament, Bloqueig, Estrès*) i reps una proposta d'activitat filtrable per durada (`2`, `5` o `15 min`).
- **Dues sortides:**
  - *Faré això i tanco:* Registra un impuls aturat i ofereix un mini-temporitzador opcional.
  - *Necessito entrar-hi igualment:* Demana declarar el motiu concret i fixar un límit (`2`, `5` o `10 min`) abans d'entrar-hi conscientment.

### 3. Sessió
- **Sessió de presència:** Temporitzador immersiu (`15m`, `25m`, `45m`, `60m` o personalitzat fins a `180m`) amb propòsit opcional (*Estudi, Lectura, Descans, Passeig*).
- **Mode estricte:** Impedeix sortir abans d'hora amb un sol toc; requereix escriure exactament la frase `Decideixo trencar la pausa ara`.
- **Toc de queda nocturn:** Activa automàticament una paleta càlida fosca sense llum blava dins la franja configurada (per defecte `22:30` – `07:30`), amb botó de previsualització.

### 4. Cercle
Seguiment compartit sense servidors ni xats:
- **Compartir el meu estat:** Genera un codi curt (`ARA-...`) amb el teu nom, percentatge de presència i ratxa actual.
- **Afegir membres:** Enganxant el codi `ARA-...` d'algú altre es mostra i s'actualitza el seu progrés localment.

### Panells de configuració
- **Entorn i iOS** *(capçalera superior dreta)*:
  - *Dreceres d'iOS:* Generador d'enllaços `?app=...` i guia ràpida.
  - *Entorn (10):* Llista interactiva de 10 mesures d'higiene digital.
  - *Dades:* Durada base de la pausa, còpia de seguretat (**Exportar dades JSON**) i reinici complet.
- **Les meves alternatives** *(des de la pestanya Pausa)*: Gestor per afegir o eliminar activitats pròpies per durada i categoria.

---

## Configuració a iOS (Dreceres)

> **Important:** Obre i consulta *ara.* sempre des d'una **pestanya fixada de Safari** perquè totes les pauses disparades per Dreceres comparteixin el mateix `localStorage`.

El sistema utilitza l'emmagatzematge intern de Dreceres (`Emmagatzema contingut` / `Obtén el contingut emmagatzemat`) per evitar bucles infinits sense dependre de modes de concentració i per mesurar el temps real d'ús en segon pla.

### 1. Pausa automàtica + finestra de pas de 2 minuts (una per app)
Crea una automatització a **Dreceres → Automatitzacions → App** per a cada app vigilada (`Instagram`, `Pinterest`, `X`), marcant **Quan s'obri** i **Executa immediatament** (sense notificació). Fes servir un nom de clau diferent per a cada app (`pas_ig`, `pas_pin`, `pas_x`):

1. `Obtén el contingut emmagatzemat` → `pas_ig` *(sense error si no es troba)*
2. `Si pas_ig té qualsevol valor`
   - `Obtén el temps entre pas_ig i Data actual en Segons`
   - `Si Temps entre dates és menor que 120`
     - `Data` (*Data actual*)
     - `Emmagatzema contingut` → desa `Data` com a `inici_sessio`
     - `Atura aquesta drecera`
   - `Acaba si`
3. `Acaba si`
4. `Data` (*Data actual*)
5. `Emmagatzema contingut` → desa `Data` com a `pas_ig`
6. `Obtén el contingut emmagatzemat` → `segons_avui` *(sense error si no es troba)*
7. `Obre els URL` → `https://bruunaath.github.io/ara-app/?app=Instagram&realSecs=[segons_avui]`

### 2. Comptador de temps real en segon pla (una sola per a les 3 apps)
Crea una automatització d'**App** seleccionant les 3 apps juntes, marcant **Quan es tanqui** i **Executa immediatament**:

1. `Obtén el contingut emmagatzemat` → `inici_sessio`
2. `Si inici_sessio té qualsevol valor`
   - `Obtén el temps entre inici_sessio i Data actual en Segons`
   - `Obtén el contingut emmagatzemat` → `segons_avui`
   - `Si segons_avui té qualsevol valor`
     - `Calcula` → `segons_avui + Temps entre dates`
     - `Emmagatzema contingut` → desa `Resultat del càlcul` com a `segons_avui`
   - `En cas contrari`
     - `Emmagatzema contingut` → desa `Temps entre dates` com a `segons_avui`
   - `Acaba si`
   - `Elimina contingut emmagatzemat` → `inici_sessio`
3. `Acaba si`

### 3. Reinici diari automàtic
Crea una automatització d'**Hora del dia** a les **`00:00`**, diària i amb **Executa immediatament**:
1. `Elimina contingut emmagatzemat` → `segons_avui`
2. `Elimina contingut emmagatzemat` → `inici_sessio`

### 4. Consulta directa del temps real (opcional)
Per obrir *ara.* i sincronitzar els segons acumulats sense haver d'obrir cap xarxa social, crea una drecera manual de 2 blocs:
1. `Obtén el contingut emmagatzemat` → `segons_avui`
2. `Obre els URL` → `https://bruunaath.github.io/ara-app/?realSecs=[segons_avui]`

---

## Personalització tècnica (`index.html`)

Tota l'aplicació viu en un únic fitxer `index.html` (HTML, CSS i JavaScript vanilla, sense dependències ni backend):

- **Hora d'inici del dia:** Modifica `const WAKE_HOUR = 5;` al bloc `<script>` per ajustar l'hora a partir de la qual es compten les hores desperta.
- **Apps per defecte:** Edita l'array `apps: ['Instagram', 'Pinterest', 'X']` dins de `defaultState()`.

---

## Llicència

Projecte personal d'ús lliure.
