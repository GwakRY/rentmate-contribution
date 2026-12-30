# RentMate Contribution

개인 간 중고 물품 대여 서비스에서 **물품 등록, 실시간 채팅, 거래와 후기 처리**를 맡았습니다. React와 TypeScript로 화면을 만들고 Firestore에 거래 기록을, Firebase Storage에 사진을 저장했습니다.

2025.03–2025.06 · 종합설계 3인 팀 · 개인 기여 코드 발췌

[기능 시연](https://gwakry.github.io/#rentmate) · [개인 기여 상세](docs/contribution.md) · [데이터 흐름](docs/architecture.md) · [프로토타입 구현 범위](docs/scope-and-security.md)

<p align="center">
  <img src="./docs/images/rentmate-item-detail.png" alt="물품 상세 화면" width="48%">
  <img src="./docs/images/rentmate-realtime-chat.png" alt="물품별 실시간 채팅" width="48%">
</p>

[메인 화면](docs/images/rentmate-home.png) · [물품 목록](docs/images/rentmate-item-list.png)

## 사진 등록과 프로필 조회의 실패 처리를 다르게 한 이유

**물품 사진은 모두 준비된 뒤에 연결했습니다.** [물품 문서](src/services/firestoreItemService.ts#L250-L278)를 먼저 만들어 저장 경로에 쓸 ID를 얻습니다. 파일 크기와 형식을 검사하고 [업로드와 URL 조회](src/services/firebaseStorageService.ts#L6-L42)를 병렬로 실행합니다. `Promise.all`이 성공해야 사진 목록을 한 번에 갱신합니다. 도중에 실패하면 처음 만든 문서와 업로드에 성공한 파일은 남을 수 있습니다.

**프로필은 일부 조회가 실패해도 나머지 목록을 표시했습니다.** [물품·후기·구매 내역](src/pages/Profile.tsx#L115-L197)은 서로 독립적이어서 `Promise.allSettled`로 결과를 나눠 처리했습니다. 각 요청에서 오류가 나면 빈 배열을 반환하기 때문에 화면에서는 조회 실패와 내역이 없는 경우를 구별하기 어렵습니다.

## 거래와 후기

- [구매 처리](src/services/firestorePurchaseService.ts#L78-L114)는 물품의 대여 가능 여부를 확인하고 구매 문서를 `completed`로 저장한 뒤 물품을 대여 불가로 변경합니다. 이 상태는 프로토타입의 거래 기록이며 실제 결제 승인과 정산은 포함하지 않습니다.
- [일반 구매 후기](src/services/firestorePurchaseService.ts#L267-L291)는 물품 ID와 구매자 ID가 일치하는 완료 건이 있어야 작성할 수 있습니다. [기존 후기 조회](src/services/firestorePurchaseService.ts#L174-L189)로 [작성 버튼](src/pages/Profile.tsx#L483-L500)을 제어하지만 [저장 함수](src/services/firestoreReviewService.ts#L40-L98)에서는 중복 작성을 별도로 검사하지 않습니다.

**거래 상태가 어긋날 수 있는 경우**

조회와 두 번의 쓰기를 하나의 트랜잭션으로 묶지 않았습니다. 두 요청이 모두 대여 가능한 상태를 읽으면 같은 물품에 구매 기록이 두 건 생길 수 있습니다. 또한 구매 문서를 만든 뒤 물품 상태 변경만 실패하면 구매 기록이 있어도 물품은 대여 가능으로 남습니다.

## 채팅과 공개 범위

[채팅방](src/components/chat/ChatRoom.tsx#L28-L66)에서 `onSnapshot`으로 새 메시지를 받고 채팅방을 나갈 때 구독을 해제합니다. [대화방 목록](src/services/firestoreMessageService.ts#L103-L198)은 복합 인덱스 오류를 피하려고 조회 후 브라우저에서 최근 메시지 순으로 정렬했습니다.

이 저장소에는 공통 모듈 일부와 앱 진입점이 없어 전체 웹 앱을 단독 실행할 수 없습니다. 클라이언트에서 확인하는 로그인 상태와 소유자 정보만으로는 서버의 접근 권한을 보장할 수 없습니다.
