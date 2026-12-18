# Mettre la page à jour au fil de la série

Arthur l'a demandé le 18 décembre 2026 : la page suit l'avancée du *Carnet de Marthe*. Elle reste d'abord une page d'histoire ; la série n'y est qu'un encart.

## Quand le faire

- Un épisode est validé par la session principale du Carnet de Marthe : script et faits arbitrés.
- Une vidéo est mise en ligne, avec un lien public.
- Un point ouvert est tranché, par exemple l'année de la croisière ou la date de la devise.

## Quoi changer dans `index.html`

1. **Tableau `SE`** (encart « En vidéo ») : ajouter l'épisode avec son titre, sa période, une image et deux phrases. Retirer l'épisode de la carte « En préparation ». Une fois la vidéo en ligne, ajouter son lien.
2. **Tableau `SERIE`** : ajouter le numéro et le titre de l'épisode, pour que les petits liens « ▶ Raconté dans l'épisode N » fonctionnent.
3. **Tableau `ERES`** : mettre `ep:N` sur les faits que l'épisode raconte. Ajouter les faits nouveaux trouvés pendant la recherche, avec leur source et leur badge `sur`, `prob` ou `verif`.
4. **Tableaux `QE`, `MY`, `QO`** : ajouter des questions de quiz sur les faits nouveaux, et mettre à jour les questions ouvertes une fois tranchées.
5. **Chiffres du haut de page** (nombre de faits et de quiz) : les recompter.

## Règles

- Ne jamais mettre dans la page de notes de production : script, dialogues, choix de montage.
- La fiction de la série est dite clairement : les dialogues, le cadre du bateau et les images peintes sont inventés.
- Les règles historiques s'appliquent :
  - aucun corps ni aucune victime montrés ;
  - Saint-Pierre est « rasée », pas « disparue » ;
  - Hébert est « l'homme qui a inspiré le parcours du combattant » ;
  - un fait que seul Hébert rapporte s'écrit « Hébert raconte » ;
  - les mots de l'époque sont mis entre guillemets.
- Les citations d'Hébert restent courtes jusqu'à fin 2027.

## Publier

1. Vérifier la page en local : syntaxe du script, rendu, quiz.
2. Faire un commit puis `git push` sur `main` de `Blue-phenix/histoire-georges-hebert`. GitHub Pages republie la page en une minute environ.
3. Mettre aussi à jour l'artefact privé `267635d0-a1bb-4a4e-aeb2-bcef14ee67b9`.
