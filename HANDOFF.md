# 웹 포트폴리오 인수인계 문서

최종 정리일: 2026-11-30  
작업 경로: `C:\Project\webPortfolio`  
Git 원격 저장소: `https://github.com/LKH1134/webPortfolio.git` (2026-11-30 기준 인증 없이 읽기 가능)  
현재 브랜치: `main`  
문서 대상: 후속 작업자 및 코딩 에이전트

## 1. 프로젝트 개요

게임 기획자 이기현의 정적 웹 포트폴리오다. 별도 빌드 과정 없이 HTML 파일을 직접 열어 확인하며, Pretendard 로컬 웹폰트를 사용한다.

- `index.html`: 메인 포트폴리오
- `resume.html`: 이력서
- `cover-letter.html`: 자기소개서
- `images/`: 프로젝트 이미지, 아이콘, 증명사진
- `images/steam/`: Steam 게임 썸네일 190개
- `fonts/`: Pretendard 웹폰트
- `steam_games_okey84_2026-11-04_thumbnails.pdf`: Steam 게임 목록 PDF. 페이지에서 참조하지 않음

`_next`, `index.rsc`, `vinext-client-entry-manifest.json`, `.vite` 등은 초기 웹 내보내기에서 생성된 레거시 파일이다. 소스로 사용하지 않는다. 단, `404.html`이 `_next`를 참조하므로 삭제할 때는 함께 정리한다.

## 2. 실행 및 확인 방법

빌드 명령은 필요 없다. `C:\Project\webPortfolio\index.html`을 브라우저에서 직접 연다. 이미지와 페이지 링크는 로컬 상대 경로이므로 다른 기기로 옮길 때는 폴더 전체를 복사한다.

수정 후 최소 확인 항목:

1. 데스크톱과 모바일 폭에서 세 페이지 열기
2. 프로젝트 카드 인디케이터 클릭과 카드 위 마우스 휠 전환
3. Steam 목록 펼치기/접기와 목록 내부 스크롤
4. 외부 문서 링크가 새 탭에서 열리는지 확인
5. 이력서 증명사진과 인적사항 표 하단 정렬
6. Chrome과 iOS Safari에서 레이아웃 및 터치 스크롤
7. 마스킹한 개인정보가 다시 노출되지 않았는지 확인 (8장)

## 3. 현재 디자인 시스템

- 기본 강조색: `#5F90F0`
- 첫 섹션의 밝은 배경색: `#BDF8FC`
- 첫 섹션의 짙은 텍스트색: `#17233F`
- 밝은 파란 보조 배경: `#EEF3FF`
- 기본 본문색: `#08090a`
- 폰트: `fonts/Pretendard-Regular.woff2`, `Pretendard-Medium.woff2`, `Pretendard-SemiBold.woff2`

새로운 요소를 추가할 때도 위 팔레트를 우선 사용한다.

## 4. 메인 페이지 현황

### 첫 섹션

- 문구: `프로젝트의 토대, 기획자 이기현입니다.` (`토대`를 `<em>`으로 강조)
- 과거의 이미지 갤러리와 자동 전환 기능은 제거됐다. 관련 CSS 일부는 남아 있다.

### 프로젝트 경험

- 한 번에 카드 1개만 표시하며, 인디케이터 클릭 또는 카드 위 휠로 전환한다. 전환 잠금 간격은 `420`ms다.
- 카드 위에서는 첫 카드와 마지막 카드에서도 페이지 스크롤이 차단된다.

| 순서 | 프로젝트 | 인원 | 기간 | 역할 | 결과물 |
|---|---|---|---|---|---|
| 01 | More Must Mush | 5인 | 2026.09 ~ 2026.11 | 허들 설계 및 개발 | itch.io(PC), 단기 콘텐츠 제안서 |
| 02 | High Num | 5인 | 2026.08 ~ 2026.09 | 시스템 기획 · 프로그래밍 | itch.io, 이벤트 및 보상 시스템 기획서, 데이터 테이블 구조도 |
| 03 | 마인스톡 | 3인 | 2026.07 | 이미지 · 사운드 리소스 | 리소스 명세서, 리소스 모음 폴더 |

- 이미지: `more-must-mush.png`, `highnum.png`, `minestock.png`
- 아이콘: `highnum-icon.png`, `minestock-icon.png` (More Must Mush는 아이콘 없음)

### 보유 기술 및 게임 경험

- 보유 기술: Unity, PowerPoint, Excel, AI 도구, Git
- 게임 경험: Steam 게임 190개를 누적 플레이 시간순으로 표시(2026.11.04 기준). 썸네일, 플레이 시간, 도전 과제를 포함한다.
- 토글 버튼의 `전체 190개 보기`는 HTML과 JavaScript에 하드코딩되어 있으므로 개수가 바뀌면 함께 수정한다.

### Contact

- 이메일은 하이퍼링크가 아닌 일반 텍스트다. 전화번호는 마스킹 대상이다(8장).
- 아이콘: `images/gmail-icon.png`, `images/phone-icon.png`

## 5. 이력서 현황

- 인적사항 및 증명사진(`images/id-photo.webp`). 생년월일, 연락처, 거주지는 마스킹 대상이다(8장).
- 프로젝트 경험: 마인스톡, HighNum, More Must Mush (오래된 순)
- 보유 기술: Unity, PowerPoint, Excel, AI 도구, Git
- 교육 이력: 한국성서대학교 졸업, 디벨로켓 과정(2026.06 ~ 2026.12)
- 업무 이력: GS25
- 희망 연봉: 입사 후 결정
- 출근 가능일: `XXXX.XX.XX` (아직 정해지지 않은 임시값이며 마스킹이 아님)

## 6. 자기소개서 현황

지원 동기, 경험 및 역량, 문제 해결 능력, 목표 및 포부의 본문이 모두 입력되어 있다.

- 목표 및 포부에 `(회사 이름)` 자리표시자가 남아 있다.
- More Must Mush 내용은 아직 없다.
- Word 붙여넣기 잔재(`mso-*`, `<o:p>`)와 잘못된 `<p>` 중첩이 있다.

## 7. 외부 링크

- More Must Mush itch.io: `https://minsung0421.itch.io/moremustmush`
- 단기 콘텐츠 제안서: `https://drive.google.com/file/d/1-B-OJGYaxm7MP7AesrlG05VeEqw1gdjW/view?usp=drive_link`
- 하이넘 itch.io: `https://panasaga.itch.io/highnum`
- 이벤트 및 보상 시스템 기획서: `https://drive.google.com/file/d/1bH8mo7WPFVuDRl3oOy-CSsLxg3vRgLzZ/view?usp=drive_link`
- 데이터 테이블 구조도: `https://drive.google.com/file/d/1QoIE6mO0nk5Xbg2mynd-JQXiUhP5mNI3/view?usp=drive_link`
- 마인스톡 리소스 명세서: `https://docs.google.com/spreadsheets/d/14z6vJ1G5oFnON3kpvcNvYBlzzcKoESQh-5h1Ldtansw/edit?usp=drive_link`
- 마인스톡 리소스 모음: `https://drive.google.com/drive/folders/1u8IeS9hOO1J9t3b3Bjmz3twvjLvbykMA?usp=drive_link`

외부 링크는 `target="_blank"`와 `rel="noopener noreferrer"`를 유지한다. 2026-11-30 점검에서는 접속 여부를 확인하지 않았다.

## 8. 개인정보 처리

| 항목 | 표기 | 위치 |
|---|---|---|
| 생년월일 | `XXXX.XX.XX` | `resume.html` |
| 전화번호 | `010-XXXX-XXXX` (메인은 `010 - XXXX - XXXX`) | `resume.html`, `index.html` |
| 거주지 | `경기도 XXX` | `resume.html` |

- 이름, 이메일, 증명사진, 병역여부는 공개를 유지한다. 이메일은 페이지에 남은 유일한 연락 수단이다.
- 실제 값을 이 문서를 포함한 저장소 파일에 적지 않는다. 생년월일은 2026-11-03에 마스킹했다가 2026-11-27 이력서 수정 때 다시 노출된 적이 있다.
- 과거 커밋에는 실제 값이 남아 있다. 완전히 제거하려면 Git 이력 재작성과 강제 푸시가 필요하며, 저장소 비공개 전환도 방법이다. 둘 다 사용자 승인 후 진행한다.

## 9. 코드 유지보수 주의사항

- HTML 3개는 CSS와 JavaScript가 파일 내부에 포함된 단일 파일 구조다.
- CSS가 긴 한 줄과 후반 override 선언으로 누적되어 있다. 뒤쪽 선언이 최종 적용되므로 정리할 때 우선순위를 보존한다.
- 이미지 이름과 경로를 바꾸면 HTML의 참조도 함께 수정한다.
- 과거 편집 모드(`editor.js`, `editor.css`)는 2026-11-27에 삭제됐다.
- 사용자가 직접 HTML을 편집할 수 있다. 수정 전 최신 파일을 다시 읽고 사용자 변경을 덮어쓰지 않는다.

## 10. Git 상태

- 문서 갱신 직전 마지막 커밋: `27daa77 [ADD] 프로젝트 정보에 MMM 추가` (`origin/main`과 동일)
- 문서 갱신과 개인정보 마스킹: `HANDOFF.md`, `index.html`, `resume.html` 수정
- 커밋과 푸시는 사용자 요청 또는 승인을 받은 뒤 수행한다. 커밋 여부는 `git status`로 확인한다.

## 11. 후속 작업 우선순위

1. Git 이력에 남은 개인정보 처리 방법 결정
2. 자기소개서의 `(회사 이름)` 교체
3. 이력서 출근 가능일 입력
4. 자기소개서에 More Must Mush 추가 여부 결정
5. 표기 통일: `High Num` / `HighNum` / `하이넘`, 하이넘 역할(메인 `시스템 기획 · 프로그래밍`, 이력서 `보상 기획 및 개발`), 프로젝트 순서
6. 디벨로켓 과정의 `이수` 표기 확인 (2026.12 종료)
7. 자기소개서 Word 잔재 제거, 중복 CSS 정리, HTML 유효성 검사
8. `more-must-mush.png`(약 3.8MB) 압축, 미사용 `communication.png`와 Steam PDF 정리 여부 결정
9. 카드 영역의 휠 스크롤 차단 개선 여부 결정
10. 외부 링크 접속 및 모바일 Safari 최종 검수
