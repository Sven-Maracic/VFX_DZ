# VFX_DZ — Izrada vizualnih efekata 1

Repozitorij za DZ1, DZ2 i projekt. Unity 6.3 (6000.3.25f1), URP.

---

## DZ1 – FX_WaterSplash

**Događaj:** Mamac je pao u vodu nakon zabacivanja. Igrač treba shvatiti tri stvari: da je nešto *upalo* u površinu (ne udarilo u tlo), kolika je masa pala (mlaz i kapljice idu visoko, prsteni se šire daleko), i gdje je točno pogodilo — prsteni označavaju mjesto još ~1 s nakon što kapljice nestanu, pa igrač zna gdje mu je mamac. Efekt je jednokratan i pokreće se na mjestu dodira.

**Faze:**

- **Dodir (0–0,2 s):** `ImpactFoam` — bijeli bljesak na površini, 2 čestice, Burst na 0 s. Označava točan trenutak i mjesto udara.
- **Izbačena opna (0,02–0,32 s):** `Crown` — 18 čestica u Burstu na 0,02 s, Cone 40° iz baze. Kruna vode koja se širi prema van i puca na rubu.
- **Kapljice (0,1–1,5 s):** `LittleDrops` — Burst 8 čestica × 5 ciklusa od 0,1 s, Stretched Billboard, Drag 2,5. Kapljice usporavaju i padaju natrag.
- **Mlaz (0,25–0,86 s):** `Jet` — Start Delay 0,25 s, 16 čestica u 16 ciklusa po 0,01 s. Tanki stup koji se diže iz urušene šupljine.
- **Smirivanje (0,2–2,4 s):** `BigRipples` — Start Delay 0,2 s, 3 Bursta po 0,15 s. `LittleRipple` je Sub Emitter (Death) na `LittleDrops` — svaka kapljica koja padne natrag ostavi mali prsten.

Glavni dio efekta pročita se u ~1,5 s; prsteni se gase do ~2,4 s.

| Sloj | Uloga | Ključni modul |
|------|-------|---------------|
| ImpactFoam | trenutak dodira | Burst 2 @ 0 s, Horizontal Billboard |
| Crown | izbačena opna vode | Burst 18 @ 0,02 s, Shape Cone 40° |
| LittleDrops | kapljice koje lete i padaju | Burst 8 × 5, Stretched Billboard, Drag |
| Jet | Worthington mlaz | Start Delay 0,25 s, Size over Lifetime |
| BigRipples | potvrda mjesta na površini | Start Delay 0,2 s, Shape Circle, Size over Lifetime |
| ↳ LittleRipple | sekundarni prsten gdje kapljica padne | Sub Emitter (Death), p = 0,6 |

**Varijanta:** `FX_WaterSplash_Big` — ista mehanika, druga situacija: velika riba probije površinu umjesto da u nju padne mamac. Promijenjeno je:

- **Novi sloj `BigDrops`** — 7 velikih komada (Start Size 0,17–0,3 umjesto 0,03–0,08), Billboard umjesto Stretched, vlastiti Sub Emitter `MediumRipple`. Ovo je glavna razlika: veliki pljusak baca komade, ne samo kapljice.
- **Veličina:** `BigRipples` Start Size 3 → 5 (1,67×), `Crown` Start Size 0,07–0,1 → 0,1–0,15 (1,5×).
- **Trajanje:** ~2,4 s → ~3,0 s (+25 %); `LittleDrops` Start Lifetime 1,2 → 1,8 s, `BigRipples` 1,2 → 1,6 s.
- **Više energije:** `Jet` Start Speed 6 → 8, `LittleDrops` 3–5 → 4–6 m/s i 8 → 15 čestica po ciklusu.

**Izvori:**

- Teksture (`T_Flash`, `T_Ripple`, `T_Ripple2`, `T_WaterCircle`, `T_WaterDrop`) — vlastite, izrađene za ovaj zadatak, 128×128 PNG.
- Materijali — URP Particles Unlit, vlastito podešeni.
- Unity 6.3 + URP, Particle System (bez Asset Store efekata).
- AI (Claude) — korišten za analizu postavki sustava čestica, povratnu informaciju o čitljivosti efekta i za strukturu ovog README-a. Svi parametri i slojevi su postavljeni ručno u Unityju.

---

## Projekt – plan

**Tema igre:** Pecanje — mirna obalna scena u kojoj igrač zabacuje, čeka zagriz i izvlači ribu. Voda je glavni materijal s kojim igrač stalno komunicira, pa su svi efekti vezani uz dodir s površinom.

**Paleta (4 boje):**

| Boja | Hex | Gdje se koristi |
|------|-----|-----------------|
| Pjena / bljesak | `#FFFFFF` | ImpactFoam, Crown — najsvjetlija točka, trenutak udara |
| Svijetla voda | `#CCE6FF` | LittleDrops, BigDrops — kapljice i komadi |
| Mlaz | `#C9E6FF` | Jet |
| Prsteni | `#97C4FD` | BigRipples, LittleRipple — najzasićenija, najdalje od centra |

**Efekti 1–2:**

1. **FX_WaterSplash** (DZ1, gotov) — mamac pada u vodu nakon zabacivanja; varijanta `FX_WaterSplash_Big` za veliku ribu koja probije površinu.
2. **FX_FishStrike** (DZ2) — trenutak zagriza: `SG_FishStrike` na površini vode (tok teksture + maska ruba + HDR rub) uz dva sloja čestica (prskanje, pjena).

---

## Napomene za predaju

- Mapa: `Assets/VFX/DZ1`
- Prefab: `Assets/VFX/DZ1/FX_WaterSplash.prefab`
- Varijanta: `Assets/VFX/DZ1/FX_WaterSplash_Big.prefab`
- Scena: `Assets/VFX/DZ1/Scene_DZ1.unity` — oba prefaba na tamnoj (x < 0) i svijetloj (x > 0) pozadini
