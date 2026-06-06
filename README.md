# 🐍 Séance 4 — Python Pratique (sans fonctions)

> **Objectif :** Consolider toutes les bases vues jusqu'ici à travers des exercices progressifs.  
> **Thèmes couverts :** variables, input, conditions, boucles, random, listes, logique complète.

---

## 🧠 Rappel Général *(5–10 min)*

### Variables
Stocker une valeur.
```python
age = 14
nom = "Ali"
```

### Input
Récupérer des informations de l'utilisateur.
```python
age = int(input("Age : "))
```

### Conditions
Prendre une décision.
```python
if age >= 18:
    print("Majeur")
else:
    print("Mineur")
```

### Boucle `for`
Répéter un nombre de fois défini.
```python
for i in range(5):
    print(i)
```

### Boucle `while`
Répéter tant qu'une condition est vraie.
```python
while x < 5:
    x += 1
```

### Listes
Stocker plusieurs valeurs.
```python
notes = [12, 15, 18]
notes.append(20)
```

---

## 🟢 Exercices Faciles

### Exercice 1 — Bonjour !
Demander un prénom et afficher `"Bonjour prénom"`.

<details>
<summary>✅ Correction</summary>

```python
prenom = input("Prenom : ")
print("Bonjour", prenom)
```
</details>

---

### Exercice 2 — Carré d'un nombre
Demander un nombre et afficher son carré.

<details>
<summary>✅ Correction</summary>

```python
n = int(input("Nombre : "))
print(n * n)
```
</details>

---

### Exercice 3 — Compter jusqu'à 10
Afficher les nombres de 1 à 10.

<details>
<summary>✅ Correction</summary>

```python
for i in range(1, 11):
    print(i)
```
</details>

---

### Exercice 4 — Majeur ou mineur
Demander un âge et afficher `"Majeur"` ou `"Mineur"`.

<details>
<summary>✅ Correction</summary>

```python
age = int(input("Age : "))

if age >= 18:
    print("Majeur")
else:
    print("Mineur")
```
</details>

---

### Exercice 5 — Parcourir une liste
Créer une liste `[1, 2, 3, 4, 5]` et afficher chaque nombre.

<details>
<summary>✅ Correction</summary>

```python
liste = [1, 2, 3, 4, 5]
for n in liste:
    print(n)
```
</details>

---

## 🟡 Exercices Moyens

### Exercice 6 — Nombres pairs
Afficher les nombres pairs de 1 à 20.

<details>
<summary>✅ Correction</summary>

```python
for i in range(1, 21):
    if i % 2 == 0:
        print(i)
```
</details>

---

### Exercice 7 — Remplir une liste
Demander 5 nombres et les stocker dans une liste.

<details>
<summary>✅ Correction</summary>

```python
nombres = []

for i in range(5):
    n = int(input("Nombre : "))
    nombres.append(n)

print(nombres)
```
</details>

---

### Exercice 8 — Somme d'une liste
Afficher la somme de tous les éléments d'une liste.

<details>
<summary>✅ Correction</summary>

```python
liste = [4, 6, 2, 8]
somme = 0

for n in liste:
    somme += n

print(somme)
```
</details>

---

### Exercice 9 — Deviner le nombre *(1 tentative)*
Deviner un nombre aléatoire entre 1 et 10 en une seule tentative.

<details>
<summary>✅ Correction</summary>

```python
import random
secret = random.randint(1, 10)

n = int(input("Devine : "))

if n == secret:
    print("Bravo")
else:
    print("Perdu")
```
</details>

---

### Exercice 10 — Maximum d'une liste
Afficher le plus grand nombre d'une liste **sans utiliser `max()`**.

<details>
<summary>✅ Correction</summary>

```python
liste = [3, 8, 2, 10, 5]
maxi = liste[0]

for n in liste:
    if n > maxi:
        maxi = n

print(maxi)
```
</details>

---

## 🔴 Exercices Difficiles

### Exercice 11 — Nombre mystère infini
Deviner le nombre aléatoire avec autant de tentatives que nécessaire (boucle infinie).

<details>
<summary>✅ Correction</summary>

```python
import random
secret = random.randint(1, 20)

while True:
    n = int(input("Devine : "))
    if n == secret:
        print("Gagné !")
        break
```
</details>

---

### Exercice 12 — Somme jusqu'à 0
Demander des nombres jusqu'à ce que l'utilisateur tape `0`, puis afficher la somme.

<details>
<summary>✅ Correction</summary>

```python
somme = 0

while True:
    n = int(input("Nombre (0 pour stop) : "))
    if n == 0:
        break
    somme += n

print(somme)
```
</details>

---

### Exercice 13 — Moyenne aléatoire
Créer une liste de 10 nombres aléatoires et afficher leur moyenne.

<details>
<summary>✅ Correction</summary>

```python
import random
liste = []

for i in range(10):
    liste.append(random.randint(1, 20))

print(sum(liste) / len(liste))
```
</details>

---

### Exercice 14 — Compter les grands nombres
Afficher combien de nombres sont supérieurs à 10 dans une liste.

<details>
<summary>✅ Correction</summary>

```python
liste = [5, 12, 18, 3, 20, 9]
compteur = 0

for n in liste:
    if n > 10:
        compteur += 1

print(compteur)
```
</details>

---

### Exercice 15 ⭐⭐⭐ — Jeu complet avec tentatives
Jeu de devinette avec **5 tentatives** et les indices `"Trop petit"` / `"Trop grand"`.

<details>
<summary>✅ Correction</summary>

```python
import random
secret = random.randint(1, 50)
tentatives = 5

while tentatives > 0:
    n = int(input("Devine (1-50) : "))

    if n == secret:
        print("Bravo, tu as trouvé !")
        break
    elif n < secret:
        print("Trop petit")
    else:
        print("Trop grand")

    tentatives -= 1

if tentatives == 0:
    print("Perdu ! C'était", secret)
```
</details>

---

## 🎯 Bilan de la séance

| Niveau | Exercices | Concepts clés |
|--------|-----------|---------------|
| 🟢 Facile | 1 à 5 | variables, input, for, if, liste |
| 🟡 Moyen | 6 à 10 | modulo, append, random, algorithme max |
| 🔴 Difficile | 11 à 15 | while, break, accumulation, logique complète |

---

## 🔜 Prochaine séance

**Dictionnaires + Fonctions + Mini-jeu complet** 🚀
