# Premier Problème
## Identification des outils permettant la collecte des symptômes
- `docker service logs` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/33ca1a85-3fca-4aa9-8e3f-096c08a16582)

## Analyse des symptômes

- premier problème : impossible de rejoindre le swarm de Brice, les logs nous indique un time out.


## identification et explication du problème

- premier problème : Nous nous sommes demandés plusieurs fois si la configuration du swar était mauvaise ou incomplète mais cela marchait parfaitement chez Brice. Nous avons également vérifié la commande pour join ("pas de problème"). Les logs nous on ensuite aiguillé sur la possibilité que se soit le VPS de Brice qui ne nous laissait pas entrer. Et Bingo !!! On avait oublié les par-feux.


## Correction du problème et validation de la solution

- premier problème : Brice a modifié son par-feu pour nous permettre d'entrer et nous avons dû ouvrir certains ports. Après cela nous pu rejoindre la swarm.

# Deuxième Problème

## Identification des outils permettant la collecte des symptômes

- `docker ps` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/cdc98c7d-a452-4f20-a27e-b87c5cb85d15)

- `docker service ls` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/b016c19a-dc77-4f1d-9e0c-05faf4f76645)

## Analyse des symptômes

- deuxième problème : les services ne séparent pas équitablement entre les VPS, on l'a découvert grâce à la commande docker ps.
Celle-ci nous a montré que les services étaient lancés exclusivement sur le VPS de Brice (sauf le DNS). 

## identification et explication du problème

- deuxième problème : Nos volumes n'avaient pas la même adresse absolue dans tout les VPS, ils manquaient donc de ressource pour se lancer normalement (sauf le DNS qui se suffit à lui-même)

## Correction du problème et validation de la solution

- deuxième problème : Nous avons tous déplacé notre dossier au même endroit et tout c'est bien passé. Les services ont été séprarés équitablement entre nos trois VPS