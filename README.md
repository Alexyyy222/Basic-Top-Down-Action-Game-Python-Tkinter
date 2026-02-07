# Action RPG - Survival Arena

## 🎮 About The Game

A fast-paced top-down action RPG where you battle endless waves of enemies, level up your character, and test your survival skills.

## 📖 Story

You're a lone warrior trapped in an arena. Enemies spawn endlessly. Your only hope? Find the legendary sword and fight for survival. How long can you last?

## 🎯 How To Play

### Controls
- **Movement:** WASD or Arrow Keys
- **Attack:** Space or Left Mouse Button
- **Pick up items:** E key

### Gameplay Loop
1. **Find the sword** - Navigate to the grey/brown sword sprite and press E to pick it up
2. **Fight enemies** - Red circles spawn at the arena edges and chase you
3. **Attack strategically** - Get close and attack in the enemy's direction (sword swings towards them)
4. **Level up** - Each kill grants XP. Choose between Attack damage (+2) or Max Health (+10)
5. **Grab powerups** - Yellow circles spawn randomly, granting 2x damage for 3 seconds
6. **Survive** - Touching enemies drains health. Game over at 0 HP

## ⚔️ Features

- **Directional combat system** - Sword automatically faces the enemy when attacking
- **Progressive difficulty** - Enemy health scales with your level (Level × 2.5)
- **Level-up choices** - Strategic decisions between offense and defense
- **Temporary powerups** - Risk/reward gameplay (get close to powerup while avoiding enemies)
- **Wave-based spawning** - Enemies respawn at random corners after death
- **Health system** - Visual health bar at top of screen
- **Dual control schemes** - Play with keyboard or mouse, your choice

## 🛠️ Technical Details

- **Engine:** Python 3 + Tkinter
- **Graphics:** Canvas-based 2D rendering
- **Combat:** Cooldown-based attack system (500ms normal, 2000ms after kill)
- **Enemy AI:** Pathfinding that chases player position
- **Pause system:** Game pauses during level-up screen

## 🎯 Game Stats

- **Player:** Green circle (20x20)
- **Enemy:** Red circle (20x20)
- **Sword pickup:** Grey blade + brown guard
- **Powerup:** Yellow circle (15x15)
- **Starting HP:** 100
- **Starting Damage:** 1
- **Base Movement Speed:** 10 pixels/frame
- **Enemy Speed:** 5 pixels/frame

## 🚀 Current Version

**Alpha v0.1** - Core gameplay loop functional

### Known Features
✅ Complete combat system  
✅ Level progression  
✅ Enemy wave spawning  
✅ Powerup mechanics  
✅ Game over state  

### Planned Updates
🔄 Multiple enemy types  
🔄 More powerup varieties  
🔄 Skill tree system  
🔄 Boss waves  
🔄 Save/load progress  
🔄 Sound effects  
🔄 Main menu  

## 📝 Installation & Running

1. Ensure Python 3.x is installed
2. Download/clone the repository
3. Run: `python action_rpg.py`
4. No additional dependencies required (uses standard library tkinter)

## 🎓 Development Notes

Built as a learning project to explore:
- Game loop architecture
- Enemy AI pathfinding
- Level/progression systems
- Cooldown mechanics
- Pause state management

## 🙏 Credits

**Developer:** Alex (AILEX212)  
**Development Time:** ~3 hours of focused work  
**Inspiration:** Classic top-down action RPGs + roguelike elements

---

**Feedback welcome!** This is an early build. If you find bugs or have suggestions, feel free to open an issue.

---

**Want to contribute?** Feel free to fork and submit pull requests. Areas that need work:
- Enemy variety and behaviors
- More interesting powerups
- Sound/music integration
- Visual polish and particle effects
