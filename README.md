# 메시지 액션 줄바꿈 v1.0.0

SillyTavern 메시지에서 `…`를 눌러 펼치는 액션 버튼이 메시지 너비에 맞춰 여러 줄로 표시됩니다. 두 줄로 부족하면 세 줄 이상으로 늘어납니다.

- 펼친 액션 영역은 캐릭터 이름 아래에서 메시지 너비를 사용합니다.
- 기본 버튼과 같은 영역에 추가되는 다른 확장의 버튼에 자동 적용됩니다.
- 모바일 터치 환경에서는 기본 아이콘 버튼의 최소 영역을 32px로 확보합니다.
- 실리 기본의 액션 항상 펼치기 설정도 지원합니다.
- 버튼 순서, 원래 클릭 동작, 조건별 숨김은 그대로 유지합니다.
- CSS 전용 확장입니다. API 호출, 채팅 변경, 타이머, 메시지 감시 작업이 없습니다.

## 설치

실리태번의 **확장 → 확장 설치**에서 아래 주소를 입력하고 설치한 뒤 화면을 새로고침하세요.

```text
https://github.com/foreverharibo-boop/message-actions-wrap
```

업데이트는 실리태번 확장 관리에서 진행하면 됩니다. 이전에 이 확장의 CSS를 커스텀 CSS에 붙여 넣었다면 중복 적용을 피하도록 해당 부분을 제거하세요.

### 수동 설치

압축을 풀고 `message-actions-wrap` 폴더를 SillyTavern 설치 폴더의 `public/scripts/extensions/third-party/` 안에 넣은 뒤 실리 화면을 새로고침하세요.

최종 파일 위치:

```text
SillyTavern/public/scripts/extensions/third-party/message-actions-wrap/manifest.json
SillyTavern/public/scripts/extensions/third-party/message-actions-wrap/style.css
```

확장 목록에 **메시지 액션 줄바꿈**이 나타납니다. 별도 설정은 없습니다. 이 ZIP은 저장소 URL이 아니므로 실리의 URL 입력 방식 설치창에 넣는 파일이 아닙니다.

### 파일 설치 없이 같은 효과를 적용하려면

`style.css` 내용을 실리의 사용자 설정 → 커스텀 CSS 맨 아래에 붙여 넣어도 됩니다. 확장과 CSS 중 한 방식만 사용하세요.

## 되돌리기

확장 관리에서 비활성화 후 새로고침하거나 설치한 `message-actions-wrap` 폴더만 제거한 후 새로고침하세요. 커스텀 CSS로 적용했다면 추가한 부분만 지우면 됩니다.

## 범위와 제한

이 확장은 공간 부족으로 잘리는 액션 영역의 배치를 수정합니다. 비활성화된 기능, 실리가 조건에 따라 숨기는 버튼, 로드에 실패하여 생성되지 않은 버튼까지 강제로 표시하지는 않습니다. 메시지 편집 중이나 생성 중에 실리가 숨기는 메뉴도 유지합니다.

공식 메시지 액션 구조를 기준으로 제작했습니다. 사용자 테마나 다른 확장이 메뉴를 다른 위치로 옮기거나 `display: none !important`로 숨기는 경우에는 별도 확인이 필요합니다. 최신 Chrome/Android System WebView 등 `:has()`를 지원하는 브라우저를 사용하세요.

## 참고한 공식 소스

- https://github.com/SillyTavern/SillyTavern/blob/release/public/style.css
- https://github.com/SillyTavern/SillyTavern/blob/release/public/index.html
- https://github.com/SillyTavern/SillyTavern/blob/release/public/script.js
- https://github.com/SillyTavern/SillyTavern/blob/release/public/css/toggle-dependent.css

검증 범위와 결과는 함께 제공된 `QA.md`에 기록합니다. 사용자 기기에 설치된 실리와 개인 테마에서 직접 확인한 결과는 아닙니다.
