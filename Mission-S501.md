# recapitulatif

**mission en cours de préparation**

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| [S001](Mission-S001) | Défense de Wujha Al Hajar |CAS / (SEAD?) | 2 à 4 | xxx | oo | 1h00

# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :

Alliés
```
/alias U37SBT44561200 -point PALAIS
/alias U37SBT44561200 -infantry, side blue, radius 50
/alias U37SBS685995 -transport, side blue, armor 1, defense 0, size 4, dest PALAIS
```

Ennemis:
```
# Héliport Qabr as Sitt
/alias U37SBT5442105271 -infantry, side red, defense 0, armor 0, multiplier 2
# CP1 - infantry
/alias U37SBT51460900 -infantry, side red, defense 0, armor 0, multiplier 2, radius 50, spacing 2
# CP2 - infantry
/alias U37SBT50571054 -infantry, side red, defense 0, armor 0, multiplier 4, radius 50, spacing 2
# CP3 - infantry & light armor
/alias U37SBT47031156 -infantry, side red, defense 0, armor 2, multiplier 2, radius 50, spacing 2
```

En arrivant sur l'aéroport de Damas:

Alliés, démarrer le convoi NEPTUNE à destination du PALAIS
```
/alias U37SBS685995 -transport, side blue, armor 1, defense 0, size 4, dest PALAIS
```

# briefing

## SITAC

**mission en cours de préparation**

Un convoi russe tente de conquérir l'aéroport de Wujha Al Hajar.
Il est impératif de le stopper avant qu'il n'arrive sur place, les forces de défense seraient rapidement submergées !

![SITAC CLOSE](https://user-images.githubusercontent.com/172286/115141818-a1543900-a03e-11eb-987f-f182d5aa9d5d.png)

## ATO

**mission en cours de préparation**

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 502-01 | Archer | CAS (2 à 4 appareils)
| 502-01 | Ninja | SEAD (1 à 2 appareils)

## MISSION FLOW

**mission en cours de préparation**

- T1 : Départ (Archer, Ninja)
- T2 : (optionnel) SEAD par Ninja au profit d'Archer
- T3 : Prise de position et observation sur zone (Archer)
- T4 : Destruction du convoi, BDA (Archer)
- T4 : RTB (Archer, Ninja)

Objectif facultatifs :
- neutraliser les défenses anti-aériennes dans la zone.

## TARGET & OBJECTIVES

|MOA ZONE|DMPI|Valeur|
|--|--|--|
|WUJAH|Base aérienne - doit rester alliée|Fort|
|WUJAH|Convois ennemi - détruire|Fort|
|WUJAH|Défenses ennemies - détruire|Faible|

Probabilité des défenses S/A : 
- Presence AAA type ZU23 :  Très forte
- Presence SHORAD type SA9, SA13 :  Très forte
- Présence de manpads : peu probable.

## MANDATORIES & LIMITATIONS

Armement : 
- pas de bombe à fragmentation

Aéroports ouverts : 
- Aucune restriction

Nombre d'appareils : 
- 1 seul appareil par participant.

## FREQ PLAN

**mission en cours de préparation**

|NOM FLIGHT|FREQ|
|--|--|
|Archer| V02
|Ninja| V07
|DIVERT | Wujah

## WHAT IF 
échec de mission. : 
- Vous perdez si Neptune n'arrive pas à destination (ou si plus d'un véhicule est détruit)

Le divert Helico sur Qabr as Sitt n'est disponible que si: 
- l'aéroport a été libéré (rouges détruits sur la zone)
- l'aéroport a été capturé (infanterie bleue déployée sur la zone)

