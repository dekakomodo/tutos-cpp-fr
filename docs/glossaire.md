---
icon: lucide/book-open-text

hide:
  - navigation
  
---
<div class="glossary" markdown>

# Glossaire des termes fréquents


## A
**^^ADRESSE^^ (mémoire)**
: nombre qui exprime l'emplacement d'un objet en mémoire (voir aussi pointeurs et références) 

**^^ARGUMENT^^(d'un fonction)**
: valeur d'un paramètre passé à une fonction

**^^ASSEMBLEUR^^**
: langage de très bas niveau qui demeure lisible aux humains, par exemple *x86*

## B
**^^BIT^^**
: quantité fondamentale en informatique prenant la valeur de `0` ou de `1`

**^^BOOLÉEN^^**
: type de donné primitif qui prend des valeurs vraies ou fausses (`true` ou `false`)

**^^BRANCHEMENT CONDITIONNEL^^**
: instruction de contrôle qui sépare l'execution du code en plusieurs branches dépendamment d'une condition (voir [plus](Section1/le_branchement_conditionnel){ data-preview })

## C
**^^CARACTÈRE^^**
: type de donné primitif qui représente une lettre, un nombre ou un symbole, par exemple *$*

**^^CLASSE^^**
: structure représentant une catégorie d'objet en regroupant des membres, des constructeurs et des méthodes (voir [plus](Section3\les_classes){ data-preview })

**^^COMMENTAIRE^^**
: annotation explicative ajoutée au code sans affecter son fonctionnement

**^^COMPILATEUR^^**
: programme qui traduit le code source (C++) en code objet

**^^CONSTANTE^^**
: objet dont la valeur ne change pas (voir `const`)
    ??? Warning "Attention"
        Ne confondez pas `const` avec `constexpr` ou `consteval`, cette nuance est abordée plus loins.

**^^CONSTRUCTEUR^^** (d'une classe)
: fonction appelée lors de l'instanciation d'un objet de la classe (ou `struct`)

**^^CONTENEUR^^**
: type de donnée abstrait dont les instances agissent comme une collection d'autres objet, par exemple `std::array`

## D

**^^DÉCLARATION^^** 
: instruction signalant l'existence d'un objet au compilateur 

**^^DÉFINITION^^** 
: instruction demandant au compilateur d'allouer de la mémoire pour un objet et potentiellement lui attribuer une valeur ou donnant l'implémentation d'une fonction ou classe

**^^DESTRUCTEUR^^** (d'une classe)
: fonction appelée juste avant la destruction d'un objet de la classe

## E
**^^ENCAPSULATION^^**
: pratique consistant à masquer l'accès de membres d'une classe au reste du programme et souvent de limiter cet accès par l'entremise de méthodes spéciales (voir méthodes d'obtention et de réglage)

**^^ÉNUMÉRATION^^**
: structure dont les instances peuvent représenter une de plusieurs valeurs numériques prédéfinies

**^^EXPLICITE^^** (constructeur d'une classe)
: terme indiquant qu'un objet ne peut être construit implicitement par ce constructeur

## F

**^^FONCTION^^**
: bloc de code que l'on peut appeler qui exécute des instructions et peut retourner une valeur

**^^FONCTION MEMBRE^^**
: fonction appartenant à une classe ou à une structure et pouvant accéder à ses membres

**^^FONCTION SURCHARGÉE^^**
: fonction comportant le même nom q'une autre fonction, mais possédant une signature différente

## G

**^^GABARIT^^** (modèle)
: mécanisme permettant de définir des fonctions ou des classes indépendamment des types de données qu'elles manipulent

## H

**^^HÉRITAGE^^**
: mécanisme permettant à une classe d'obtenir (*hériter*) les membres d'une autre classe (voir aussi classes de base et classes dérivées)

## I

**^^IDENTIFICATEUR^^**
: nom formel donné à un élément du programme, par exemple une variable, une fonction ou une classe

**^^INCLUSION^^**
: directive permettant d'inclure le contenu d'un fichier d'en-tête au fichier source (voir `#include`)

**^^INITIALISATION^^**
: attribution d'une valeur initiale à un objet lors de sa création

**^^INSTANCIATION^^**
: création d'un objet à partir d'une classe ou d'un modèle

**^^INSTRUCTION^^**
: unité de code représentant une opération à effectuer par le programme

## L

**^^LIBRAIRIE^^**
: ensemble de fonctionnalités prédéfinies pouvant être utilisées dans un programme

**^^LITTÉRAL^^**
: valeur constante écrite directement dans le code source, par exemple `42`, `'a'` ou `"bonjour"`

## M

**^^MÉMOIRE^^**
: espace où le programme stocke les données qu'il utilise lors de son exécution (voir *stack* et *heap*)

**^^MÉTHODE^^**
: fonction membre d'une classe ou d'une structure

**^^MODIFICATEUR D'ACCÈS^^**
: mot-clé déterminant quels éléments du programme peuvent accéder aux membres d'une classe (`public`, `private` ou `protected`)

## N

**^^NAMESPACE^^** (espace de noms)
: mécanisme permettant de regrouper des identificateurs sous un même nom afin d'éviter les conflits de noms

**^^NULLPTR^^**
: mot-clé représentant un pointeur nul, c'est-à-dire un pointeur ne désignant aucun objet

## O

**^^OBJET^^**
: instance d'un type de donnée possédant un état et une durée de vie

**^^OPÉRATEUR^^**
: symbole ou mot-clé représentant une opération effectuée sur une ou plusieurs valeurs, par exemple `+` ou `==`

**^^OPÉRATEUR SURCHARGÉ^^**
: opérateur dont le comportement est redéfini pour un type de donnée particulier

## P

**^^PARAMÈTRE^^** (d'une fonction)
: variable déclarée dans la signature d'une fonction qui recevra une valeur lors de son appel

**^^POINTEUR^^**
: objet qui emmagasine l'adresse mémoire d'un autre objet ou ne désignant aucun objet (voir aussi `nullptr`)

**^^PORTÉE^^** (*scope*)
: région du programme (bloc) où un identificateur peut être utilisé

**^^PRÉPROCESSEUR^^**
: programme exécutant des directives particulières sur le code source avant sa compilation, par exemple `#include` et `#define`

## Q

## R

**^^RÉFÉRENCE^^**
: alias donnant accès à un objet existant sans en créer une copie

**^^RETOUR^^** (d'une fonction)
: valeur transmise par une fonction à l'endroit où elle a été appelée

**^^RUNTIME^^** (temps d'exécution)
: période durant laquelle un programme est exécuté

## S

**^^SIGNATURE^^** (d'une fonction)
: ensemble constitué du nom d'une fonction et des types de ses paramètres permettant de la distinguer d'autres fonctions

**^^STRUCTURE^^** (`struct`)
: structure agissant comme une classe, mais utilisant `public` comme modificateur d'accès par défaut

## T

**^^TABLEAU^^**
: collection d'éléments d'un même type de donnée stockés de manière contiguë en mémoire

**^^TYPE DE DONNÉE^^**
: caractéristique d'une valeur ou d'un objet déterminant les opérations qu'on peut lui effectuer et la manière dont ses données sont interprétées

**^^TYPE PRIMITIF^^**
: type de donnée fondamental du langage, par exemple `int`, `char`, `bool` ou `double`

## U


## V

**^^VARIABLE^^**
: objet identifié permettant d'accéder à sa valeur

**^^VALEUR DE RETOUR^^**
: valeur transmise par une fonction à l'endroit où elle a été appelée (voir `return`)

## W

## X

## Y

## Z
</div>


