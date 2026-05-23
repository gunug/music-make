# study_lyrics 작업 프로세스

한 곡 분량 작업 흐름. Suno 한 번 요청에 mp3 2개가 나오는 것을 전제로, **모든 후속 단계는 v1/v2 두 벌을 1:1로 끌고 간다.**

---

## 1. 음악 만들기

1. **주제·소재 결정** — 매번 사용자가 지정한다.
2. **제목·가사·스타일 프롬프트 작성**
   - 작법: [rule/lyrics.md](rule/lyrics.md), [rule/lyrics_rule.md](rule/lyrics_rule.md), [rule/lyrics_modern.md](rule/lyrics_modern.md), [rule/lyrics_add.md](rule/lyrics_add.md) 준수
   - 점검 우선순위: `lyrics_rule.md`(음절·강세 물리) > `lyrics_add.md`(유치 회피) > `lyrics_modern.md`(모던 톤) > `lyrics.md`(8원칙)
   - Suno 입력 형식: **[rule/suno_prompt_guide.md](rule/suno_prompt_guide.md) 참조** ← 언어 규칙 필독
   - 저장: `prompt/YYYYMMDD_HHMMSS_제목.md` (제목은 "한글 영문" 형식)
   - 필수 섹션: `## Title`, `## Style of Music`, `## Lyrics` (CLAUDE.md §4.2)

   > **언어 규칙 (필수)**
   > - `## Style of Music` → 영어만
   > - `[섹션 태그]` → 영어만 (`[Verse]`, `[Chorus]`, `[Long Intro]` 등)
   > - `(괄호 힌트)` → 영어만 (악기·연주 방향 묘사; 한글이면 Suno가 무시함)
   > - 노래하는 가사 본문 → **한글 OK** (v4/v5에서 한글 발음 지원)
   > - 인스트루멘탈 곡 → 모든 괄호 힌트를 영어로 작성
3. **Suno에서 mp3 생성·다운로드**
   - 도구: `mcp__suno-ai__create_song` (생성→다운로드까지 한 번에 처리)
   - 결과: **한 번 요청에 mp3 2개** (v1, v2)
   - 저장: [mp3/](mp3/)

---

## 2. 싱크 맞추기 + kick 추가

- 도구: `mcp__mp3-bpm-sync__*` (싱크·kick 추가가 내장되어 있음)
- 기준 BPM: 1단계 프롬프트의 `## Style of Music`에 적힌 BPM
- 처리 대상: **v1, v2 모두**
- 결과: 파일명에 `merge` 가 포함된 mp3가 생성됨 (예: `..._merged_hpf_NNNbpm.mp3`)
- 저장: [output/](output/)

---

## 3. 섬네일 만들기

- 룰: [rule/thumb_nail.md](rule/thumb_nail.md) (풀페이스 헬멧 시그니처 등)
- 도구: `mcp__gemini-image__generate_image`
- **곡당 2장 생성** — mp3 v1·v2 각각에 어울리도록 프롬프트를 달리한다.
- 저장: `png/YYYYMMDD_HHMMSS_{영문제목}_Thumbnail_v{N}_{variant}.png`

---

## 4. mp4 만들기

- 도구: `mcp__mp3-png-to-mp4__make_mp4`
- 매칭: **1:1 고정** — mp3 v1 ↔ png v1, mp3 v2 ↔ png v2
- 입력 mp3: 2단계 결과(`merge` 포함 파일)
- 해상도: 1280×720, fps=1, 오디오는 재인코딩 없이 copy
- 저장: `mp4/{곡명}_v{N}_{variant}.mp4`

---

## 5. 유튜브 메타데이터 작성

- 폴더: `youtube_script/` (이 프로젝트에 신설)
- 곡당 1개 md 파일, 헤더 구조: `## 유튜브 제목`, `## 유튜브 설명`, `## 태그`
- v1·v2 모두 같은 메타데이터를 쓸지, 분리할지는 곡별 판단

---

## 6. 유튜브에 업로드하기

- 도구: `mcp__youtube-upload__upload_video`
- 업로드 대상: 4단계의 mp4 **2개 모두**
- 공개 설정: **일부공개(unlisted) 고정**
- 재생목록: 업로드 시점엔 지정하지 않고, **사용자가 추후 수동으로 이동**

---

## 산출물 체크리스트 (한 곡 기준)

| 단계 | 산출물 | 개수 |
|---|---|---|
| 1 | `prompt/*.md` | 1 |
| 1 | `mp3/*.mp3` | 2 (v1, v2) |
| 2 | `output/*merge*.mp3` | 2 |
| 3 | `png/*_v1_*.png`, `*_v2_*.png` | 2 |
| 4 | `mp4/*_v1_*.mp4`, `*_v2_*.mp4` | 2 |
| 5 | `youtube_script/*.md` | 1 |
| 6 | YouTube 업로드(일부공개) | 2 |
