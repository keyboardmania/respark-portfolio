# ReSpark — 완구 중고거래 프로젝트

**[keyboardmania](https://github.com/keyboardmania) · 5인 팀 · 회원 서비스 개발, 프로토타입 제작, 서비스 연동 리뷰**

판매자는 언제 계좌를 등록해야 할까? 이미 환불됐는데 화면에는 왜 승인 대기라고 나올까?  
거래를 시작할 때부터 결제 결과를 확인할 때까지 사용자가 만나는 문제를 세 가지 사례로 정리했습니다.

[프로젝트 요약 PDF](ReSpark.pdf)  /  [개인 프로토타입](https://github.com/keyboardmania/spark-market/tree/new)  /  [회원 서비스 구현](https://github.com/Spharos8th-SparkTeam/backend-user/pull/42)

## 제 기여를 보여 주는 세 가지 사례

| 분야 | 제가 한 일 | 확인할 수 있는 자료 |
|---|---|---|
| [QA](qa/README.md) | 주문 조회에 실패하면 재시도 상한에 도달하지 못하는 조건을 짚고, 환불 표시와 함께 수정 내용을 재검토했습니다. | [리뷰와 후속 승인](https://github.com/Spharos8th-SparkTeam/frontend-user/pull/186) · [테스트 설계 6건](qa/test-cases.md) |
| [AX](ax/README.md) | AI가 제시한 리뷰 후보를 사용자 영향과 담당 범위에 따라 나누고, 팀에서 결정할 사안을 정리했습니다. | [구매·배송 리뷰](https://github.com/Spharos8th-SparkTeam/backend-purchase-delivery/pull/48) · [재사용용 프롬프트](ax/review-prompt.md) |
| [서비스 기획](planning/README.md) | 거래 과정을 눌러 볼 수 있는 프로토타입을 만들고, 팀과 판매자의 주소 및 계좌 선택 시점을 정했습니다. | [팀의 화면 요구사항](https://github.com/Spharos8th-SparkTeam/frontend-user/issues/73) · [동료의 화면 구현](https://github.com/Spharos8th-SparkTeam/frontend-user/pull/125) |

## 담당 범위

- **직접 담당** — Cursor를 활용한 초기 프로토타입 제작, Spring Boot 회원 서비스 개발, Stripe Connect 판매자 등록과 계좌 요약 동기화, 주문·결제 연동 리뷰
- **팀과 공동 결정** — 판매 승인 절차와 필요한 입력 항목
- **동료 담당** — 최종 프론트엔드 화면, 구매·배송 및 결제 서비스 구현

원본 코드와 협업 이력은 팀 저장소에 있습니다. 사례별로 제가 작성한 리뷰와 동료가 반영한 변경을 구분했습니다. 테스트 설계와 프롬프트는 프로젝트 경험을 바탕으로 다시 작성한 자료입니다.
