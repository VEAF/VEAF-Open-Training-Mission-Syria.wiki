# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
S001-Défense de Wujha Al Hajar| 	CAS |	2 à 4 |	xxx 	|oo 	|1h00

# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :
```
/alias u36SYC4652696450 -armor, side blue, radius 10
/alias u36SYC4652696450 -point C001-Wujha
```

Avant le takeoff : 
```
/alias U36SYC5520894925 -convoy, side red, defense 3, armor 3, spacing 0.5, dest C001-Wujha
```

Factultatif avant le takeoff (plus de defenses, ferme le divert) : 
```
/alias U36SYC5015196779 -sa8, side red, radius 0
/alias U36SYC5019896649 -sa15, side red, radius 0
```

# briefing

## SITAC

Un convoi russe tente de conquérir l'aéroport de Wujha Al Hajar.
Il est impératif de le stopper avant qu'il n'arrive sur place, les forces de défense seraient rapidement submergées !

![SITAC CLOSE](https://user-images.githubusercontent.com/172286/115141818-a1543900-a03e-11eb-987f-f182d5aa9d5d.png)

## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 502-01 | Archer | CAS (2 à 4 appareils)
| 502-01 | Ninja | SEAD (1 à 2 appareils)

## MISSION FLOW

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

|NOM FLIGHT|FREQ|
|--|--|
|Archer| V02
|Ninja| V07
|DIVERT | Wujah


## WHAT IF 
échec de mission. : 
- Vous perdez tous les appareils

Le divert n'est disponible que si : 
- les menaces S/A facultatives sont détruites. Sinon il reste fermé
