# recapitulatif

**mission en cours de préparation**

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| [S501](Mission-S501) | Escorte / CAS | 2 à 8 | xxx | oo | 1h30

# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :

Alliés
```
/alias U37SBT44561200 -point PALAIS
/alias U37SBT44561200 -infantry, side blue, radius 50
```

Ennemis:
```
# Héliport Qabr as Sitt
/alias U37SBT5442105271 -infantry, side red, defense 0, armor 0, multiplier 2
# CP1 - infantry
/alias U37SBT51460900 -infantry, side red, defense 0, armor 0, multiplier 2, radius 50, spacing 2
/alias U37SBT51460900 -point W3

# CP2 - infantry
/alias U37SBT50571054 -infantry, side red, defense 0, armor 0, multiplier 4, radius 50, spacing 2
/alias U37SBT50571054 -point W4

# CP3 - infantry & light armor
/alias U37SBT47031156 -infantry, side red, defense 0, armor 2, multiplier 2, radius 50, spacing 2
/alias U37SBT47031156 -point W5

# armor (uniquement si flight CAS disponible)
/alias U37SBT558031 -armor, side red, defense 0, radius 50, spacing 3
/alias U37SBT591012 -armor, side red, defense 0, radius 50, spacing 3
/alias U37SBT446113 -armor, side red, defense 2, radius 50, spacing 3
```

En arrivant sur l'aéroport de Damas:

Alliés, démarrer le convoi NEPTUNE à destination du PALAIS
```
/alias U37SBS685995 -transport, side blue, armor 1, defense 0, size 4, dest PALAIS
```

# briefing

## SITAC

Il faut escorter Neptune depuis l'aéroport international de Damas jusqu'au Palais.

Décollage de Mezzeh:  !! ATTENTION !! menaces Sol/Air probables près du palais, décollage 06 déconseillé !

![sitac](https://user-images.githubusercontent.com/10455897/115787797-056e5880-a3c3-11eb-95a5-fb69316074ce.png)

- 2 groupes de blindés légers et blindés lourds entre W1 et W2
- 1 groupe de blindés + menace AAA possible à 600 mètres au sud du Palais

## ATO

**mission en cours de préparation**

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 501-01 | Archer | CAS (2 à 4 avions)
| 501-01 | Blade | Escorte (1 à 2 hélicoptères)
| 501-01 | Bengal| CAS (1 à 2 hélicoptères)

## MISSION FLOW

**mission en cours de préparation**

- T1 : Départ
- T2 : Rejoindre l'aéroport international de Damas
- T3 : Escorter le convoi (*déclencher le début du convoi*) de l'aéroport (W2
- T4 : RTB

Objectif facultatifs :
- Bengal: libérer Qabr as Sitt

## TARGET & OBJECTIVES

|MOA ZONE|DMPI|Valeur|
|--|--|--|
|-|NEPTUNE - Convoi allié doit rester en vie|Fort|
|-|Qabr as Sitt - doit|Moyen|

## MANDATORIES & LIMITATIONS

Armement : 
- pas de bombe à fragmentation (Combat Urbain)
- pas de bombe non guidée en ville
- pas de missile non guidé en ville

Aéroports ouverts : 
- Mezzeh

Aéroports libérables: 
- Qabr as Sitt

Nombre d'appareils : 
- 1 seul appareil par participant.

## FREQ PLAN

**mission en cours de préparation**

|NOM FLIGHT|FREQ|
|--|--|
|Archer| V02
|Blade| V09
|Bengal| V10

## WHAT IF 
échec de mission. : 
- Vous perdez si Neptune n'arrive pas à destination (ou si plus d'un véhicule est détruit)

Le divert Helico sur Qabr as Sitt n'est disponible que si: 
- l'aéroport a été libéré (rouges détruits sur la zone)
- l'aéroport a été capturé (infanterie bleue déployée sur la zone, pensez à prendre des troupes)
