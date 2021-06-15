<details>
<summary>Front End</summary>
<div markdown="1">  
### **[FRONT-END]**

- 클라이언트 개발 환경 구축
    - 컴포넌트 분리와 리덕스 환경 구축
    - palette를 통한 색상 관리
    - prettier 설정, env.development로 URI 관리
- Sidebar 구현
- User
    - 회원관리 기능 구현 (CRUD 및 API, 최적화)
    - 회원가입, 회원정보 수정시 유효성 검사
    - 회원가입, 로그인, 정보수정 키보드 입력에 따른 UX 구현
    - 정보수정 시 input에 기존 데이터 유지
- Modal
    - Modal 레이아웃, 기능 구현
    - Alert Modal - comment를 props로 전달받아 형태가 변경되도록 구현
    - 로그인, 회원가입, 정보수정 Modal 구현
    - 특정 조건에 따라 알림 메시지 Alert Modal로 구현
- Redux
    - Custom, Modal, Auth, User, Question 액션, 리듀서 관리
    - Custom, Modal, Auth, User, Question API 요청 관리
- 마이페이지
    - 내 정보 레이아웃, 디자인, 회원정보 유지되도록 구현
- 주문페이지
    - 반응형 UI, 디자인 구현
    - 마이 페이지에서 데이터 받아 price 설정 후 주문 시 Basket에 결제 내역으로 계산되도록 구현
    - Base 도형을 통한 결제 상태 UI 구현
- 문의페이지
    - 반응형 UI, 디자인 구현
    - 관리자 답변 유무에 따른 답변 상태 변경
    - 유저와 관리자를 구분하여 input 입력 조건이 다르도록 설정
    - 문의 내역에 Text로 출력되는 HTML 태그를 브라우저에 적용되도록 설정 (XSS 공격에 취약한 문제점 고려)
    - 관리자일때 한번 답변을 달았던 글을 수정시 그 이후 요청은 update axios를 보내도록 설정
- 커스텀페이지
    - Songlist input 키보드 입력에 따른 UX 기능 구현
</div>
</details>