---
title: "2.5 Python - Dictionnaires - Solution"
description: "Découvre les dictionnaires en Python, des structures clé-valeur, et entraîne-toi à les manipuler."
show_toc: true
parent: "2.5 Python - Dictionnaires"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-5-python-dictionnaires/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

Les missions s'enchaînent comme dans le notebook : chaque mission repart du dictionnaire `wildcodeschool` tel que l'a laissé la mission précédente.

## Mission 1

> Voici un dictionnaire qui contient, pour chaque formation de la Wild Code School, le nombre de campus français qui la proposent.
>
> Trouve un moyen d'afficher uniquement les clés dont la valeur est de type `int`.

```python
wildcodeschool = {
  "data_analyst": 4,
  "data_scientist": 2,
  "dev_web": "13"
}

for cle, valeur in wildcodeschool.items():
    if type(valeur) == int:   # on vérifie le type de la valeur
        print(cle)
```

`items()` fournit les paires clé-valeur : on récupère à la fois la clé (pour l'afficher) et la valeur (pour tester son type). La valeur de `"dev_web"` est la chaîne `"13"`, de type `str` : sa clé n'est pas affichée.

## Mission 2

> Avec le même dictionnaire, trouve un moyen d'afficher toutes les valeurs dont la clé contient la lettre « e ».

```python
for cle, valeur in wildcodeschool.items():
    if "e" in cle:
        print(valeur)
```

L'opérateur `in` teste si la lettre est présente dans la chaîne `cle`. `"data_analyst"` ne contient pas de « e » : seules les valeurs de `"data_scientist"` et `"dev_web"` sont affichées.

## Mission 3

> Dans le même dictionnaire, change le type de la valeur de la clé `"dev_web"` pour qu'elle devienne un `int`.
>
> Ajoute ensuite une nouvelle paire clé-valeur `"total_campus": 19`, en utilisant une **méthode de dictionnaire**.

```python
wildcodeschool["dev_web"] = int(wildcodeschool["dev_web"])   # "13" devient 13
print(wildcodeschool)

wildcodeschool.update({"total_campus": 19})
print(wildcodeschool)
```

`update()` ajoute (ou remplace) les paires du dictionnaire qu'on lui donne. Sans méthode, `wildcodeschool["total_campus"] = 19` donne le même résultat.

## Mission 4

> Reprends le dictionnaire obtenu à la mission 3 et supprime les paires clé-valeur :
> - `'dev_web': 13` en utilisant une méthode ;
> - `'total_campus': 19` en utilisant une autre méthode.

```python
wildcodeschool.pop("dev_web")
print(wildcodeschool)

del wildcodeschool["total_campus"]
print(wildcodeschool)
```

`pop()` supprime la paire de la clé indiquée (et renvoie sa valeur). `del` est une instruction de Python plutôt qu'une méthode : si tu veux une seconde méthode de dictionnaire, `wildcodeschool.popitem()` supprime la dernière paire ajoutée, ici `'total_campus': 19`.

## Mission 5

> Toujours avec le dictionnaire `wildcodeschool`, tel qu'il est à la fin de la mission 4, trouve un moyen d'afficher ses clés dans l'ordre alphabétique.

```python
cles = list(wildcodeschool.keys())   # on transforme les clés en liste
cles.sort()                          # puis on trie la liste
print(cles)
```

Avec le dictionnaire de la mission 3 (avant les suppressions), le même code affiche `['data_analyst', 'data_scientist', 'dev_web', 'total_campus']`.

## Mission 6

> Écris un programme qui renvoie les mêmes éléments que la méthode **values()**, sous forme de liste.
>
> Par exemple, pour `{'a': 1, 'b': 2, 'c': 3}`, il crée `[1, 2, 3]`.

```python
dico = {'a': 1, 'b': 2, 'c': 3}

valeurs = []
for cle in dico:              # parcourir un dictionnaire, c'est parcourir ses clés
    valeurs.append(dico[cle])
print(valeurs)
```

Le même programme sur le dictionnaire `wildcodeschool` :

```python
valeurs = []
for cle in wildcodeschool:
    valeurs.append(wildcodeschool[cle])
print(valeurs)
```

Pour comparer, `list(dico.values())` donne directement le même résultat. Quand tu auras vu les fonctions, tu pourras écrire ce programme une seule fois dans une fonction (`def`) et l'appeler sur n'importe quel dictionnaire.
