# Cahier des charges
JnX ("Json and Xml") est un projet d’interpréteur fait dans le cadre du cours de compilateurs (3ème année, bachelor DLM).\

## Spécifications
* Langage : python 
  * Yacc 
  * Lex
* Parsing en arbre AST
* Interpréteur récursif (arbre AST -> JSON)
* Gestion de variables (boucle foreach)

## Objectifs
L'objectif de JnX est de transformer un document Xml en JSon. De plus, JnX offre l'ajout de structures de contrôle (foreach) pour factoriser l'écriture des données du document XML (qui est donc un doccument jnx).

### XML -> JSon
Nous nous basons sur des documents XML décrivant des données. Par exemple, en partant d'un XML décrivant une recette : 

```
 <recipe name="Chocolate chip bars">
   <author>Carol Schmidt</author>
   <ingredients>
     <item>2/3 C butter</item>      
     <item>2 C brown sugar</item>
     <item>1 tsp vanilla</item>     
     <item>1 3/4 C unsifted all-purpose flour</item>
     <item>1 1/2 tsp baking powder</item>
     <item>1/2 tsp salt</item>      
     <item>3 eggs</item>
     <item>1/2 C chopped nuts</item>
     <item>2 cups (12-oz pkg.) semi-sweet choc. chips</item>
   </ingredients>
 </recipe>
```

En appliquant JnX sur ce XML, on obtient le JSon suivant : 

```
{
  "recipe": {
    "-name": "Chocolate chip bars",
    "author": "Carol Schmidt",
    "ingredients": {
      "item": [
        "2/3 C butter",
        "2 C brown sugar",
        "1 tsp vanilla",
        "1 3/4 C unsifted all-purpose flour",
        "1 1/2 tsp baking powder",
        "1/2 tsp salt",
        "3 eggs",
        "1/2 C chopped nuts",
        "2 cups (12-oz pkg.) semi-sweet choc. chips"
      ]
    }
  }
}
```

### Structure de contrôle : Foreach