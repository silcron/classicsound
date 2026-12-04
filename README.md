# Chapter 6 · Classic Sound

모바일프로그래밍 수업에서 음원 파일과 곡 정보를 저장하는 방법을 실습했습니다. 음원과 이미지는 Firebase Storage에 올리고, 작곡가·태그·카테고리와 파일 주소는 Firestore에 기록했습니다.

## 개발일지

| 날짜 | 작업 내용 |
| --- | --- |
| 2026.11.18 | **웹 관리자 화면 실행.** Chrome 디버그 연결을 점검하고 앱을 열면 업로드 화면부터 보이도록 연결했습니다. 관리자 화면에서 쓰지 않는 SQLite 초기화는 시작 과정에서 분리했습니다. |
| 2026.11.18 | **음원과 곡 정보 저장.** 파일 선택기로 읽은 음원과 선택한 이미지를 Storage에 올린 뒤, 내려받기 주소를 곡 정보와 함께 Firestore에 저장하도록 수정했습니다. 저장 중에는 버튼을 비활성화해 같은 파일을 다시 올리는 일을 막았습니다. |
| 2026.11.18 | **Firestore 저장 위치 수정.** 파일은 올라갔지만 문서가 보이지 않아 연결을 확인했습니다. 코드가 기본 데이터베이스를 사용하고 있어서, 업로드와 목록 조회에서 공통으로 실습용 `music` 데이터베이스를 사용하도록 고쳤습니다. |
| 2026.11.21 | 11월 18일에 수정한 관리자 화면과 업로드 코드를 정리했고, 음악 목록·검색·재생 관련 실습 소스도 함께 공개했습니다. |

## 구현 항목

- [x] 파일 선택부터 업로드, URL 가져오기까지의 과정과 현재 진행 단계를 표시했습니다. [관리자 업로드 화면](lib/admin/upload_page.dart)
- [x] 곡 정보가 `music` 데이터베이스의 `files` 컬렉션에 저장되도록 연결하고, Firestore 기록까지 끝나면 완료 메시지를 표시하도록 했습니다. [Firestore 공통 연결](lib/data/firestore_database.dart)
- [x] 관리자 화면과 별도로 음악 목록·검색·재생 화면 코드를 정리했습니다. [목록 화면](lib/view/main/main_page.dart) · [검색 화면](lib/view/main/sound/sound_search_dialog.dart) · [재생 코드](lib/view/main/sound/player_widget.dart)

[모바일프로그래밍 수업 프로젝트 목록](https://github.com/silcron/mobile-programming)
