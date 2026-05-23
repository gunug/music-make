# Suno AI 프롬프트 입력 가이드

> 조사 기준: 2026-05 / Suno v4~v5.5 기준

---

## 1. 세 가지 입력 필드

| 필드 | 역할 | 언어 |
|---|---|---|
| **Style of Music** | 장르·BPM·악기·분위기·보컬 성별 등 음악 방향 | **영어만** |
| **Lyrics** | 가사 본문 + 섹션 구조 태그 + 방향 힌트 | 가사: 한글 OK / 태그·힌트: **영어만** |
| **Title** | 곡 제목 (생성에는 영향 적음) | 자유 |

---

## 2. Lyrics 필드 구조

```
[Section Tag]
(soft direction hint)
actual lyrics line
actual lyrics line

[Section Tag]
...
```

### 2.1 섹션 태그 `[ ]` — 영어만 인식

Suno는 섹션 라벨을 영어로 학습했다. **한글 섹션 라벨은 인식 불가**.

| 인식됨 (영어) | 인식 안 됨 (한글) |
|---|---|
| `[Verse 1]` | `[1절]` |
| `[Chorus]` | `[후렴]` |
| `[Long Intro]` | `[긴 인트로]` |
| `[Bridge]` | `[브릿지]` |
| `[Extended Outro]` | `[아웃트로]` |
| `[Build]` | `[빌드업]` |
| `[Breakdown]` | `[브레이크다운]` |
| `[Final Chorus]` | `[마지막 후렴]` |

**자주 쓰는 태그 목록**

```
[Intro] / [Long Intro]
[Verse 1] / [Verse 2]
[Pre-Chorus]
[Chorus]
[Bridge]
[Breakdown]
[Build] / [Build Up]
[Drop] / [Final Chorus] / [Big Drop]
[Outro] / [Extended Outro]
[Instrumental Break]
```

### 2.2 괄호 힌트 `( )` — 반드시 영어로

괄호 안 내용은 Suno에게 **음악적 방향 힌트**(악기·분위기·연주 방식)를 주는 "소프트 커맨드"다.  
Suno는 이 내용을 영어 기반으로 파싱한다. **한글로 쓰면 무시되거나 오해석됨**.

| 잘못된 예 (한글) | 올바른 예 (영어) |
|---|---|
| `(킥이 처음부터 박을 짚으며 깔린다)` | `(kick drums steady from the first beat)` |
| `(봉고가 따뜻한 손박자를 얹는다)` | `(warm bongo hand percussion joins)` |
| `(칼림바 멜로디가 밝게 열린다)` | `(kalimba melody opens brightly)` |
| `(드럼이 빠지고 패드만 남는다)` | `(drums drop out, only pads remain)` |
| `(베이스가 한 음씩 사라진다)` | `(bass fades out note by note)` |
| `(마지막 킥과 함께 잔향이 사라진다)` | `(final kick, reverb fades to silence)` |

### 2.3 실제 가사 — 한글 OK (v4/v5 기준)

노래로 불리는 가사 본문은 한글(Hangul)을 그대로 쓰면 된다.  
Suno v4/v5는 한글 발음을 자연스럽게 처리한다.  
한글 가사가 잘 동작하는 팁:
- Style of Music에 `Korean lyrics`, `Korean language` 명시를 추가하면 발음 품질이 올라간다.
- 한글 + 영어 혼용(Konglish)은 피한다 — 섞이면 발음이 불안정해진다.

---

## 3. Style of Music 필드

콤마로 구분된 한 줄. **영어만 사용**.

```
{BPM} BPM, {장르}, {보컬 성별 or instrumental}, {악기 목록}, {분위기}, {박자 안정성 키워드}
```

**박자 안정성 키워드** (BPM 고정 곡에 필수 — `CLAUDE.md §4.4.1` 참조):
```
steady 4/4, clear downbeat, four-on-the-floor kick, consistent tempo
```

**보컬 성별** (섬네일 인물 매칭에 사용):
```
male vocal / female vocal / duet / instrumental
```

**길이 보강 키워드** (짧게 끝나는 문제 방지 — `CLAUDE.md §4.2.2` 참조):
```
long atmospheric intro, extended outro, full arrangement
```

---

## 4. 인스트루멘탈 곡 전용 주의사항

인스트루멘탈 곡은 가사 대신 괄호 힌트로만 섹션을 채운다.  
이 경우 **모든 괄호 내용이 영어여야** Suno가 음악 구조를 이해한다.

**나쁜 예 (한글 힌트 — 무시됨)**:
```
[Long Intro]
(킥이 처음부터 한 박씩 또렷이 박을 짚으며 깔린다)
(봉고가 그 위로 따뜻한 손박자를 얹는다)
```

**좋은 예 (영어 힌트)**:
```
[Long Intro]
(steady kick from beat one, no hesitation)
(warm bongo hand percussion layers on top)
(shakers and hi-hat fill in the grid)
(kalimba melody rises from the distance)
```

---

## 5. 요약 체크리스트

- [ ] `[]` 섹션 태그: 영어
- [ ] `()` 괄호 힌트: 영어
- [ ] `## Style of Music`: 영어
- [ ] 가사 본문(노래로 불릴 텍스트): 한글 OK
- [ ] 인스트루멘탈 곡: 가사 자리에 영어 괄호 힌트로 채움
- [ ] 한글 가사 곡: Style of Music에 `Korean language` 추가 권장

---

## 참고 출처

- [Suno AI Meta Tags Guide — Jack Righteous](https://jackrighteous.com/en-us/pages/suno-ai-meta-tags-guide)
- [Suno V5.5 Reference — Blake Crosley](https://blakecrosley.com/guides/suno)
- [Suno Tags List 2026 — Musci.io](https://musci.io/blog/suno-tags)
- [Suno AI Metatags Guide — OpenMusicPrompt](https://openmusicprompt.com/blog/suno-ai-metatags-guide)
- [Suno Prompts for Korean Music — HookGenius](https://hookgenius.app/learn/suno-korean-prompts/)
