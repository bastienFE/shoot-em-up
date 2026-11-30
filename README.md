# Gameplay Trailer

<a href="https://github.com/bastienFE/shoot-em-up/blob/main/Rendu/gameplay%20after.mp4">Vidéo</a>

# Juice Map

<div align="center">

| | Effet | Vu en | Fait | Emplacement |
|---|---|---|:---:|---|
| 🥉 | Flash blanc à l'impact | 1.4 | ❌ |
| 🥉 | Son de tir avec pitch aléatoire | 1.3 | ✅ | weapon.gd |
| 🥉 | Explosion et étincelles d'impact | 1.4 | ✅ | enemy.gd et bullet.gd |
| 🥉 | Score qui punch, flash rouge au dégât | 1.5 | ✅ | enemy.gd et player.gd |
| 🥈 | Screen shake par trauma | 2.1 | ✅ | game_manager.gd |
| 🥈 | Hitstop | 2.1 | ✅ | game_manager.gd |
| 🥈 | Débris (permanence) | 2.2 | ❌ |
| 🥈 | Invincibilité qui clignote | 2.2 | ✅ | player.gd et Player > Invincibility |
| 🥈 | Pop d'apparition, squash & stretch | 2.3 | ❌ |
| 🥇 | Ralenti de game over, panneau qui rebondit | 2.3 | ✅ | player.gd et game_manager.gd |
| 🥇 | Recul du vaisseau à chaque tir (le sprite recule puis revient) | Libre | ✅ | enemy.gd |
| 🥇 | Score flottant (« +100 ») qui monte et disparaît à la position de l'ennemi | Libre | ❌ |
| 🥇 | Traînée derrière les tirs (`Line2D` ou particules) | Libre | ❌ |
| 🥇 | Shake plus doux avec `FastNoiseLite` au lieu de `randf_range` | Libre | ❌ |
| 🥇 | Le fond défile plus vite quand la difficulté monte | Libre | ❌ |
| 🥇 | Vibration dosée selon l'événement (tir, coup, mort) | Libre | ✅ | game_manager.gd et enemy.gd |
| 🥇 | Ennemis qui accélèrent quand on les touches | Libre | ✅ | enemy.gd |
| 🥇 | Bande-son épique | Libre | ✅ | Main > OST | 
| 🥇 | Ecran de game over avec extrait de poème de John Donne | Libre | ✅ | HUD > DeathScreen |

</div>

---

# 3. 📋 Votre rendu (à compléter dans ce README)

- **Nom / Prénom** : Bastien FELIX
- **Vidéo avant / après** : déposez vos deux vidéos ou GIF dans `Rendu/` et affichez-les ici.
- **Ma carte de juice** : dans la colonne **Fait** de la [carte de juice](#24-carte-de-juice), mettez ✅ si vous l'avez fait, ❌ sinon (copiez-collez l'emoji). Pour chaque ✅, indiquez ici où (script, fonction).
