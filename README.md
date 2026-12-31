<!-- GitHub 프로필에서 3D 카페와 각 프로젝트의 체험, 소스로 연결한다. -->
<!-- 동작 줄이기를 선택한 방문자에게는 기존 정지 배너를 보여 준다. -->
<a href="https://ryucho7.github.io/cafe-3d/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./cafe.png">
    <img src="./cafe.gif" alt="Ryucho7 · Backend Developer — 별이 반짝이는 강변 카페와 고양이">
  </picture>
</a>

## 커피 주문부터 정산까지

Java와 Spring Boot로 주문·결제 시스템을 만듭니다. 주문 재시도와 부분 환불을 재현해 중복 접수와 잔액 오류를 확인합니다.

**[3D 카페](https://ryucho7.github.io/cafe-3d/)** · [API와 코드](https://ryucho7.github.io/cafe-3d/?dev=1) · [기술 블로그](https://ryucho7.github.io/blog/)

### 직접 해볼 수 있는 실험

- **[OrderFlow](https://github.com/Ryucho7/orderflow)** · [주문 다시 보내기](https://ryucho7.github.io/orderflow/#order)<br>
  POS의 응답이 사라지면 커피가 두 잔 나올까요?
- **[TicketFlow](https://github.com/Ryucho7/ticketflow)** · [좌석 선점하기](https://ryucho7.github.io/ticketflow/)<br>
  두 사람이 동시에 한 좌석을 고르면 누가 예매할까요?
- **[PayFlow](https://github.com/Ryucho7/payflow)** · [가상 지갑 열기](https://ryucho7.github.io/payflow/)<br>
  부분 환불은 잔액과 원장에 어떻게 반영될까요?

`Java 21`  `Spring Boot`  `PostgreSQL`  `Redis`  `Kafka`  `Docker`
