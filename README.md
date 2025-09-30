# Tutoriel Complet sur l'Optimisation du Code Python

Ce tutoriel vous guide pas à pas dans l’optimisation de votre code Python pour le rendre plus rapide, plus efficace en mémoire et plus scalable, tout en restant lisible. Chaque section inclut une explication claire suivie du code correspondant, comme si vous aviez un panneau Canvas affichant le code à côté.

**Prérequis :**
- Python 3.8+ installé.
- Connaissances de base en Python (variables, boucles, fonctions, listes).
- Installez les dépendances nécessaires :
  ```
  pip install timeit cProfile memory-profiler numpy numba
  ```
- Un éditeur comme VS Code pour visualiser ce Markdown ou copier le code dans un environnement Canvas.

**Durée estimée :** 2 à 3 heures.

---

## Étape 1 : Comprendre Pourquoi et Quand Optimiser

**Explication :**  
Optimiser, c’est rendre votre code plus rapide ou moins gourmand en ressources. Mais attention : ne commencez pas avant d’avoir un code fonctionnel et clair. Optimisez seulement si :
- Le code est lent avec de grandes données.
- Il consomme trop de mémoire.
- Il doit être réactif (ex. : apps web).  
**Règle d’or :** Mesurez les performances avant d’optimiser (voir Étape 2).

**Exemple :** Voici une fonction simple qui calcule la somme des carrés de 1 à n. Nous l’optimiserons plus tard.

```python
# Fonction non optimisée pour calculer la somme des carrés
def somme_carres(n):
    total = 0
    for i in range(1, n+1):  # Boucle O(n)
        total += i ** 2  # Calcul du carré et addition
    return total

# Test avec un grand n
print(somme_carres(1000000))
```

**Tâche :** Mesurez le temps d’exécution de cette fonction avec `time.time()` pour n=1000000.

---

## Étape 2 : Mesurer les Performances (Profiling)

**Explication :**  
Avant d’optimiser, identifiez les parties lentes avec des outils comme :
- `timeit` : Pour tester de petits morceaux de code.
- `cProfile` : Pour profiler tout un script.
- `memory_profiler` : Pour l’usage mémoire.  
**Astuce :** Concentrez-vous sur les 20% du code qui prennent 80% du temps (règle de Pareto).

**Exemple 1 : Mesure avec timeit**

```python
import timeit

# Code à tester
code = '''
def somme_carres(n):
    total = 0
    for i in range(1, n+1):
        total += i ** 2
    return total
somme_carres(1000000)
'''

# Mesure : exécute 3 fois et prend la moyenne
temps = timeit.timeit(stmt=code, number=3)
print(f"Temps d'exécution moyen : {temps / 3:.4f} secondes")
```

**Exemple 2 : Profilage avec cProfile**

```python
import cProfile

# Même fonction
def somme_carres(n):
    total = 0
    for i in range(1, n+1):
        total += i ** 2
    return total

# Profiler
profiler = cProfile.Profile()
profiler.enable()
somme_carres(1000000)
profiler.disable()
profiler.print_stats(sort='time')  # Trie par temps cumulé
```

**Tâche :** Utilisez `cProfile` pour profiler `somme_carres`. Notez si la boucle est le principal bottleneck.

---

## Étape 3 : Optimisations Algorithmiques

**Explication :**  
Un meilleur algorithme peut réduire la complexité (ex. : de O(n²) à O(n)). Utilisez aussi des structures de données adaptées :  
- Listes pour accès séquentiel.  
- Sets pour recherches rapides (O(1)).  
- Dictionnaires pour associations clé-valeur.

**Exemple 1 : Formule fermée pour somme_carres (O(1) au lieu de O(n))**

```python
# Optimisation avec formule mathématique
def somme_carres_opt(n):
    return n * (n + 1) * (2 * n + 1) // 6  # Formule : sum i² = n(n+1)(2n+1)/6

# Test
print(somme_carres_opt(1000000))  # Instantané
```

**Exemple 2 : Recherche rapide avec un set**

```python
# Non optimisé : recherche dans une liste (O(n))
ma_liste = list(range(1000000))
if 999999 in ma_liste:  # Lent
    print("Trouvé dans la liste")

# Optimisé : recherche dans un set (O(1) en moyenne)
mon_set = set(range(1000000))
if 999999 in mon_set:  # Rapide
    print("Trouvé dans le set")
```

**Tâche :** Écrivez une fonction pour trouver les doublons dans une liste. Optimisez-la avec un set au lieu de boucles imbriquées.

---

## Étape 4 : Utiliser des Idiomes Pythoniques

**Explication :**  
Python offre des constructions rapides et lisibles :  
- List comprehensions > boucles for.  
- Fonctions intégrées comme `sum`, `map`, `filter`.  
- Évitez les variables globales (plus lentes).

**Exemple 1 : List comprehension pour carrés**

```python
# Non optimisé : boucle classique
carrés = []
for i in range(1000000):
    carrés.append(i ** 2)

# Optimisé : comprehension
carrés = [i ** 2 for i in range(1000000)]  # Plus rapide et lisible
```

**Exemple 2 : Somme avec générateur**

```python
# Utilise un générateur pour économiser la mémoire
somme = sum(i ** 2 for i in range(1, 1000001))  # Pas de liste intermédiaire
```

**Tâche :** Convertissez une boucle filtrant les nombres pairs d’une liste en une list comprehension. Mesurez la différence de temps avec `timeit`.

---

## Étape 5 : Vectorisation avec NumPy

**Explication :**  
Pour les calculs numériques, NumPy vectorise les opérations, évitant les boucles lentes de Python. Installez avec :  
```
pip install numpy
```

**Exemple : Somme de carrés avec NumPy**

```python
import numpy as np

# Vectorisé : pas de boucle Python
def somme_carres_numpy(n):
    arr = np.arange(1, n+1)  # Création rapide d’un array
    return np.sum(arr ** 2)  # Calcul vectorisé

# Test
print(somme_carres_numpy(1000000))  # 10-100x plus rapide
```

**Tâche :** Créez une matrice 1000x1000 et calculez la somme de ses éléments avec une boucle vs NumPy. Mesurez la différence.

---

## Étape 6 : Optimisation de la Mémoire

**Explication :**  
Réduisez l’empreinte mémoire avec :  
- Générateurs (yield) pour itérations volumineuses.  
- Éviter les copies inutiles (ex. : `numpy.view`).  
- Profiler avec `memory_profiler` (installez via `pip install memory-profiler`).

**Exemple : Générateur pour carrés**

```python
# Générateur : économise la mémoire
def gen_carres(n):
    for i in range(1, n+1):
        yield i ** 2  # Génère à la volée

# Somme sans stocker toute la liste
somme = sum(gen_carres(1000000))
```

**Exemple : Profilage mémoire**

```python
from memory_profiler import profile

@profile
def fonction_memoire():
    carrés = [i ** 2 for i in range(1000000)]  # Consomme mémoire
    return sum(carrés)

fonction_memoire()
```

**Tâche :** Lisez un fichier texte ligne par ligne avec un générateur au lieu de `readlines()`. Comparez l’usage mémoire.

---

## Étape 7 : Parallélisme avec Multiprocessing

**Explication :**  
- **CPU-bound** (calculs lourds) : Utilisez `multiprocessing` (contourne le GIL).  
- **IO-bound** (fichiers, réseau) : Utilisez `threading` ou `asyncio`.

**Exemple : Parallélisation de calculs**

```python
from multiprocessing import Pool

# Fonction simple
def carre(x):
    return x ** 2

if __name__ == "__main__":
    with Pool(4) as p:  # 4 cœurs
        resultats = p.map(carre, range(1, 1000001))
    somme = sum(resultats)
```

**Attention :** Le parallélisme a un overhead ; testez pour petites vs grandes tâches.

**Tâche :** Parallélisez le calcul des carrés de 1 à 1000000 sur 4 cœurs. Comparez avec une boucle classique.

---

## Étape 8 : Optimisations Avancées avec Numba

**Explication :**  
Numba compile le code Python en code machine (JIT). Installez avec :  
```
pip install numba
```

**Exemple : Somme de carrés avec Numba**

```python
from numba import jit

# Décorateur JIT pour compilation rapide
@jit(nopython=True)
def somme_carres_numba(n):
    total = 0
    for i in range(1, n+1):
        total += i * i
    return total

# Test (première exécution compile, puis rapide)
print(somme_carres_numba(1000000))
```

**Tâche :** Appliquez `@jit` à une fonction simple et mesurez l’amélioration.

---

## Étape 9 : Bonnes Pratiques et Memoization

**Explication :**  
- Évitez les concatenations de chaînes en boucle : utilisez `join`.  
- Cachez les résultats coûteux avec `@lru_cache`.  
- Testez toujours sur des données réelles.

**Exemple : Memoization avec Fibonacci**

```python
from functools import lru_cache

# Cache les résultats pour éviter recalculs
@lru_cache(maxsize=None)
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

# Test rapide grâce au cache
print(fib(30))
```

**Tâche Finale :** Prenez un script Python existant, profilez-le avec `cProfile`, optimisez une partie (ex. : avec NumPy ou Numba), et mesurez l’amélioration.

---

## Conclusion

Vous avez exploré les bases de l’optimisation Python : mesure, algorithmes, idioms, vectorisation, mémoire, parallélisme et outils avancés. Copiez ces codes dans un environnement Canvas (ex. : Streamlit ou Jupyter) pour les tester interactivement. Continuez à expérimenter et consultez la doc Python ou des livres comme *Python High Performance*. Bonne optimisation ! 🚀
