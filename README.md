# 弹弹堂 Party Tanks 💣

A turn-based multiplayer tank battle inspired by 弹弹堂 (DDTank). Everyone plays on their own phone. Players join by scanning a QR code, with no app or sign-up needed.

**▶ Play here: https://xianyoong.github.io/Dan-Dan-Dan/**

## How to start a battle

1. The host opens the link above, types a name and picks:
   - **Map 地图**: 🎲 Random, ⛰️ Hills 草地山丘, 🏝️ Islands 空中小岛, 🏜️ Canyon 沙漠峡谷, 🏖️ Beach 阳光海湾 (sandy dunes by the sea), 🏛️ Temple 神殿遗迹 (stand on stone pillars, don't fall in the gaps!) or 🚀 Space 星际战舰 (metal platforms above an energy sea)
   - **Turn time 回合时间**: 20, 30 or 45 seconds
   - **Wind 风**: on (like the real game) or off (easier)
2. Tap **开房间 Host a new game**. A QR code and room code appear.
3. Players scan the QR code (or type the room code), enter a name and tap **Join game**.
4. When everyone is in (2 to 8 players), the host taps **开战! Start battle**.

## Characters 角色

Before joining, tap a cute character to play as. There are 8 to choose from: 刺刺 (spiky hair), 紫紫 (purple buns), 圆圆 (polka-dot hat and glasses), 小雪 (white hair with a red bow), 飞飞 (flying helmet), 喵喵 (cat ears), 团团 (panda hood) and 小龙 (dino hood). Your phone remembers your choice. Characters blink, bounce on their turn, and make a hurt face when hit or low on HP. Everyone can pick the same one, and outfit colours tell players apart.

## How to play

Players take turns. Everyone sees the map on their own phone. On your turn:

1. **Walk** with ◀ 走 / 走 ▶. Walking uses stamina (the green bar).
2. **Aim** with 角度 − / ＋ (0° to 90°). A dotted line shows where your barrel points.
3. **Hold 🔥 to charge power, then release to fire.** The longer you hold, the stronger the shot. A white mark on the power bar shows your last shot's power.
4. Watch the **🌬️ wind** at the top of the map. It pushes your shell left or right and changes every turn.

- A direct hit does about 34 damage. Everyone starts with 100 HP, and you can hit yourself too.
- Explosions dig holes in the ground. **Fall into the water and you're out!**
- **Last tank standing wins** 🏆. The final ranking also shows damage dealt 💥 and knockouts 💀.

You can drag the map to look around. Use ＋ / － to zoom and 🎯 to follow the action again. The small map in the top corner shows everyone.

On a computer you can also use the keyboard: ← → to walk, ↑ ↓ to aim, and hold **Space** to charge and fire.

## Items 道具

Each player gets these for the whole battle:

| Item | Uses | What it does |
|---|---|---|
| 🔱 三叉弹 Triple | 2 | Fires 3 shells in a spread (each a bit weaker) |
| ⏩ 连发 Double | 2 | Fires 2 shells one after another |
| ❄️ 冰冻弹 Freeze | 1 | Small damage, and anyone hit **skips their next turn** |
| 🕳️ 穿地弹 Drill | 2 | Passes through the first layer of ground (a hill or platform), then explodes on the next ground or tank it hits |
| 🌀 瞬移弹 Teleport | 2 | No damage. **You teleport** to wherever it lands |
| 💪 加力 Power | 2 | +50% damage and a bigger crater. Can combine with other shells (not Teleport) |
| 💚 回血 Heal | 2 | +35 HP straight away. You can still fire this turn |
| 🛡️ 护盾 Shield | 2 | Halves the damage you take until your next turn. You can still fire |

Pick one shell type (🔱 ⏩ ❄️ 🕳️ 🌀), add 💪 if you like, then fire. 💚 and 🛡️ work as soon as you tap them, once per turn each.

## Host controls

- **✕ Remove player**: in the lobby, or with **👥 Manage players** during a battle. Use it for players who left. 🔴 离线 marks a player who has gone offline. A removed player's tank is knocked out.
- Players who disconnect for more than 30 seconds are removed automatically.
- People who join during a battle watch as 👀 spectators and play in the next battle.
- **再来一局 Play again** at the end returns everyone to the lobby for a new battle on a new map.

## Put it on GitHub Pages

1. Create a new public repo named **DanDanTang**.
2. Upload `index.html` and this `README.md`. The file must be named exactly `index.html`.
3. Go to **Settings → Pages**, set the source to **Deploy from a branch**, choose your branch (**master** or **main**) and **/ (root)**, then click **Save**.
4. After 1–2 minutes, open https://xianyoong.github.io/DanDanTang/

## Tips

- The host's screen runs the game. **Keep the host's page open**, or the battle ends.
- Some office or school Wi-Fi blocks direct connections. If players can't join, try mobile data.
- No sound? Tap the screen once, turn off silent mode on iPhone, and check the 🔊 button.
- If you see an old version after updating, press **Ctrl+F5** or open the link in a private window.
