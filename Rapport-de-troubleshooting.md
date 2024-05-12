# Premier Problème
## Identification des outils permettant la collecte des symptômes
- `docker service logs` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/33ca1a85-3fca-4aa9-8e3f-096c08a16582)

- `docker service inspect` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/40e3e764-0377-41ae-a89e-1c99d7f87089)

## Analyse des symptômes

- premier problème : impossible de rejoindre le swarm de Brice, les logs nous indique un time out


## identification et explication du problème

- premier problème : les pare-feux de brice nous empêchait de rejoindre son VPS


## Correction du problème et validation de la solution

- premier problème : Brice nous laisse entrer 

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

- deuxième problème : Nos volumes n'avaient pas la même adresse relative ("absolue") dans tout les VPS, ils manquaient donc de ressource pour se lancer normalement (sauf le DNS qui se suffit à lui-même)

## Correction du problème et validation de la solution

- deuxième problème : Nous avons tous déplacé notre dossier au même endroit