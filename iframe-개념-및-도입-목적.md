iframe : HTML 표준 태그 제공

목적 : 각 독립된 상태관리 라이브러리 환경을 구축하기 위해 사용

별도의 브라우저 컨텍스트(독립 탭처럼)가 만들어져서, 그 안에서 HTML/CSS/JS가 독립적으로 존재

-> 각 서로 다른 라이브러리 환경의 iframe 을 부모 react 에게 메시지를 전달하여 대시보드로 시각화 하여 한눈에 성능 파악


## 자식 (iframe)이 부모에게 보내기
자식(iframe 내부)은 window.parent라는 특별한 키워드로 부모 창을 가리킬 수 있다.

API: window.parent.postMessage(message, targetOrigin);

## 부모 (대시보드)가 메시지 받기
부모(대시보드 페이지)는 자식들이 보낸 메시지를 받기 위해 "이벤트 리스너"를 등록해 둡다.

API: window.addEventListener('message', (event) => { ... });

## 자료

https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe

https://developer.mozilla.org/ko/docs/Web/API/Window/postMessage

https://developer.mozilla.org/ko/docs/Web/API/Window/message_event



