## Stat_GUI

```yaml
gui:
  title: "test"
  rows: 3
  background-item:
    material: "GRAY_STAINED_GLASS_PANE"
    display-name: " "
    lore: [ ]
  stats:
    - id: "attack-damage"
      slot: 10
    - id: "move-speed-per"
      slot: 12
```
| 섹션 | 설명 |타입|
|--------|------|-----|
| `title` | GUI의 타이틀 |String|
| `rows` | GUI 줄 수|Integer|
| | ||
| `background-item` | 뒤에 채워질 아이템들 설정란 | |
| `material` | 뒤에 채워질 아이템들의 타입 | Material|
| `display-name` | 뒤에 채워질 아이템의 이름 |String |
| `lore` | 뒤에 채워질 아이템들의 로어 | String|
| | ||
| `stats` | 스텟들 ||
| `id` | 적용할 스텟의 ID |stat_id|
| `slot` | 아이템을 넣을 슬롯 |Integer|