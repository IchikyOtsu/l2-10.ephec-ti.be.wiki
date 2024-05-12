# Premier Problème
## Identification des outils permettant la collecte des symptômes
- `docker service logs` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/33ca1a85-3fca-4aa9-8e3f-096c08a16582)

## Analyse des symptômes

- premier problème : impossible de rejoindre le swarm du vps principal (54.37.15.108), les logs nous indiquent un time out.

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/1917be47-4bc7-45b5-98ef-674e8764bf1b)

## identification et explication du problème

- premier problème : Nous nous sommes demandés plusieurs fois si la configuration du swarm était mauvaise ou incomplète mais cela marchait parfaitement pour le VPS principal. Nous avons également vérifié la commande pour join ("pas de problème"). Les logs nous ont ensuite aiguillé sur la possibilité que ce soit le VPS principal qui ne laissait pas entrer les deux autres VPS. Le problème étant que le firewall n'était pas encore bien configuré, nous bloquant ainsi l'accès.


## Correction du problème et validation de la solution

- premier problème : nous avons modifié le firewall pour nous permettre d'entrer et nous avons dû ouvrir certains ports sur les deux VPS. Après cela nous avons pu rejoindre le swarm.

![commandes](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/ad933d1e-e389-45ab-96da-5115916cc9f0)

# Deuxième Problème

## Identification des outils permettant la collecte des symptômes

- `docker ps` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/cdc98c7d-a452-4f20-a27e-b87c5cb85d15)

- `docker service ls` :

![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/b016c19a-dc77-4f1d-9e0c-05faf4f76645)

## Analyse des symptômes

- deuxième problème : les services ne séparent pas équitablement entre les VPS, on l'a découvert grâce à la commande docker ps.
Celle-ci nous a montré que les services étaient lancés exclusivement sur le VPS principal (sauf le DNS). 

## identification et explication du problème

- deuxième problème : Nos volumes n'avaient pas la même adresse absolue dans tout les VPS, ils manquaient donc de ressources pour se lancer normalement. Comme le DNS n'a pas besoin de volume pour fonctionner, il se lançait malgré tout.

## Correction du problème et validation de la solution

- deuxième problème : Nous avons tous déplacé notre dossier au même endroit et tout s'est bien passé. Les services ont été séparés équitablement entre nos trois VPS.