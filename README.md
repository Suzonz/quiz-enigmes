# Quiz d'énigmes

ᓚ(= Φ Ⱉ Φ =)ฅ

Un quiz d'énigmes de logique à jouer dans le terminal, présenté par un petit chat, écrit en JavaScript (Node.js) au début de ma formation de développeuse web.

Un naufrage, un garçon qui lance un dé… Chaque énigme raconte une petite situation et vous demande de trouver la bonne réponse.
Le chat vous donne la solution après chaque question, puis votre score à la fin, et vous propose de réessayer.

Le jeu est en français.

## Jouer

Il faut [Node.js](https://nodejs.org/).

```bash
git clone https://github.com/Suzonz/quiz-enigmes.git
cd quiz-enigmes
npm install prompt-sync
node main.js
```

Appuyez sur **Entrée** pour faire avancer le texte, et tapez votre réponse quand on vous la demande.

## Ce que j'ai pratiqué

- Variables, conditions et boucles
- Un score qui se calcule au fil des réponses
- Lecture des réponses du joueur dans le terminal avec `prompt-sync`
