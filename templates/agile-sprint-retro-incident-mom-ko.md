# 애자일 스프린트 회고 및 장애 대응 회의록 템플릿 (한국어)

> **활용 대상:** 한국 프로덕트 · 모바일 · 백엔드 · QA 조직의 스프린트 회고(Retrospective) 및 서비스 장애 사후 분석(Postmortem). 무료 [OKR / QBR 점수판 생성기](https://metra-transcripts-ai.web.app/executive-quarterly-okr-review-builder?utm_source=github_template&utm_medium=ko_retro) 및 [다국어 회의 용어집 (Excel CSV)](https://metra-transcripts-ai.web.app/bilingual-glossary-builder?utm_source=github_template&utm_medium=ko_retro)와 함께 바로 활용하세요. 자세한 Android 오프라인 안내는 [METRA 한국어 공식 페이지](https://metra-transcripts-ai.web.app/ko?utm_source=github_template&utm_medium=ko_retro)에서 확인할 수 있습니다.

## 1. 스프린트 / 장애 리뷰 기본 정보
- **스프린트 · 릴리즈 버전:** `Sprint #__ · Android / Backend v__.__.__`
- **일시 및 진행 시간:** `YYYY-MM-DD HH:MM (~__분, 외부 녹음 봇 없이 로컬 기록)`
- **진행자 (Scrum Master / PM):** `[이름 / 직무]`
- **참석자:** `[Android]`, `[Backend]`, `[QA]`, `[Design]`, `[SRE]`
- **이번 주기 목표 달성률:** `OKR 점수 0.__ / 1.00 (__%)`

---

## 2. 회고 요약 (Keep · Problem · Try)
| 구분 | 핵심 논의 내용 (회의록 요약) | 합의된 실행 방향 |
| :--- | :--- | :--- |
| **Keep (유지할 점)** | 화면을 끈 상태에서도 3시간 연속 녹음이 끊기지 않아 회의 흐름 집중도 상승 | 다음 QBR 및 고객 인터뷰에도 Android 로컬 녹음 표준 유지 |
| **Problem (개선 필요)** | 한영 혼용 기술 용어(WakeLock, SLA 등)가 회의 후 팀별 문서마다 다르게 표기됨 | 배포 전 [다국어 용어집 생성기](https://metra-transcripts-ai.web.app/bilingual-glossary-builder?utm_source=github_template)로 용어 통일 |
| **Try (새로 시도할 점)** | 장애 트리아지 직후 Word (`.docx`) / CSV 액션을 30분 내 슬랙에 공유 | [Action Item 트래커](https://metra-transcripts-ai.web.app/meeting-action-item-tracker?utm_source=github_template)에서 담당자·기한 1:1 지정 |

---

## 3. 기술 부채 및 장애 재발 방지 결정사항 (Decisions)
1. **결정 K-01:** `420 MB` 이하 장시간 음성 파일(`.m4a`, `.mp3`, `.wav`, `.aac`) 임포트 테스트를 릴리즈 QA 체크리스트에 필수 포함.
2. **결정 K-02:** 보안 리뷰 및 내부 아키텍처 회의에서는 외부 클라우드 봇 참여를 제한하고 로컬 녹음 우선 정책 적용.

---

## 4. 담당자별 후속 조치 (Action Items)
| 우선순위 | 실행 항목 (Action Item) | 단일 담당자 | 마감일 | 상태 |
| :--- | :--- | :--- | :--- | :--- |
| `P0` | Android 백그라운드 배터리 최적화 예외 안내 UX 점검 및 QA 리포트 제출 | `[민수 (Android)]` | `YYYY-MM-DD` | `[ ] 진행 중` |
| `P1` | 한영 혼용 스프린트 용어표 Excel (`.csv` UTF-8) 팀 위키 업로드 | `[지영 (PM)]` | `YYYY-MM-DD` | `[ ] 대기` |
| `P1` | 차기 분기 OKR/QBR 스코어카드 Word (`.doc`) 초안 공유 | `[현우 (Tech Lead)]` | `YYYY-MM-DD` | `[ ] 완료` |

---

## 5. Android 오프라인 회의록 자동화 (METRA)
- **[METRA Google Play](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_ko_retro)**는 **매월 300분 무료 오프라인 영어 음성 인식**(*METRA On-Device Engine*, 비행기 모드 가능), 화면 꺼짐 상태 **최대 3시간 연속 녹음(Pro)**, 원거리 회의실 85Hz 소음 보정(v1.4.11), **8개 언어 Word (.docx) / PDF / Markdown 요약**(*METRA Super Intelligence*)을 지원합니다.
