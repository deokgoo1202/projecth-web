# CREDITS — ProjectH 「불신지옥」

에셋·모델·폰트·서드파티의 **권리 근거**를 기록한다.
규칙 정본 = `Studio/.claude/instructions/studio/studio_credits.md`

**상태 표기:** ✅ 상업 이용 확인됨 · ⚠️ 확인 필요 · ❌ 상업 불가(출시 전 교체) · 🧪 프로토 · 시안에만 씀

---

## 1. AI 이미지 모델 (ComfyUI 체크포인트 · LoRA)

| 상태 | 이름 | 종류 | 출처 | 권한 플래그 | 확인일 |
| --- | --- | --- | --- | --- | --- |
| ✅ | **Nova Anime XL (IL v13.0)**<br/>`novaAnimeXL_ilV130.safetensors` | SDXL 체크포인트 | Civitai | `Image`, `Rent`, `RentCivit` | 2026-09-06(ProjectIdle CREDITS 1행) · 2026-12-01 감사 재통과 |
| ✅ | **Game Character Sprites**<br/>`pixel_character_sprite_illustrious.safetensors` | SDXL LoRA (Illustrious) | Civitai #1936887 (버전 2192164) · SHA256 `09666E87…` | `Image`, `Sell`, `SellMerge`, `Rent`, `RentCivit` · 파생 ✅ · 표기 불필요 | 2026-10-01(ProjectIdle CREDITS 23행) · 2026-12-01 감사 재통과 |
| ✅ | **ClassipeintXL (oil paint) v2.1**<br/>`ClassipeintXL2.1.safetensors` | SDXL LoRA | Civitai | `Image`, `RentCivit` — 생성 이미지 판매 ✅ | 2026-12-01 감사 통과(키아트 · ProjectWitch 키아트와 같은 배합) |
| ✅ | **Real-ESRGAN** `RealESRGAN_x4plus.pth` | 확대 모델(새로 그리지 않는다) | github.com/xinntao/Real-ESRGAN v0.1.0 · sha256 `4fa0d389…` | BSD-3-Clause | 2026-12-01(ProjectWitch CREDITS 와 같은 파일) |
| ✅ | **U-2-Net**(`rembg` u2net) | 배경 떼기 모델 · 로컬 | rembg(MIT) · U-2-Net(Apache-2.0) | 상업 ✅ | 2026-10-02(`cutout_ml.py` 머리글) |

- 확인 방법: `generate_art.py --audit --models-dir D:/AI/ComfyUI/models` — 2026-12-01 `Studio/projects/ProjectH/resources/art/out/audit.log` 통과 2/2.
- 화풍 정의 = `Studio/projects/ProjectH/resources/art/styles.yaml`(`char_hpx_sheet` · `char_hpx`).

## 2. AI 생성물

| 무엇 | 만든 것 | 모델 · 시드 | 쓰는 곳 |
| --- | --- | --- | --- |
| **주인공 정본**(시트 7) | `Studio/projects/ProjectH/resources/art/out/char_hpx_sheet/hpx_hero_sheet_v07.png` | 위 1절 두 모델 · 시드 = `art_manifest.json` | 정본(아트 바이블 §2) |
| 주인공 도트 앞 · 뒤 64칸 | `ProjectH/Prototype/arpg/assets/hero_h/{front,back}.png` | 위 정본을 자체 스크립트로 도트화(`compose/make_proto_hero.py`) — 새 생성 아님 | 프로토 |
| **키아트**(발표 · 홍보 · 2026-12-01) | 최종본 `Studio/projects/ProjectH/resources/art/out/keyart/keyart_final_3840x2160.png` · 레이어 `out/keyart/layers/` · ×4 `out/keyart/x4/` | Nova Anime XL + ClassipeintXL 0.7 · 시드 = `out/keyart/art_manifest.json` · 합성 = `compose/keyart/*.py` · 확대 = Real-ESRGAN | 발표(사용자 바탕화면 사본) |

## 3. 빌린 것 (🧪 프로토 전용 — 출시물에 넣지 않는다)

| 상태 | 무엇 | 출처 | 메모 |
| --- | --- | --- | --- |
| 🧪 ~~(2026-12-02 프로토에서 뺐다 · 폴더만 남음)~~ | 적 도트 4종(고블린 · 해골 기사 · 고블린 족장 · 갑옷 고블린) | 우리 스튜디오 ProjectG 산출(`Studio/projects/ProjectG/resources/art/out/*_clips_*`) | 우리 것이지만 **2~3등신 꼬마 화풍**이라 B-11 · B-12 와 안 맞는다 — 자리 채우기 |
| 🧪 | Mixamo 동작 클립(주인공: Stable Sword Outward Slash · Sword And Shield Run · Idle · Walk · Standing Idle · Happy Idle · Downward Slash · Power Slash · High Attack · Fast Run · 🆕 2026-12-04 받아 둠 — 뒷손 Stabbing 은 우클릭 찌르기로 게임에 넣음(2026-12-04) · 앞손은 비교판에만: Stabbing ×2(앞손 · 뒷손 정방향 — B-46 돌진 찌르기 후보) / 몬스터: 🆕 2026-12-04 받아 둠(예티 후보 · 아직 안 넣음): Kneeling Idle · Standing Up(꿇은 자세에서) · Bayonet Stab · Standing Melee Attack Horizontal · Standing Melee Attack Downward · Throw · Injured Walk(In Place) · Hit Reaction · Mutant Breathing Idle · Walking · Swiping · Dying · Standing 1H Magic Attack 01 / 시작 장면: Getting Up From Back · Looking Around / 🆕 4연타 · 강베기(B-31): Stable Sword Outward Slash · High Attack · Power Slash · Great Sword Slash(Power) · 뼈만 FBX) — 3D → 도트 시험(아트 바이블 §4-1 3판) | Adobe Mixamo(사용자 Adobe 계정 · 2026-12-01 받음 · 원본 `D:/AI/mixamo_dl/` · 저장소에 담지 않음) | ✅ **권리 확인(2026-12-01 · 1차 출처)**: Adobe 도움말 «Mixamo \| Common questions»(최종 갱신 2021-09-14) — 캐릭터 · 동작을 개인 · 상업 · 비영리 프로젝트에 **로열티 없이** 쓸 수 있고 «Create video games»가 예로 적혀 있다. Adobe 직원 커뮤니티 FAQ(«Mixamo FAQ - Licensing…») — 🚫 **원본 FBX 를 배포 · 판매하지 않는다**(팀 안 공유는 된다) · 🚫 **기계 학습 학습에 쓰지 않는다** · 출처 표기 의무 없음. 우리는 원본을 찍어 **도트 그림으로 바꿔 넣으므로** 배포 금지에 걸리지 않는다고 본다(🔸 AI 판단). 이 길을 채택하면 «빌린 것»에서 정식 행으로 옮긴다 |
| 🧪 | 3D 주인공 메시 2벌(A `ph_hero_00001.glb` · B `ph_hero_b_00001.glb`) + **몬스터 4벌**(`mon_{imp,sinner,caster,brute}_00001.glb` · 2026-12-02 · 입력 그림 = `Studio/projects/ProjectH/resources/art/out/monster3d/monster3d_input/` Nova Anime XL · 시드 = 그 폴더의 art_manifest) — 3D → 도트 · 프로토 적 그림(`Prototype/arpg/assets/m_*`) | **Pixal3D**(ComfyUI 내장 · MIT — `Notes/AI_3D_생성.md` §1) · 입력 그림 = 우리 생성(Nova Anime XL · `out/hero3d/hero3d_input/`) · 원본 `D:/AI/ComfyUI_3d/output/3d/` · 저장소에 담지 않음 | 형상 도구는 상업 가능(MIT) |
| 🧪 | 🆕 구역 1 새 몬스터 다섯(B-64 · 2026-12-04) — 메시 `mon2_{blister,sleeper,wailer,oxguard,lotus}_00001.glb`(Pixal3D) · 리깅 `mon2_*_mia_mia.glb`(MIA) · 도트 `Prototype/arpg/assets/m_{blister,sleeper,wailer,oxguard,lotus}/` | 입력 그림 = 우리 생성(Nova Anime XL · 화풍 `monster3d_input` · `monster3d_ghoul` · 시드 161100 ~ 161500 · `Studio/projects/ProjectH/resources/art/out/monster3d/`) · 동작 = 위 Mixamo 줄의 Mutant 클립(m_idle · m_walk · m_swipe · m_cast · m_die) · 🆕 2026-12-05 옥졸 공격 = Stabbing(`stab_rear.fbx` · 주인공 찌르기와 같은 Mixamo 클립) · 창 = 우리가 Blender 상자로 만든 것(`weapon_parts.py`) | 🟡 MIA 는 위 줄과 같은 판단(Mixamo 데이터로 학습) |
| 🧪 | 3D 주인공 리깅 2벌(`ph_hero_mia_mia.glb` · `ph_hero_b_mia_mia.glb`) | **Make-It-Animatable(MIA)** — 코드 MIT · ComfyUI-UniRig 래퍼 GPL-3.0(도구로만) | 🟡 **MIA 는 Mixamo 데이터로 학습됐다**(Mixamo 는 ML 학습을 금지) — 출력에 Mixamo 데이터가 들어 있지는 않지만 위험이 0 은 아니다(`Notes/AI_3D_생성.md` §1-3). ✅ **사용 결정 2026-12-02**(김덕규 «ㅇㅇ 써도 돼» · 정본 = `Notes/AI_3D_생성.md` §1-3) |
| 🧪 | 바닥 타일 `Prototype/arpg/assets/floor/ice_c3.png`(2026-12-02) | 우리 생성 — Nova Anime XL · 화풍 `floor_tex`(이음매 없음 · ComfyUI SeamlessTile) · 원화 `Studio/projects/ProjectH/resources/art/out/floor/floor_tex/floor_ice_c_v03.png` · 접기 = `compose/floor/fold_floor.py`(256칸 · 12색 · 밝기 0.07 ~ 0.32) | 원화 · 시드 = 그 폴더 art_manifest |
| 🧪 | 시작 장면 그림 `Prototype/arpg/assets/intro/`(2026-12-02 · B-21) — 절벽 면 · 낭떠러지 타일 · 앙상한 나무 · 주인공 «누웠다 일어나기 · 둘러보기» 41장(🔄 B-22 검 없이 찍은 판) · 땅에 꽂힌 검 1장(`compose/hero3d/px_prop_sword.py` — 주인공 손의 검과 같은 상자 셋 · Blender 로 직접 만든 모양) · 검 없는 주인공 대기 · 달리기 8방향 216장(`assets/hero_b_ns/`) | 우리 생성 — Nova Anime XL · 화풍 `tex_seamless`(절벽 면 `intro_rockface_v03` · 낭떠러지 `intro_abyss_v03`) · `intro_prop`(나무 `intro_tree_i45_v01` — 코드로 그린 실루엣 `compose/intro/tree_hint.py` 를 img2img 입력으로) · 원화 `Studio/projects/ProjectH/resources/art/out/intro/` · 접기 = `compose/intro/export_intro.py` · 주인공 동작 = 위 Mixamo 행(3D → 도트) | 원화 · 시드 = 그 폴더 art_manifest |
| 🧪 | 설산 맵 `Prototype/arpg/assets/world/`(2026-12-02 · B-24) — 한 장 3600 × 2600 · 걷기 지도 · 나무 소품 세 벌 | 우리 생성 — Nova Anime XL · 화풍 `floor_tex`(눈 `snow_top_b_v03` — 바위 덩어리를 지워 씀) · `tex_seamless`(절벽면 `rock_snow_face_v02`) · 낭떠러지 = 시작 장면 타일 · 나무 = 🔄 마른 나무 6가지(시작 장면 나무 + `world_tree_9 · 10 · 33 · 50 · 57` — 코드 밑그림 `compose/intro/tree_hint.py --vary` 위에 img2img) × 키 세 벌 · 게임이 좌우로 뒤집는다 · 굽기 = `compose/world/fold_tiles.py` → `bake_world.py`(지형 · 돌 · 소품 자리는 코드가 정한다 — 결정적) → `export_world_props.py` | 원화 · 시드 = `out/world/art_manifest.json` · 버린 시도(snow_top_a · c · d · world_prop 소품) 도 같은 곳 |
| 🧪 | 차가운 지옥 소품 11가지 `assets/world/props/`(얼음 가시 셋 · 목까지 갇힌 죄인 · 얼음에 갇힌 죄인 · 해골 · 제단 · 사슬 말뚝 · 🆕 공양상(P-15 🔸 · 시드 193100 · 밑그림 `prop_hint.py` offering) · 🆕 판결 팻말 · 명부 기둥(B-38 — 십자가를 뺐다) · 2026-12-02) | 우리 생성 — Nova Anime XL · 화풍 `world_prop`(회색 바탕) · 코드 밑그림 `compose/world/prop_hint.py` 위에 img2img 0.55 · 소재 목록만 웹 조사(단테 코키토스 · 얼음 지옥 게임 소품 — 아트 바이블 §7-2 · 남의 그림은 안 씀) | 원화 · 시드 = `out/world/art_manifest.json` |
| 🧪 | 🆕 B-67 꺼진 화로 `assets/world/props/brazier.png`(2026-12-04 · 형 «화로 리소스 comfyui로 뽑아야하는거 아니야?») | 우리 생성 — Nova Anime XL · 화풍 `world_obj` · 밑그림 `prop_hint.py` brazier + img2img 0.6 · 시드 195000 · 고른 판 v01 · 맵 색으로 다시 칠함 · 원화 `Studio/projects/ProjectH/resources/art/out/world/world_obj/obj_brazier_v01.png` | 불꽃은 게임이 칸 단위로 그린다 |
| 🧪 | 🆕 B-62 자연 소품 6가지 `assets/world/props/{rock_big,rocks,stump,log,shrub,drift}.png`(2026-12-04 · 형 «자연환경 느낌으로 된 소품들만 더») | 우리 생성 — Nova Anime XL · 화풍 `world_obj` · 밑그림 `compose/world/prop_hint.py` + img2img 0.55 · 시드 194000 ~ 194050 · 🔄 B-62-1 바위 · 그루터기는 다시 뽑음(시드 194100 ~ 194120 · 밑그림 rock_big2 · rocks2 · stump2 · 맵 색으로 다시 칠함) · 고른 판 = 아트 바이블 §7-2 · 원화 `Studio/projects/ProjectH/resources/art/out/world/world_obj/` | 감사 통과(2026-12-04 · 통과 3 · 차단 0) · 🔄 판결 팻말 · 명부 기둥은 B-62 로 설산에서 뺐다(그림 파일은 남겨 둠) |
| 🧪 | 주인공 🔄 «피 묻은 식칼»(B-27 · 옛 피묻은 단검) — 손의 식칼 · 땅에 꽂힌 식칼 · 아이콘 | Blender 상자 조각(`compose/hero3d/weapon_parts.py` knife · 우리가 만든 모양) · 같은 3D 동작으로 다시 찍음 · 아이콘 = 코드 밑그림 + img2img(`icon2_knife`) | — |
| 🧪 | 아이콘 8개 `assets/icons/`(무기 · 피묻은 단검 · 갑옷 · 반지 · 목걸이 · 베기 · 회전베기 · 대시 · B-29) | 우리 생성 — Nova Anime XL · 화풍 `icon_dark` · 코드 밑그림 `compose/icons/icon_hint.py` 위에 img2img 0.72 → 32칸 · 16색(`export_icons.py`) | 원화 · 시드 = `out/boss_icons/art_manifest.json` |
| 🧪 | 리카온(B-28) `assets/m_lyc/` — 네 발 늑대 · 🔄 8방향 · 대기 12 · 걷기 8 · 덮치기 9 · 쓰러짐 6 | 원화 = ProjectEighth 리카온 원화(같은 스튜디오 · `ProjectEighth/resources/art/out/boss/pick3/r3_lycaon_b_alpha_v01_cut.png`)를 바탕으로 img2img 0.5(`lyc2_v01` · 화풍 `beast3d_input`) → Pixal3D(MIT) → 뼈대 · 동작 = 우리 코드(`compose/hero3d/px_beast.py` · Mixamo 안 씀) | 원화 · 시드 = `out/boss_icons/art_manifest.json` |
| 🧪 | 글꼴 «맑은 고딕» | Windows 시스템 글꼴 | 웹 프로토에서 이름으로 부를 뿐 파일을 담지 않는다. 출시 전 교체(`studio_fonts.md`) |

---

## 히스토리

| 날짜 | 작업자 | 내용 |
| --- | --- | --- |
| 2026. 12. 2. | GAME-ORIENTED | 3절 지옥 소품 + 공양상(🔸 P-15 · 시드 193100 · 같은 모델 · 밤 자율 작업) |
| 2026. 12. 4. | GAME-ORIENTED | 3절 B-67 꺼진 화로(world_obj · 시드 195000) |
| 2026. 12. 4. | GAME-ORIENTED | 3절 구역 1 새 몬스터 다섯(B-64 · Pixal3D · MIA · Mutant 클립) |
| 2026. 12. 4. | GAME-ORIENTED | 3절 B-62-1 바위 · 그루터기 다시 뽑음(194100 ~ 194120) |
| 2026. 12. 4. | GAME-ORIENTED | 3절 B-62 자연 소품 6가지(world_obj) · 판결 팻말 · 명부 기둥 설산에서 뺌 |
| 2026. 12. 4. | GAME-ORIENTED | 3절 Mixamo — Stabbing 뒷손을 우클릭 찌르기로 게임에 넣음 |
| 2026. 12. 4. | GAME-ORIENTED | 3절 Mixamo — 받아 둔 클립 10(Stabbing 2 · 예티 후보 7 · Hit Reaction · 형 로그인 · 게임엔 아직 안 넣음) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 Mixamo 클립 — 4연타 · 강베기(Great Sword Slash 새로 받음) · 강베기 아이콘 |
| 2026. 12. 2. | GAME-ORIENTED | 3절 리카온(B-28 · Eighth 원화 바탕 · 네 발 뼈대 우리 코드) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 피묻은 단검 → 피 묻은 식칼 · 나무 키 3 ~ 4.5배 |
| 2026. 12. 2. | GAME-ORIENTED | 3절 아이콘 8개(B-29) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 지옥 소품 — 십자가 빼고 판결 팻말 · 명부 기둥(B-38 · 시드 193080 · 193090) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 차가운 지옥 소품 9가지 · 피묻은 단검 |
| 2026. 12. 2. | GAME-ORIENTED | 3절 설산 맵 나무 1 → 6가지(형 «나무 모양이 다 비슷해서 이상해») |
| 2026. 12. 2. | GAME-ORIENTED | 3절 설산 맵(B-24 · 로컬 생성 눈 · 절벽 타일 + 코드로 굽는 지형) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 시작 장면 행 — B-22 검 없는 주인공 · 땅에 꽂힌 검 |
| 2026. 12. 2. | GAME-ORIENTED | 3절 시작 장면 그림(절벽 면 · 낭떠러지 · 나무 — 로컬 생성) · Mixamo 클립에 Getting Up From Back · Looking Around |
| 2026. 12. 2. | GAME-ORIENTED | 3절 바닥 타일(로컬 생성 · 이음매 없음) |
| 2026. 12. 2. | GAME-ORIENTED | 3절 몬스터 4벌(3D → 도트 · 프로토 적 교체) · 빌린 적 4종 뺌 · Mixamo 클립 목록 갱신 |
| 2026. 12. 2. | GAME-ORIENTED | 3절 3D 메시(Pixal3D · MIT) · 리깅(MIA · 🟡 Mixamo 로 학습 — 채택 시 DECISIONS) 행 · Mixamo 클립 6개(Happy Idle · Standing Idle 추가) |
| 2026. 12. 1. | GAME-ORIENTED | 3절 Mixamo 동작 클립 2 → 4개(대기 · 걷기) · 권리 확인 — Adobe 도움말(상업 게임 로열티 없음) · 직원 FAQ(원본 배포 · ML 학습 금지 · 표기 의무 없음) |
| 2026. 12. 1. | GAME-ORIENTED | 3절 Mixamo 동작 클립 2개(🧪 시험 · 약관 미확인) |
| 2026. 12. 1. | GAME-ORIENTED | 키아트 — ClassipeintXL · Real-ESRGAN · U-2-Net 행 · 2절 키아트 행 |
| 2026. 12. 1. | GAME-ORIENTED | 최초 작성 — 주인공 정본(시트 7)을 채택하면서 그 모델 둘을 적었다(ProjectIdle 에서 확인된 권리를 그대로 옮김 · 이 프로젝트에서 감사 재통과). 프로토가 빌린 적 그림 · 시스템 글꼴을 🧪 로 표시 |
