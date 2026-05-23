# BPM 키워드 트래킹 — Suno AI 170 BPM 실험 기록

Suno AI가 요청 BPM을 정확히 생성하는 데 영향을 주는 키워드를 추적한다.
기준 BPM: **170 BPM** / 허용 범위: **±12%** (149.6 ~ 190.4 BPM)

---

## 1. Negative 키워드 (BPM을 낮추는 앵커)

| 키워드 | 실제 생성 BPM | 앵커 원인 추정 | 확인 곡 |
|---|---|---|---|
| `disco` | ~120 BPM | 디스코 장르 자체가 120 BPM 중심 | 마찰, 도취 |
| `disco funk` | ~123~126 BPM | disco 앵커 동일 | 마찰, 도취 |
| `disco-influenced house` | ~129~132 BPM | disco 단어가 남아 앵커 작동 | 회전 |
| `cello` | ~130~132 BPM | 첼로 학습데이터가 클래식/슬로우 중심 | 공명 (1·2차) |
| `cello` + `orchestral` | ~140 BPM | 오케스트라 성향 추가로 소폭 상승하나 여전히 저조 | 공명 (1차) |
| `bandoneon` | ~129~132 BPM | 탱고 앵커 (60~80 BPM 훈련 데이터) → EDM 키워드로 일부 상쇄 | 공명 (3·4차) |
| `arpeggio` (어쿠스틱 악기와 함께) | ~130 BPM | 클래식 아르페지오 연상으로 템포 하락 추정 | 공명 (2·3차) |
| `synthwave` (단독 또는 funky house와 혼용) | 일부 버전 ~129 BPM | synthwave가 레트로 80s 템포(100~130)로 끌릴 수 있음 | 파문 v1 |

---

## 2. Positive 키워드 (170 BPM 유지에 효과적)

| 키워드 | 효과 | 비고 |
|---|---|---|
| `four-on-the-floor kick` | ✅ 강함 | EDM house 비트 고정 핵심 |
| `four-on-the-floor pounding kick on every beat` | ✅ 매우 강함 | 더 명시적인 표현이 효과적 |
| `steady 4/4` | ✅ 보조 | 박자표 명시 |
| `clear downbeat` | ✅ 보조 | 다운비트 강조 |
| `consistent tempo` | ✅ 보조 | 템포 일관성 요청 |
| `consistent 170 BPM throughout` | ✅ 강함 | 전곡 170 BPM 유지 명시 |
| `uptempo` | ✅ 강함 | 빠른 템포 신호, 어쿠스틱 앵커 상쇄에 효과 |
| `high energy` | ✅ 보조 | 에너지 레벨로 템포 간접 유도 |
| `driving beat` | ✅ 보조 | 추진력 있는 비트 강조 |
| `energetic` | ✅ 보조 | 에너지 강조 |
| `epic EDM` | ✅ 강함 | 페스티벌 EDM → 고BPM 연상 |
| `funky house` (disco 없이) | ✅ 강함 | disco 앵커 없이 house groove 유지 |
| `EDM house` | ✅ 중간 | 어쿠스틱 악기와 함께 쓰면 앵커 극복 미흡 |

---

## 3. 곡별 BPM 트래킹

| 날짜 | 곡명 | 요청 BPM | 핵심 스타일 키워드 | v1 검출 | v2 검출 | 판정 |
|---|---|---|---|---|---|---|
| 2026-05-23 | 마찰 Friction | 170 | disco funk punk, distortion guitar, slap bass | ~126 ❌ | ~126 ❌ | 전량 제외 |
| 2026-05-23 | 도취 Intoxication | 170 | disco funk, saxophone | ~123 ❌ | ~126 ❌ | 전량 제외 |
| 2026-05-23 | 회전 Spin | 170 | disco-influenced house, harpsichord | ~129 ❌ | ~132 ❌ | 전량 제외 |
| 2026-05-23 | 파문 Ripple | 170 | funky house, synthwave, marimba | ~172 ✅ | ~129 ❌ | v1만 진행 |
| 2026-05-23 | 성소 Sanctum | 170 | epic EDM, pipe organ | 172.3 ✅ | 178.2 ✅ | 전량 진행 |
| 2026-05-23 | 공명 Resonance | 170 | epic EDM house, cello, orchestral string pads | ~140 ❌ | ~140 ❌ | 전량 제외 |
| 2026-05-23 | 공명 Resonance | 170 | EDM house, cello (오케스트라 제거) | 132.5 ❌ | 129.2 ❌ | 전량 제외 |
| 2026-05-23 | 공명 Resonance | 170 | EDM house, bandoneon, arpeggio | 132.5 ❌ | 129.2 ❌ | 전량 제외 |
| 2026-05-23 | 공명 Resonance | 170 | uptempo EDM house, bandoneon, BPM강화 키워드 | 172.3 ✅ | 129.2 ❌ | v1만 진행 |
| 2026-05-23 | 약진 Surge | 170 | epic house funk, banjo, BPM강화 키워드, 장르앵커 없음 | 172.3 ✅ | 172.3 ✅ | 전량 진행 |

---

## 4. 패턴 요약

### 장르별 BPM 앵커 (170 BPM 요청 시)

| 장르/악기 | 실제 생성 BPM 범위 | 170 BPM 달성 가능 여부 |
|---|---|---|
| `epic EDM` + 악기 | 170~180 BPM | ✅ 안정적 |
| `funky house` (disco 없음) | 170~175 BPM | ✅ 대체로 안정 |
| `EDM house` (악기 없음) | 170~175 BPM | ✅ 안정적 |
| `epic house funk` + 발현악기(banjo 등) + BPM강화 | 172 BPM | ✅ 매우 안정적 (양쪽 모두 동일 BPM) |
| `EDM house` + 어쿠스틱 악기 | 130~145 BPM | ⚠️ 불안정, BPM강화 필수 |
| `disco-influenced house` | 129~132 BPM | ❌ disco 앵커 |
| `disco funk` | 120~126 BPM | ❌ 사용 금지 |

### 어쿠스틱 악기 + 170 BPM 시 권장 처방

어쿠스틱 악기 키워드(cello, bandoneon 등)를 써야 할 때:
1. `uptempo` 추가
2. `four-on-the-floor pounding kick on every beat` 추가
3. `consistent 170 BPM throughout` 추가
4. `high energy` + `driving beat` + `energetic` 추가
5. `arpeggio` 단어 제거 (어쿠스틱 악기와 결합 시 앵커 강화 가능성)
6. detect_bpm 결과 반드시 확인 — 두 버전이 달리 나올 수 있음 (랜덤성 존재)

---

## 5. 추가 기록 방법

새 곡 생성 후 detect_bpm 결과를 §3 테이블에 한 행씩 추가한다.
새 키워드 효과 발견 시 §1 또는 §2에 행을 추가한다.
