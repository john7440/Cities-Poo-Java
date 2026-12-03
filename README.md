# Cities-Poo-Java

Exercice Java de programmation orientée objet : modéliser une ville avec son nom, son pays et son nombre d’habitants.

## Contenu

- `City` : deux constructeurs, accesseurs, identifiant attribué en mémoire et affichage avec `display()` ou `toString()`.
- `TestCity` : démonstration en console avec Toulouse, Annecy et Rabat. Cette classe contient un `main`, pas une suite JUnit.

## Exécution

Depuis la racine du dépôt, avec un JDK :

```bash
javac -encoding UTF-8 -d out src/fr/ex/poo/City.java src/fr/ex/poo/TestCity.java
java -cp out fr.ex.poo.TestCity
```

Le projet n’a pas de dépendance externe.
