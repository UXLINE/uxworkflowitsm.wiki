# Utiliser Workflows ITSM dans GLPI

Ce mode opératoire permet de dessiner un circuit Incident / Demande, de le publier et de contrôler son résultat sur deux fiches tickets. [Télécharger le plugin et consulter le README](https://github.com/UXLINE/uxworkflowitsm).

## 1. Ouvrir le concepteur

Ouvrez **Workflows ITSM** dans GLPI. **Mes workflows** donne accès aux workflows existants. Pour partir d’un exemple, ouvrez **Bibliothèque de modèles** et cliquez sur **Utiliser ce modèle**. Pour construire le circuit ci-dessous, choisissez **+ Créer un workflow**, puis nommez-le *Aiguillage Incident / Demande*.

![Bibliothèque de modèles](https://raw.githubusercontent.com/UXLINE/uxworkflowitsm/main/docs/images/bibliotheque.webp)

## 2. Régler le déclencheur

Sélectionnez le bloc **Déclencheur**, puis **Paramétrer le déclencheur**. Dans **1 Définir le processus**, choisissez **Ticket**, l’entité de recette et la portée souhaitée pour les sous-entités. Dans **2 Quand démarrer ?**, choisissez **Manuel** pour maîtriser le premier essai. Dans **3 Planifier les occurrences**, laissez **Pas de planification**.

![Les trois rubriques du paramétrage](https://raw.githubusercontent.com/UXLINE/uxworkflowitsm/main/docs/images/parametres.png)

## 3. Dessiner les deux parcours

1. Depuis la palette, glissez une **Condition** et deux blocs **Action** sur le schéma. Vous pouvez déplacer un bloc après l’avoir déposé.
2. Sélectionnez la condition. Donnez-lui le nom *Ticket de type incident ?* et choisissez **Comparaison de champ (générique)**. Réglez **Champ observé** sur **Type**, **Opérateur** sur **=** et **Valeur** sur **Incident**.
3. Nommez les actions *Suivi OUI* et *Suivi NON*. Sur chacune, choisissez **Ajouter un suivi**. Dans **Contenu du suivi**, saisissez respectivement *Recette OUI* et *Recette NON*. Réglez **Suivi privé** sur **Oui** et utilisez un profil autorisé à lire ces suivis.
4. Reliez la sortie **Suite** du déclencheur à l’entrée de la condition. Si elle pointe déjà vers **Fin du parcours**, utilisez **Délier** dans les paramètres du bloc ou remplacez sa destination.
5. Reliez **Oui** à *Suivi OUI*, puis **Non** à *Suivi NON*. Reliez la sortie **Suite** de chaque action à **Fin du parcours**. Pour créer un lien, glissez la sortie vers l’entrée ou cliquez d’abord sur la sortie puis sur l’entrée.
6. Cliquez sur **Enregistrer le brouillon**. Rouvrez le workflow et vérifiez les deux destinations sur le schéma.

![Schéma avec sorties Oui et Non](https://raw.githubusercontent.com/UXLINE/uxworkflowitsm/main/docs/images/branches.png)

## 4. Simuler avec deux tickets

Dans l’entité de recette, créez un ticket de type **Incident** et un ticket de type **Demande**. Notez leurs identifiants. Dans le concepteur, choisissez **Vérifier et simuler**, saisissez le numéro de l’incident et cliquez sur **Vérifier le chemin**. Répétez avec la demande. L’incident doit atteindre *Suivi OUI* et la demande *Suivi NON*. L’aperçu s’arrête à la première action et laisse le ticket intact.

![Fenêtre de simulation sur un objet GLPI](https://raw.githubusercontent.com/UXLINE/uxworkflowitsm/main/docs/images/simulation.webp)

## 5. Publier et exécuter

Cliquez sur **Publier et activer**. Pour chacun des deux tickets, choisissez **Lancer sur un objet** et saisissez son identifiant. Le moteur traite les exécutions via les actions automatiques de GLPI. Si le concepteur demande de publier les modifications, enregistrez puis publiez le brouillon que vous venez de vérifier. La publication rend la nouvelle révision disponible pour les prochains départs.

## 6. Vérifier la branche et l’effet dans GLPI

Ouvrez le **Journal des exécutions**, puis cliquez sur **Actualiser**. Ouvrez le détail correspondant au bon ticket. Relevez l’état de l’exécution, la décision de la condition et l’action réalisée. Ouvrez ensuite la fiche du ticket et contrôlez son historique de suivis.

| Ticket d’essai | Décision attendue | Suivi attendu sur le ticket |
| --- | --- | --- |
| Incident | Branche Oui vers Suivi OUI | Recette OUI |
| Demande | Branche Non vers Suivi NON | Recette NON |

Chaque ticket doit recevoir une seule des deux mentions de recette. Si le journal reste en attente, vérifiez l’exécution de l’action automatique du plugin en mode CLI. Si aucun départ n’est visible, contrôlez l’activation, le déclencheur, la portée d’entité et les droits du profil. Avec **Une seule fois par objet**, utilisez deux nouveaux tickets pour recommencer la recette.

![Exécution terminée avec décision Oui et suivi créé](https://raw.githubusercontent.com/UXLINE/uxworkflowitsm/main/docs/images/journal.png)

[Consulter le guide détaillé par rubrique](https://github.com/UXLINE/uxworkflowitsm/tree/main/docs/guide)