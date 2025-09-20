# 📘 RPGCORE - RPGITEM 위키

---

## 📂 아이템 파일 경로
- 플러그인 폴더 내 `items` 디렉토리에 아이템 **YML 파일**을 넣어두면 자동으로 로드됩니다.
- 파일 확장자는 반드시 **.yml** 이어야 합니다.

예시 구조:
```
plugins/RPGCORE/items/
├─ sword.yml
├─ armor.yml
```

---

## 📝 아이템 기본 구조
```yaml
id: "iron_sword_1"          # 아이템 고유 ID (필수)
material: "IRON_SWORD"      # Bukkit Material (필수)
display-name: "&f초보자의 검"  # 표시될 이름 (색코드 & 지원)
lore:                       # 설명 줄 (목록)
  - "&7이 검은 약간 녹슬어 있다."
  - "&e힘 +{strength}"

custom-model-data: 1001     # 커스텀 모델 데이터 (옵션)

requirements:               # 장착/사용 조건 (옵션)
  strength: 10

stats:                      # 일반 스탯 (옵션)
  strength: 5
  dexterity: 2

weaponStats:                # 무기 전용 스탯 (옵션)
  weapon-damage: 7.5

effects:                    # 부가 효과 (옵션)
  effect1:
    type: "ON_HIT"               # 효과 타입 (, ON_CLICK)
    action: "CAST_MYTHICMOB_SKILL" # 액션
    skill: "FireSlash"            # 실행할 스킬 이름
    chance: 0.25                  # 발동 확률 (0.0 ~ 1.0)
    click-type: "RIGHT"           # 발동 조건 (SHIF_RIGHT_CLICK/SHIF_LEFT_CLICK/LEFT_CLICK)

bind: true                   # 귀속 여부 (옵션)