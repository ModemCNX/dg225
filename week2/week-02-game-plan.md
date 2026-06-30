```mermaid
mindmap
  root((Pac-Man))
    Theme
      เขาวงกต
      อาเขตยุค 80
    Mechanics
      เดินในเขาวงกต
      กิน Pellet
    Power Pellet
    Content
      ผีศัตรู 4 ตัว
      ผลไม้โบนัส
    Audience
      ผู้เล่น Casual
    Art Style
      pixel art
    Audio
      retro 8 bit

```


```mermaid
quadrantChart
  title Pac-Man — Feature Prioritization
  x-axis Low Effort --> High Effort
  y-axis Low Impact --> High Impact
  quadrant-1 Major
  quadrant-2 Quick Wins
  quadrant-3 Nice to Have
  quadrant-4 Reconsider
  Maze Movement: [0.3, 0.95]
  Ghost AI: [0.7, 0.9]
  Online Leaderboard: [0.7, 0.3]
  Bonus Fruit: [0.267,0.67]
  Intermission Cutscene: [0.267,0.367]
  Lives / Game Over System: [0.467,0.967]
  SFX + jingle: [0.367,0.76]

%% feature ไหนควรอยู่ใน MVP (มุมขวาบน/ซ้ายบน)	: Lives / Game Over System
%% feature ไหนควรตัดออกก่อน			: Online Leaderboard
```


```mermaid
gantt
title Pac-Man — Production Timeline (6 สัปดาห์)
dateFormat YYYY-MM-DD
section Pre-Production
Concept & GDD :done, c1, 2026-07-06, 5d
section Production
Maze Movement :active, p1, after c1, 3d
Lives / Game Over System :active, p2, after p1, 4d
Ghost AI : p3, after p2, 7d
Pellet & Score : p4, after p3, 3d
section Alpha
Bug Fix : q1, after p4, 2d
section Post
QA & Bug Fix : q2, after q1, 5d
Release Build :milestone, m1, after q2, 0d
```
