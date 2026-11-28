# 10kx2

Simulation de bataille dans le navigateur : deux armées de 10 000 soldats indépendants.

Chaque armée comprend 3 bataillons :
- **■ Carré** (bleu foncé / rouge foncé) — défense renforcée (longs à tuer)
- **● Rond** (cyan / orange) — assaut (dégâts au corps à corps élevés)
- **▲ Triangle** (violet / rose) — attaque à distance (projectiles), faible en défense

Chaque bataillon est mené par un **commandant** (★) qui accorde +30 % de dégâts aux soldats proches de lui (90 px).

Physique d'engagement : les unités ne se superposent pas ; deux alliés serrés à moins de 2 px forment un lien infranchissable pour l'ennemi, que les alliés peuvent traverser. Prise à revers : les unités alliées en contact avec un camarade engagé mais n'attaquant pas elles-mêmes glissent le long de la ligne amie pour contourner et attaquer de flanc ou de derrière, ce qui fait s'étaler le front.

Ouvrir `index.html` pour lancer la démo.
