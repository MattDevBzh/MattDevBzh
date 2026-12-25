<img src="./assets/bureau-breton.webp" width="100%" alt="Un bureau face à la côte bretonne, entre lignes de code, phare et ballon de basket.">

## Salut, moi c’est Matt.

Je développe des applications en **C# et .NET** depuis 15 ans. J’aime faire évoluer celles qui ont déjà une longue histoire, du schéma **SQL Server** aux pipelines **Azure DevOps**.

Comment guider un **agent IA** dans un monolithe de vingt ans ? Je lui donne les repères que j’aurais aimé trouver en arrivant sur le projet, des conventions de code aux tests à lancer selon la modification.

### 100 % vibe coding

Tous mes projets publics ont été développés intégralement avec des agents IA. Je définis le besoin, j’oriente les choix techniques, je teste et je challenge les résultats. L’IA écrit le code, je garde la main sur le produit.

### Sur mon bureau

J’ai créé **Agentibou** pour qu’un petit compagnon animé me signale quand mon agent a fini de répondre. Et **BasketDesktop** pour les fois où il prend son temps. Avec **KerAI**, compatible **exclusivement avec GitHub Copilot**, je répartis le travail entre mes agents et je valide leurs propositions.

<p align="center">
  <a href="https://mattdevbzh.github.io/Agentibou/#demo"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/MattDevBzh/Agentibou/main/docs/visuels/agentibou-fixe.webp"><img src="https://raw.githubusercontent.com/MattDevBzh/Agentibou/main/docs/visuels/agentibou.webp" width="32%" alt="Agentibou · Voir Vic au travail dans la démo interactive"></picture></a>
  <a href="https://mattdevbzh.github.io/BasketDesktop/#demo"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/MattDevBzh/BasketDesktop/main/docs/visuels/basketdesktop-fixe.webp"><img src="https://raw.githubusercontent.com/MattDevBzh/BasketDesktop/main/docs/visuels/basketdesktop.webp" width="32%" alt="BasketDesktop · Tenter un tir dans la démo jouable"></picture></a>
  <a href="https://mattdevbzh.github.io/KerAI/"><img src="https://raw.githubusercontent.com/MattDevBzh/KerAI/main/website/kerai.png" width="32%" alt="KerAI · Une équipe d’agents exclusivement avec GitHub Copilot"></a>
</p>

**[Agentibou](https://github.com/MattDevBzh/Agentibou)** · [Voir Vic au travail](https://mattdevbzh.github.io/Agentibou/#demo) · [Télécharger pour Windows ou Mac](https://mattdevbzh.github.io/Agentibou/#telecharger)

**[BasketDesktop](https://github.com/MattDevBzh/BasketDesktop)** · [Tenter un trois points](https://mattdevbzh.github.io/BasketDesktop/#demo) · [Télécharger pour Windows ou Mac](https://mattdevbzh.github.io/BasketDesktop/#telecharger)

**[KerAI](https://github.com/MattDevBzh/KerAI)** · [Découvrir l’interface](https://mattdevbzh.github.io/KerAI/#demo) · [Télécharger pour Windows ou Mac](https://mattdevbzh.github.io/KerAI/#telecharger)

### Côté code

- Pour **Agentibou**, [un test Windows](https://github.com/MattDevBzh/Agentibou/blob/main/.github/workflows/test-installed-update.yml) installe une ancienne version, puis [vérifie dans l’application](https://github.com/MattDevBzh/Agentibou/blob/main/scripts/test-installed-update.cjs) que la mise à jour est prête.
- [La démo de **BasketDesktop**](https://github.com/MattDevBzh/BasketDesktop/blob/main/website/demo.mjs) utilise le même [moteur physique](https://github.com/MattDevBzh/BasketDesktop/blob/main/src/physics.mjs) que le jeu. Essaie de faire une pause juste avant de lâcher le ballon. Il tombe tout droit.
- Dans **KerAI**, si un fichier change après les tests, [le résultat précédent ne suffit plus pour valider automatiquement l’étape](https://github.com/MattDevBzh/KerAI/blob/main/tests/validation.test.ts#L71-L78).
