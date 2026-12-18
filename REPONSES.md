# TP3 — Réponses

**Binôme :** à compléter

## Partie 1 — Pyramide des tests

**Q1.** `unit` : Vitest, sans Docker. `component` : Vitest, Testing Library et jsdom, sans Docker. `integration` : Vitest contre Strapi, donc Strapi doit tourner. `e2e` : Playwright sur le site complet, donc toute la stack doit tourner.

**Q2.** Les tests unitaires sont rapides et simples à diagnostiquer, donc on peut en avoir beaucoup. Les tests E2E sont plus lents et demandent toute l’application ; on en écrit moins, pour les parcours importants.

## Partie 2 — Tests unitaires

**Q3.** Avant correction, 17 tests sont prévus : 9 unitaires et 8 de composants. Un échoue : `formatDuration(60)` attend `1 h`, mais reçoit `1 h 0`. `Expected` est le résultat attendu ; `Received`, celui obtenu. Durée d’exécution à mesurer.

**Q4.** Le code ajoutait toujours le reste des minutes, même lorsqu’il valait zéro. La correction n’ajoute les minutes que si le reste n’est pas nul.

**Q5.** Couverture avant les nouveaux tests : à relever dans `frontend/coverage/index.html`. Le rapport n’a pas pu être généré sans Docker.

**Q6.** Couverture après les nouveaux tests : à relever dans le rapport. Le premier test couvre une liste vide ; le second combine la recherche et le filtre de niveau.

**Q7.** La couverture de lignes indique quelles lignes ont été exécutées ; celle des branches indique quels chemins d’une condition l’ont été. Une couverture complète ne garantit pas l’absence de bug : le test d’une heure pleine a révélé le `0` ajouté à tort.

## Partie 3 — Tests de composant

**Q8.** `CoursCard.test.tsx` vérifie que le composant affiche correctement le lien, la durée, le niveau et les mots-clés. Vitest simule le navigateur avec jsdom, configuré dans `frontend/vitest.config.mts`.

**Q9.** Les rôles et les textes correspondent à ce que les utilisateurs et les lecteurs d’écran voient. Les classes CSS peuvent changer sans que le comportement change.

**Q10.** `app/page.tsx` est une page complète ; elle est couverte par les tests E2E Playwright.

## Partie 4 — Tests d’intégration

**Q11.** Ils vérifient que les appels du frontend fonctionnent avec le vrai Strapi : données, tri, fiche d’un cours et réponse quand le cours n’existe pas.

**Q12.** Strapi arrêté, les appels échouent par erreur de connexion. Le message exact reste à relever. Les tests unitaires passent car ils n’ont besoin ni du réseau ni de Strapi. `--no-deps` empêche Compose de redémarrer Strapi.

**Q13.** Non. Strapi peut être arrêté ou mal configuré ; un problème de réseau ou d’URL peut aussi provoquer l’échec.

## Partie 5 — Tests de bout en bout

**Q14.** Le test de la fiche du cours d’introduction échoue sur la durée : l’ancienne version affiche `1 h 0` au lieu de `1 h`. Le conteneur frontend avait été construit avant la correction. Capture et trace à générer avec Docker.

**Q15.** Le test unitaire trouve la cause plus vite. Le test E2E montre que le défaut affecte l’utilisateur.

**Q16.** Les tests comptent 17 tests unitaires et composants avant l’ajout (19 après), 4 tests d’intégration et 4 tests E2E. Les durées restent à mesurer. Les tests unitaires n’ont pas besoin de la stack ; l’intégration nécessite Strapi et les E2E nécessitent l’application complète.

| Niveau | Nombre de tests | Durée | Stack nécessaire ? |
|---|---:|---|---|
| Unitaire + composant | 17 avant, 19 après | à mesurer | Non |
| Intégration | 4 | à mesurer | Strapi |
| E2E | 4 | à mesurer | Oui |

**Q17.** Un test flaky réussit parfois et échoue parfois sans changement du code. Les attentes automatiques et les assertions comme `toHaveCount` laissent le temps à la page de se mettre à jour avant d’échouer.

## Partie 6 — SonarQube

**Q18.** Configuration complétée :

```properties
sonar.projectKey=tp3-cours
sonar.projectName=TP3 - Cours DevOps
sonar.sources=app,components,lib
sonar.tests=tests
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.exclusions=node_modules/**,.next/**,coverage/**,playwright-report/**,test-results/**
sonar.coverage.exclusions=app/**,lib/api.ts,components/CoursList.tsx,components/DevOpsLoop.tsx,*.config.*
sonar.sourceEncoding=UTF-8
sonar.qualitygate.wait=true
```

La clé identifie le projet ; les chemins indiquent le code, les tests et le rapport de couverture. `app/**` et `lib/api.ts` sont exclus car ils sont vérifiés par les tests E2E et d’intégration, pas par la couverture Vitest affichée ici.

**Q19.** À compléter depuis le tableau SonarQube : statut du gate, conditions en échec, problèmes, couverture et duplication. Le scan n’a pas pu être lancé sans Docker.

**Q20.** Un bug peut produire un mauvais résultat ; une vulnérabilité expose à une attaque ; un hotspot demande une vérification humaine ; un code smell rend le code plus difficile à maintenir. Ici, le mot de passe codé en dur est le problème de sécurité, et la structure de `CoursList.tsx` comporte des code smells.

**Q21.** Le nom exact de la règle Sonar est à relever dans l’issue. Le mot de passe vient maintenant de `STRAPI_CLIENT_PASSWORD` : `.env` → Docker Compose → environnement du frontend → `process.env` dans `lib/api.ts` → en-tête envoyé à Strapi. Un dépôt privé peut être partagé ou compromis ; un secret dans le code peut aussi rester dans l’historique Git.

**Q22.** La nouvelle version réduit les conditions imbriquées, simplifie le cas des résultats non vides et retire les imports inutilisés. Les noms et sévérités exacts des règles Sonar sont à relever dans le rapport.

**Q23.** L’emplacement du code dupliqué est à relever dans SonarQube. On pourrait déplacer la partie répétée dans une fonction ou un composant commun.

**Q24.** La dette technique estime le temps nécessaire pour corriger les problèmes de maintenabilité. Les valeurs avant et après sont à relever dans SonarQube.

**Q25.** *New Code* correspond au code ajouté ou modifié depuis la période de référence du projet. Le gate TP3 conserve ses conditions sur ce code et ajoute des conditions globales sur la couverture (seuil de 90 %) et les vulnérabilités. Cela permet de contrôler chaque changement sans devoir corriger toute la dette ancienne avant d’avancer.

**Q26.** Si le gate est rouge, `sonar.qualitygate.wait=true` fait échouer le scanner. En CI, cet échec peut bloquer la fusion d’une PR.

## Partie 7 — Synthèse

**Q27.** Je lancerais le build, puis les tests unitaires et composants, ensuite les tests d’intégration, les E2E et enfin l’analyse Sonar avec son Quality Gate. Une PR devrait être bloquée si le build ou l’un des contrôles essentiels échoue.
