# Cahier des charges
JnX ("Json and Xml") est un projet d’interpréteur fait dans le cadre du cours de compilateurs (3ème année, bachelor DLM).\

## Spécifications
* Langage : python 
  * Yacc 
  * Lex
* Parsing en arbre AST
* Interpréteur récursif (arbre JnX-> XML)
  * Gestion de variables (boucle foreach)
* Interpréteur récursif (XML -> JSon)

## Objectifs
L'objectif de JnX est de transformer un document JnX en Xml, puis Xml en JSon. JnX offre l'ajout de structures de contrôle (foreach) pour factoriser l'écriture des données du document XML.\
L'interprétation d'un document JnX rend un document XML et un document JSon.

### JnX -> XML
En partant du JnX suivant :
```
<?jnx version="1.0" encoding="UTF-8"?>

<jnx:var name="test">
    <jnx:value>132</jnx:value>
    <jnx:value>112</jnx:value>
    <jnx:value>12</jnx:value>
</jnx:var>

 <!-- un premier marin -->
<marin id="12">
    <nom>Surcouf</nom>
    <prenom>Robert</prenom>
    <remarque  lang="FR">Capitaine corsaire</remarque>

    <history-pieces>
        <jnx:foreach name="itVal" in="test" >
            <pieces>
                <jnx:get name="itVal">
            </pieces>
        </jnx:foreach>
    </history-pieces>

    <history-object>
        <jnx:for from="1" to="4" step="2" name="it" >
            <object>
                <jnx:get name="it">
            </object>
        </jnx:for>
    </history-object>
</marin>
```
L'interpreteur construit le XML :
```
<?xml version="1.0" encoding="UTF-8"?>

 <!-- un premier marin -->
<marin id="12">
    <nom>Surcouf</nom>
    <prenom>Robert</prenom>
    <remarque  lang="FR">Capitaine corsaire</remarque>

    <history-pieces>
        <pieces>132</pieces>
        <pieces>112</pieces>
        <pieces>112</pieces>
    </history-pieces>

    <history-object>
        <object>1</object>
        <object>3</object>
    </history-object>
</marin>
```

### [optionnel] XML -> JSon
Depuis le XML précédent, le traducteur ressort le JSon suivant :
```
{
  "marin": {
    "-id": "12",
    "nom": "Surcouf",
    "prenom": "Robert",
    "remarque": {
      "-lang": "FR",
      "#text": "Capitaine corsaire"
    },
    "history-pieces": {
      "pieces": [
        "132",
        "112",
        "112"
      ]
    },
    "history-object": {
      "object": [
        "1",
        "3"
      ]
    }
  }
}
```