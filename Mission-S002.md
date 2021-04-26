# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
S002-Attaque de l'usine de SCUD| Strike/SEAD/CAP|       4 et + |	xxxx 	|ooo 	|1h30

# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :


```
Dans le menu F10 : Activer la Combat Zone SCUD Factory

/secu login
/alias U37SCU0477856197 -point SCUD
/alias U37SCU0150289523 -convoy!120, side red, size 5, defense 4, armor 3, dest SCUD, name TIGER
```

Avant le takeoff (si CAP bleue): 
```
/air start CAP-Tabqa-Su27-Fox1/Excellent/1 silent
```

Factultatif suivant situation A/A et/ou pour finir la mission: 
```
/air start CAP-Tabqa-Mig29S-Fox3/Excellent/2 silent
```

# briefing

## SITAC

Une usine de missiles SCUD est entrée en activité après l'arrivée d'un convoi ennemi dans la nuit.
Un deuxième convoi a été repéré dans la banlieue Ouest de Hama.
Nous ne pouvons pas laisser l'ennemi produire ses armes longues portée.
Objectif principal: détruire l'usine de SCUD
Objectif secondaire: trouver et détruire le deuxième convoi arrivant du Nord

![SITAC](https://user-images.githubusercontent.com/1569394/116091898-984e1200-a6a5-11eb-962d-c676e5892a21.png)

## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 502-01 | Archer | Strike (2 à 4 appareils) 
| 502-01 | Ninja  | Strike (2 à 4 appareils) 
| 502-01 | Lucid  | SEAD (2 à 4 appareils)
| 502-01 | Gunstar| CAP (2 à 4 appareils)

## MISSION FLOW

- T1 : Départ (Gunstar, Lucid, Archer, Ninja)
- T2 : CAP Gunstar en place
- T3 : SEAD par Lucid au profit d'Archer et Ninja
- T4 : Strike Usine par Archer, Recherche convoi Ninja
- T5 : Destruction convoi
- T6 : RTB (Archer, Ninja, Lucid, Gunstar)

Objectif facultatifs :
- Blindés et SAM dans la zone et sur le convoi


## TARGET & OBJECTIVES

|MOA ZONE|DMPI|Valeur|
|--|--|--|
|SCUD Factory|Usine - détruire|Fort|
|Hama|Convoi ennemi - détruire|Fort|
|SCUD Factory|Défenses ennemies - détruire|Faible|

Probabilité des défenses S/A : 
- Présence AAA :  Très forte
- Présence SHORAD type SA9, SA13 :  Très forte
- Présence SAM type SA8, SA15, SA19 :  Très forte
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
|Gunstar| V13
|Lucid| V15
|Package| U15 (awacs)
|DIVERT | Wujah


## WHAT IF 
échec de mission. : 
- Vous perdez tous les appareils

