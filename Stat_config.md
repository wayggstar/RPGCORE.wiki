## Stat_Definition
- Example: 
```yaml
stats:
  attack-damage: # <---- stat_id
    display: "공격력"
    icon: "IRON_SWORD"
    description:
      - "현재 값: {current_stat}"
      - "공격력 증가량: {attack-damage}"
    per-point:
      attack-damage: 1.0

  move-speed-per: # <---- stat_id
    display: "이동 속도"
    icon: "FEATHER"
    description:
      - "현재 값: {current_stat}"
      - "속도 증가량: {move-speed-per}"
    per-point:
      move-speed-per: 0.5
````
| 섹션 | 설명 |타입|
|--------|------|-----|
| `display` | 스탯이 GUI에서 표시될 이름 |String|
| `icon` | 스탯의 아이콘|Material|
| `description` | 로어에 들어갈 설명 |String|
| `per-point` | 스탯 1당 증가량 | [Effects](https://github.com/wayggstar/RPGCORE/wiki/Effects#effects)|