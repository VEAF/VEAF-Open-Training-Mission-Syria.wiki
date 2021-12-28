# récapitulatif

|Numéro|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| S503 | CAS | 2 à 6 | xxx | oo | 1h


# paramétrage 

Copier / coller dans le chat de DCS : 

```
/secu login
/alias N33:15:26E35:45:51 -point YB58
/alias U36SYB6040388494 -point ANTENNA 
/alias U36SYB5758091493 -point ANTENNA2
/alias N33:16:32E35:48:21 -sa18 
/alias N33:18:13E35:47:44 -manpads, radius 2500
/alias N33:18:42E35:47:25 -armor, dest YB58
/alias N33:19:53E35:46:04 -armor
/alias N33:19:53E35:46:04 -transport, dest YB58
```

# briefing

## SITAC

Les ennemis essaient de prendre le complexe industriel situé en YB58 près de Majdal Shams.
Nous devons les en empêcher.

![image](https://user-images.githubusercontent.com/172286/147585773-9eeb8d19-d651-4341-82d2-b864ee4d3420.png)

## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| PAC01 | Biche | CAS (2 à 4 hélicoptères d'attaque)
| PAC01 | Archer | CAS (2 appareils)

## MISSION FLOW

- T1 : Archer décolle de Mezzeh
- T2 : Biche décolle de Rosh Pina
- T3 : Biche et Archer se rejoignent sur la zone

## TARGET & OBJECTIVES

![image](https://user-images.githubusercontent.com/172286/147587645-f16833da-73d1-4ccb-b4ca-e4310a25bd9b.png)

|MOA ZONE|DMPI|Valeur|
|--|--|--|
|YB5|Complexe industriel|Fort|

## MANDATORIES & LIMITATIONS

Pas de munitions cluster.

Aéroports ouverts : 
- tous

1 seul appareil par participant.

## FREQ PLAN

|NOM FLIGHT|FREQ|
|--|--|
|BLUE| V5  
|GREEN | V8 
|PACKAGE/AWACS | U13
|DIVERT (BESLAN) | U03

## WHAT IF 

condition de changement de la mission (échec, passage à l'objectif suivant, etc)
