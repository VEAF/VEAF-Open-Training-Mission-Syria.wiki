# recapitulatif

**mission en cours de préparation**

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| [S502](Mission-S502) | Escorte / CAS | 2 à 8 | xxx | oo | 1h30

# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :

```
/secu login
# checkpoints XB94
/alias -infantry#U36SXB9608344273, side red, size 5, defense 0, spacing 0.5, armor 1
/alias -infantry#U36SXB9545447899, side red, size 6, defense 1, spacing 0.5, armor 2

# checkpoints XB95
/alias -infantry#U36SXB9623854088, side red, size 8, defense 2, spacing 0.5, armor 3
/alias -infantry#U36SXB9658555153, side red, size 8, defense 2, spacing 0.5, armor 3

# checkpoints XB96
/alias -armor#U36SXB9732261900, side red, spacing 0.5
/alias -armor#U36SXB9674163486, side red, spacing 0.5

# Contested Heliport Naqoura XB96
/alias -armor#U36SXB9886165320, side red, spacing 0.5

# Optional: SEAD mission Naqoura (XB96)
/alias -sa6#U36SXB9903665467, side red, spacing 0.5

# Eglantine - Convoi bleu de Haifa vers Naqoura (CAS)
/alias -transport#U36SXB9145429587, side blue, defense 1, dest NAQOURA HELIPT, size 3, armor 1, spacing 0.5
```

# briefing

## SITAC

L'héliport de Naqoura a été capturé par les Rouge.
Les alliés en présence veulent reprendre Naqoura au plus vite, ils disposent malheureusement d'une force au sol très limitée.
Appuyez Eglantine (le convoi allié) jusqu'à l'Héliport de Naqoura.

![image](https://user-images.githubusercontent.com/10455897/147579696-faa1c1e2-0bfd-42d2-a761-68ff45a23a93.png)

## ATO

**mission en cours de préparation**

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 502-01 | Archer | CAS (2 à 4 avions) - départ de Mezzeh
| 502-02 | Nitro  | CAS (2 à 4 avions) - départ de Mezzeh
| 502-03 | Blade  | CAS (1 à 4 hélicoptères) - départ de Rosh Pina
| 502-04 | Bengal | Transport (1 à 4 hélicoptères) - départ de Rosh Pina
| 502-05 | Lucid  | SEAD (2 à 4 avions - optionnel) - départ de Mezzeh
| 502-06 | MAGIC  | Combined Arms (optionnel, contrôle d'Eglantine)

## MISSION FLOW

**mission en cours de préparation**

- T1 : Départ
- T2 : Rejoindre Eglantine à proximité de Haifa
- T2 bis : SEAD par Lucid sur Naqoura
- T3 : Escorter Eglantine jusqu'à Naqoura
- T4 : RTB

## TARGET & OBJECTIVES

|MOA ZONE|DMPI|Valeur|
|--|--|--|
|-|Eglantine - Convoi allié doit rester en vie|Fort|

## MANDATORIES & LIMITATIONS

Armement : 
- pas de bombe à fragmentation en zone Urbaine
- pas de bombe non guidée en ville
- pas de missile non guidé en ville

Aéroports ouverts : 
- Mezzeh
- Rosh Pina
- Haifa

Aéroports libérables: 
- Naqoura

Nombre d'appareils : 
- 1 seul appareil par participant (+1 appareil par CSAR).

JTAC Haifa (XB93):
2 unités JTAC sont disponibles sur Haifa (à déplacer via Combined Arms)

```
-jtac#U36SXB9134531838, side blue, spacing 0.2, laser 1688
-jtac#U36SXB9134531838, side blue, spacing 0.2, laser 1687
```

## FREQ PLAN

**mission en cours de préparation**

|NOM FLIGHT|FREQ|
|--|--|
|Archer| V02
|Bengale| V09
|Blade| V10
|Nitro| V06
|Lucid| V15

## WHAT IF 
échec de mission: 
- Vous perdez si Eglantine est totalement détruit

succés mission:
- Vous gagnez si Naqoura est libéré

Le divert Helico sur Naqoura n'est disponible que si: 
- l'aéroport a été libéré (rouges détruits sur la zone)
- l'aéroport a été capturé (infanterie bleue déployée sur la zone, pensez à prendre des troupes)
