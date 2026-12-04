# 이우 졸업생 학부모 모임 · 소모임 온라인 전시

전시 페이지: https://leader221.github.io/iwoo-exhibit/

## 누구나 올리는 사진 (Cloudinary)

- 전시 페이지의 '사진 올리기'로 올린 사진은 Cloudinary 계정(cloud: `inursitq`)의 `iwoo-exhibit` 폴더에 저장돼요.
- 처음 올릴 때 모임 암호를 물어봐요. 암호는 페이지에 원문이 아닌 계산값으로만 들어 있어요. 바꾸고 싶으면 Claude에게 새 암호로 바꿔 달라고 하면 돼요.
- 엉뚱한 사진은 Cloudinary 관리 화면 → Assets → `iwoo-exhibit` 폴더에서 지우면 1분쯤 뒤 전시에서 사라져요.
- 올린 사람은 10분 안에는 사진을 눌러 '내리기'로 직접 지울 수 있어요.

## 방명록과 사진 댓글 (Firebase)

- 방명록과 댓글은 Firebase 프로젝트 `iwoo-exhibit`의 Firestore(서울)에 저장돼요. 글을 쓸 때도 처음 한 번 모임 암호를 물어봐요.
- 보안 규칙상 누구나 읽고 새 글을 쓸 수만 있고, 고치거나 지울 수는 없어요. 글 길이는 300자, 이름은 20자까지예요.
- 엉뚱한 글은 Firebase 콘솔 → Firestore Database → 데이터 → `guestbook`(방명록) 또는 `comments`(댓글)에서 해당 문서를 열고 삭제하면 돼요.

## 대표가 직접 거는 방법 (GitHub)

1. 카톡으로 받은 사진을 휴대폰이나 PC에 저장해요.
2. 아래 표에서 맞는 폴더를 열고, 오른쪽 위 **Add file → Upload files**를 눌러 사진을 올려요.
3. 아래쪽 **Commit changes**를 누르면 1~2분 뒤 전시 페이지에 보여요. (보는 사람 화면에는 최대 10분쯤 늦게 보일 수 있어요.)

| 전시실 | 폴더 |
| --- | --- |
| 도미솔 | `photos/domisol` |
| 역마살 | `photos/yeokmasal` |
| 닥사 | `photos/daksa` |
| 쉼 | `photos/rest` |
| 땐동 | `photos/ddendong` |
| 독서 | `photos/books` |
| 가리온 축구단 | `photos/garion` |
| 개인 전시 · 그림 | `photos/personal-drawing` |
| 개인 전시 · 사진 | `photos/personal-photo` |
| 개인 전시 · 글 | `photos/personal-writing` |
| 개인 전시 · 도전 | `photos/personal-challenge` |
| 개인 전시 · 만들기 | `photos/personal-making` |
| 개인 전시 · 기록 | `photos/personal-record` |
| 개인 전시 · 개발 | `photos/personal-dev` |

## 파일 이름 규칙 (선택)

- 파일 이름에 날짜와 설명을 넣으면 화면에 그대로 보여요. 예: `2027-03-12_첫 공연.jpg`
- 카톡에서 저장한 `KakaoTalk_20270312_123456789.jpg` 같은 이름은 날짜만 읽어서 보여 줘요.
- 최신 날짜가 먼저 보여요.

## 알아 두면 좋은 것

- 이 저장소와 전시 페이지는 링크를 아는 누구나 볼 수 있어요. 사진 속 사람의 공개 동의를 받은 사진만 올려 주세요.
- 사진을 내리려면 그 사진 파일을 열고 오른쪽 위 메뉴(…)에서 **Delete file**을 누르면 돼요.
- 카톡으로 받은 사진은 이미 크기가 줄어 있어서 그대로 올려도 괜찮아요. JPG, PNG, WEBP, GIF 사진이 보여요.
