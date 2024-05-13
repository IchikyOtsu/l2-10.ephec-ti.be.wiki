Voici une version mise en forme et enrichie de votre rapport de troubleshooting :

# Rapport de Troubleshooting

## Premier Problème

### Identification des outils permettant la collecte des symptômes
- `docker service logs` :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/33ca1a85-3fca-4aa9-8e3f-096c08a16582)

### Analyse des symptômes
- Premier problème : Impossible de rejoindre le swarm du VPS principal (54.37.15.108). Les logs indiquent un timeout.
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/1917be47-4bc7-45b5-98ef-674e8764bf1b)

### Identification et explication du problème
- Après avoir vérifié la configuration du swarm et la commande pour rejoindre le cluster, nous avons suspecté que le VPS principal bloquait l'accès aux deux autres VPS. Le problème était lié à une configuration incomplète du firewall sur le VPS principal.

### Correction du problème et validation de la solution
- Nous avons modifié le firewall du VPS principal pour autoriser l'accès et ouvert les ports nécessaires sur les deux autres VPS. Après ces modifications, nous avons pu rejoindre le swarm avec succès.

![commandes](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/147084320/ad933d1e-e389-45ab-96da-5115916cc9f0)

## Deuxième Problème

### Identification des outils permettant la collecte des symptômes
- `docker ps` :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/cdc98c7d-a452-4f20-a27e-b87c5cb85d15)

- `docker service ls` :
![image](https://github.com/IchikyOtsu/l2-10.ephec-ti.be/assets/146989128/b016c19a-dc77-4f1d-9e0c-05faf4f76645)

### Analyse des symptômes
- Les services ne se répartissent pas équitablement entre les VPS. La commande `docker ps` a révélé que les services étaient lancés exclusivement sur le VPS principal, à l'exception du service DNS.

### Identification et explication du problème
- Les chemins absolus des volumes n'étaient pas identiques sur tous les VPS, entraînant un manque de ressources pour le lancement correct des services. Le service DNS, ne nécessitant pas de volume, parvenait tout de même à se lancer.

### Correction du problème et validation de la solution
- Nous avons déplacé le dossier du projet au même emplacement sur tous les VPS. Après cette modification, les services se sont répartis équitablement entre les trois VPS.
