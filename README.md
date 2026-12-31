<!-- GitHub 프로필에서 포트폴리오와 각 프로젝트의 체험, 소스로 연결한다. -->
<!-- 동작 줄이기를 선택한 방문자에게는 기존 정지 배너를 보여 준다. -->
<a href="https://ryucho7.github.io/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./cafe.png">
    <img src="./cafe.gif" alt="Ryucho7 · Backend Developer — 별이 반짝이는 강변 카페와 고양이">
  </picture>
</a>

## 매장 주문과 결제를 개발하는 June입니다

2017년부터 Java와 Spring으로 매장 주문·결제 서비스와 프랜차이즈 관리 시스템을 개발하고 운영해 왔습니다. 외부 주문의 POS 연동, PG 승인·취소와 가맹점 매출 집계를 담당했습니다.

**[포트폴리오](https://ryucho7.github.io/)** · [기술 블로그](https://ryucho7.github.io/blog/) · [3D 카페](https://ryucho7.github.io/cafe-3d/) · [API와 코드](https://ryucho7.github.io/cafe-3d/?dev=1)

### 운영에서 배운 것들

- [결제는 승인됐는데 매장에는 왜 주문이 없을까?](https://ryucho7.github.io/blog/approval/) · 권한 만료와 주문 전달 시점을 대조한 과정
- [운영 DB 209개의 단말 설정 이관](https://ryucho7.github.io/blog/settings/) · 기존 설정을 어떤 단말에 남길지 정한 기준

### 대표 개인 프로젝트

**[OrderFlow](https://github.com/Ryucho7/orderflow)** · [주문 재전송 체험](https://ryucho7.github.io/orderflow/#order)<br>
모의 POS가 주문을 저장한 직후 응답을 잃어버린 상황을 재현했습니다. 같은 주문을 두 번 보내도 접수 기록은 한 건만 남는지 [테스트 코드](https://github.com/Ryucho7/orderflow/blob/main/src/test/java/io/github/ryucho7/orderflow/OrderFlowTest.java#L550-L562)로 확인할 수 있습니다.

- [TicketFlow](https://github.com/Ryucho7/ticketflow) · [좌석 선점](https://ryucho7.github.io/ticketflow/) 시 소유권과 만료 시각을 확인합니다.
- [PayFlow](https://github.com/Ryucho7/payflow) · 부분 환불 후 [가상 지갑](https://ryucho7.github.io/payflow/)의 잔액과 원장을 대조합니다.

[전체 실습과 학습 자료](https://github.com/Ryucho7/ryucho7.github.io#learning)
