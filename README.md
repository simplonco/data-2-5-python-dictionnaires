---
title: "2.5 Python - Dictionnaires"
description: "Découvre les dictionnaires en Python, des structures clé-valeur, et entraîne-toi à les manipuler."
show_toc: true
---

## Introduction

Tout comme les listes, cette structure de données s'avère extrêmement utile !

Un **dictionnaire** comprend des **clés** (telles que "Alex", "Ben", etc.) auxquelles sont associées des **valeurs** (comme 5, 10, etc.).

Dans l'exemple suivant, nous avons **5 clés**, chacune ayant une seule **valeur** attribuée.

Par exemple, la **clé** "Alex" renferme la **valeur** 5.

![](images/exemple-dictionnaire.png)

## Objectifs

- ✅ Acquérir une compréhension du concept de dictionnaire
- ✅ Pratiquer la manipulation de dictionnaires

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.5 Python - Dictionaries Introduction"](https://simplonco.github.io/data-2-5-python-dictionaries-introduction/)

## Les dictionnaires

![](images/dictionnaire-vs-liste.png)

L'image ci-dessus montre la différence essentielle qu'il y a entre les dictionnaires et les listes. Quand dans le cas de la liste on accède à un élément grâce à son index, dans le cas d'un dictionnaire on y accède grâce à sa clé. Le dictionnaire fonctionne donc comme un système **clé-valeur**.

```python
# dictionnaire
print(grades_dictionnary["John"])
# A
# liste
print(grades_list[0])
# A
```

" Pourquoi utiliser une clé plutôt qu'une valeur numérique ? J'aimais bien cette option moi", me diras tu. Cela dépend de la situation. Je vais te donner un exemple pour illustrer l'intérêt du dictionnaire.

Imagine que tu veux ranger des données alimentaire par groupes, par exemple des catégories d'aliments (légumes, viandes, féculents...). Les ranger par numéro n'est pas le plus pratique, parce que tu vas avoir besoin d'un document faisant la correspondance entre les numéros pour te rappeler que 1 c'est pour les légumes, 2 pour les viandes, etc. Avec un dictionnaire tu indiqueras directement "viandes" et python te renverra tous les aliments de la catégorie demandée.

```python
food_fridge_dict = {"viandes": ["boeuf", "lapin", "agneau"],
             "légumes": ["courgette", "aubergine", "oignon"]}

food_fridge_list = [["boeuf", "lapin", "agneau"], ["courgette", "aubergine", "oignon"]]
```

Quels sont les viandes disponible dans mon frigo ?

```python
# simplement
print(food_fridge_dict["viandes"])
# ['boeuf', 'lapin', 'agneau']

# fastidieusement (encore plus quand la liste est longue)
print(food_fridge_list[0])
# ['boeuf', 'lapin', 'agneau']
```

Bref, comme tu l'as compris avec ce petit exemple, python te permet de faire différentes choses de différentes façons.

Tout comme une liste, un dictionnaire est une boîte. Il peut donc contenir tout ce qu'on veut. Il peut même avoir d'autres dictionnaires comme valeur ! Mais la clé sera toujours alphanumérique.

```python
house_and_food_dict = {"nourriture": {"légumes": ["courgette", "aubergine", "oignon"],
                                      "viandes": ["boeuf", "lapin", "agneau"]},
                       "mobilier": {"chambre": ["lit", "bureau", "chaise"],
                                    "salon": ["télévision", "table", "bar"]}}
# Comment accéder à la liste de légumes ?
print(house_and_food_dict["nourriture"]["légumes"])
# ['courgette', 'aubergine', 'oignon']
# Comment accéder au mobilier de salon ?
print(house_and_food_dict["mobilier"]["salon"])
# ['télévision', 'table', 'bar']
```

**En manipulant le dictionnaire `house_and_food_dict`, comment accèdes-tu à l'élément "bar" ?**

<details markdown="1">
<summary>Voir la réponse</summary>

```python
house_and_food_dict["mobilier"]["salon"][2]
```

</details>

**Considérant un dictionnaire où chaque clé est associée à une liste de chaînes de caractères (strings) comme valeur, écrivez un code pour récupérer tous les éléments de ces listes qui commencent par la lettre 'C'.**

<details markdown="1">
<summary>Voir la réponse</summary>

```python
# solution_1
for value in a_dict.values():
  for element in value:
    if element.startswith("C"):
      print(element)

# solution_2
for key, values in a_dict.items():
  for element in values:
    if element.startswith("C"):
      print(element)

# solution_3
[v for value in a_dict.values() for v in value if v.startswith("C")]
```

</details>

Les ressources t'aideront à en apprendre d'avantage. Après les avoir regardées, passe au challenge ;-)

**Machine Learnia : les dictionnaires**

[https://www.youtube.com/watch?v=QR-gUWAeLqs](https://www.youtube.com/watch?v=QR-gUWAeLqs)
{:.alert-info}

**5 Advanced Operations Using Dictionaries in Python**

[https://betterprogramming.pub/5-advanced-operations-using-dictionaries-in-python-5f8edb4719fa](https://betterprogramming.pub/5-advanced-operations-using-dictionaries-in-python-5f8edb4719fa)
{:.alert-info}

**Python dictionnaries - W3School**

[https://www.w3schools.com/python/python_dictionaries.asp](https://www.w3schools.com/python/python_dictionaries.asp)
{:.alert-info}

## Challenge

Dans ce challenge tu vas t'entraîner à manipuler des dictionnaires.

Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [2.5 Python - Dictionaries](https://colab.research.google.com/github/simplonco/data-2-5-python-dictionnaires/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### Mission 1

Voici un dictionnaire qui contient, pour chaque formation de la Wild Code School, le nombre de campus français qui la proposent.

```python
wildcodeschool = {
  "data_analyst": 4,
  "data_scientist": 2,
  "dev_web": "13"
}
```

Trouve un moyen d'afficher uniquement les clés dont la valeur est de type `int`.

Résultat attendu :

```text
data_analyst
data_scientist
```

### Mission 2

Avec le même dictionnaire, trouve un moyen d'afficher toutes les valeurs dont la clé contient la lettre « e ».

Résultat attendu :

```text
2
13
```

### Mission 3

Dans le même dictionnaire, change le type de la valeur de la clé `"dev_web"` pour qu'elle devienne un `int`.

Résultat attendu :

```text
{'data_analyst': 4, 'data_scientist': 2, 'dev_web': 13}
```

Ajoute ensuite une nouvelle paire clé-valeur `"total_campus": 19`, en utilisant une **méthode de dictionnaire**.

Résultat attendu :

```text
{'data_analyst': 4, 'data_scientist': 2, 'dev_web': 13, 'total_campus': 19}
```

### Mission 4

Reprends le dictionnaire obtenu à la mission 3 et supprime les paires clé-valeur :
- `'dev_web': 13` en utilisant une méthode ;
- `'total_campus': 19` en utilisant une autre méthode.

Résultat attendu après la première suppression :

```text
{'data_analyst': 4, 'data_scientist': 2, 'total_campus': 19}
```

### Mission 5

Toujours avec le dictionnaire `wildcodeschool`, tel qu'il est à la fin de la mission 4, trouve un moyen d'afficher ses clés dans l'ordre alphabétique.

Résultat attendu :

```text
['data_analyst', 'data_scientist']
```

### Mission 6

Écris un programme qui renvoie les mêmes éléments que la méthode **values()**, sous forme de liste.

Par exemple, pour `{'a': 1, 'b': 2, 'c': 3}`, il crée `[1, 2, 3]`.

```python
dico = {'a': 1, 'b': 2, 'c': 3}
```

Teste-le aussi sur le dictionnaire `wildcodeschool` obtenu à la mission 4 : tu dois obtenir `[4, 2]`.

### Critères de réussite

* Les exercices ont été correctement codés

---

[Voir la solution](solution){:.alert-info}
