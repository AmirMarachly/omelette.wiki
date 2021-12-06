![](https://i.imgur.com/pW7K0Xp.png)

Projet Compilateur

<font size="4pt"><sup>*Semestre automne 2021*</sup></font>

###### tags: `Compilateur`

# <font size="8pt"><b>Cahier des charges : </b></font>

<font size="4pt"><strong>Nom du projet : </strong>Omelette</font> 

<font size="3pt">_**Professeurs**_</font>

François Tièche

<font size="5pt"><b>Table des matières : </b></font>

---

[TOC]

---

## 1. Programmation d'un compilateur

Dans le cadre du cours *Compilateur* de 3<sup>ème</sup> année à la HE-Arc, un programme de compilation doit être réalisé sous forme de projet. 

Il doit:
- être réalisé en python, les analyseurs lexicaux et syntaxiques basés sur `PLY`.
- produire le résultat par la construction d'un arbre syntaxique.
- les étapes intermédiaires, tels que *lexèmes*, *AST*, *couture, et autres, doivent être facilement accessibles.
- documentation du code.


## 2. Objectifs

L'objectif de ce projet est de concevoir un langage de programmation qui implémente un certain nombre de fonctionnalités. Les objectifs principaux sont les suivants: 
- Implémentation de l'assignation.
- Implémentation des opérateurs: 
    - Addition
    - Soustraction
    - Multiplication
    - Division
    - Puissance
    - ou
    - et
    - pas
- Gestion des priorités d'opération
- Implémentation des conditions : 
    - si...sinon...
    - est-ce que ... ? oui:... non:...
- Implémentation d'une boucles : 
    - tant que
- Implémentation des fonctions:
    - afficher


## 3. Descriptions et spécifications

Une suite d'instructions sont séparées par des `puis` ou des virgules `,`. Celles-ci forment des phrases qui se terminent par un point `.`. Un programme est une suite de phrases.

Il existe deux types de tests, le premier est représenté sous la forme suivante :
`si ... alors ... sinon ...`. 
Il est simple mais devient difficile à visualiser dans le cas d'imbrication. Dans ce cas, il est conseillé d'utiliser le deuxième type de test:
`est-ce que ... ? oui: ... non: ... `
Un test est toujours suivis du "else" (`sinon` dans le premier cas, `non:` dans le deuxième). Si ce dernier doit être vide, il est suivi du mot-clé `rien`.

Les opérateurs `==` et `!=` sont décris respectivement par `est` et `n'est pas`.


## 4. Exemples du langage

### Exemple de boucle :
```
x prend 0 comme valeur.
Tant que x est plus petit que 3 alors afficher variable
puis incrementer x de 1, 
afficher "----".
```
Résultat:
```
0
----
1
----
2
----
```


### Exemple de test : 
#### 1

```
t prend vrai comme valeur.
Si t est vrai alors afficher "Vrai :)" sinon afficher "Faux :(".
```
Résultat:
```
Vrai :)
```    
#### 2
```
t vaut 2.
x vaut 3.

t est plus grand que 2 ?
oui:
    afficher t.
non:
    t est plus petit que 2 ?
    oui:
        x est plus grand que t ?
        oui:
            afficher x puis afficher t.
        non:
            afficher t.
    non:
        rien.

```
En python :
```python=
t = 1
x = 3
if t > 2:
    print(t)
elif t < 2:
    if x > t:
        print(x)
        print(t)
    else:
        print(t)

```
Résultat : 
```
3
1
```

### Exemple 
```
x prend 1 comme valeur, y prend 6 comme valeur.
tant que x est plus petit que y alors si x est egale a y alors afficher x sinon rien puis incrementer x de 2.
```

## 5. Fonction et typage

### 5.1 Fonctions

- Une fonction est définie et ajouter en tant que mot réservé dans le dictionnaire `reserved_words`.


## 6. Points chauds

- Gestion des priorités d'opération
- Gestion des conditions dans les boucles.