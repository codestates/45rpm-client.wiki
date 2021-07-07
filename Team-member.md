<details>

<summary>오우영</summary> 

<br></br>

> ## "꺼지지 않는 열정으로 이겨냅니다"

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

### **[For Team]**

- 좋은 팀원들을 만나 4주간 즐겁게 코딩했습니다

</details>

<details>

<summary>이성재</summary> 

<br></br>

> ## "포기하지 않고 나아갑니다."

### **[FRONT-END]**

- 브라우저 Head Part
    - Favicon Logo 제작 후 적용.
- Loading Page
    - Loading Page 대략적인 Layout 및 Loading이라는 글자를 delay를 줘서 한 글자씩 display될 수 있도록 구현.
    - Main Page로 들어가기 전, Loading Page와 Main Page간 시간 차 로직 구현.
- Main Page (Landing Page)
    - 화살표 버튼 클릭 시, 라우팅 없이 다른 컨텐츠를 보여주는 기능 구현. (DOM을 직접적으로 적용)
    - 화살표 버튼 클릭할 때, Cd case가 회전하면서 다음 Cd case를 display해주는 기능 구현 (인터렉션).
    - LP PNG파일을 filtering 시켜서 색 적용.
    - 메인 페이지내 내용 변화될 경우, 배경이미지의 사이즈와 gif 사이즈로 인한 white screen생기는 문제 ==> 화면이 넘어갈 때 transition기능을 사용하여 white screen없이 조금 더 부드럽게 넘어가도록 함.
    - 각 페이지 별 기능을 대략적으로 보여주는 gif 삽입 (재윤님 gif 제공).
    - Footer 구현 및 각 팀원 이름 클릭 시, 개별 github로 이동.
    - Scss / Sass를 통한 3단계의 responsive web 구현.
    - 전반적인 Background image : 팀원들과 회의 후 삽입.
- Custom Page
    - Responsive Web 구현.
    - 전반적인 Layout 및 styling
    - React-Tabs를 활용한 5개의 category를 가진 tab 구현.
    - React-color를 활용한 컬러박스 기능 구현. (컬러 박스내 색이 변경될 때마다 Png 파일로 된 LP색도 변경되도록 구현.)
    - Album Cover, Center Cover, Title이 개별적인 component에서 각각 적용될 수 있도록 구현.
    - CSS로 만들었던 LP를 PNG 파일 filtering을 통해 PNG LP 파일에서도 색을 적용시킬 수 있도록 구현.
    - 제일 작은 size의 창에서 song list box에 hover시 translate기능 적용.
- Sharing Page
    - 전반적인 Layout 및 styling
    - Grid를 활용한 3 step으로 한 줄에 보여지는 LP 갯수를 다르게 구현.
    - 3단계의 Responsive web 구현.
    - 공유 페이지 LP에도 Png 파일을 filtering한 LP를 적용.
    - LP에 hover시 360도 회전 및 오른쪽으로 이동 구현.
- My Page
    - 전반적인 Layout
    - Responsive Web 구현.
    - 일정 시간이 지나면 Slide형식으로 자동으로 넘어갈 수 있도록 기능 구현. (화살표 클릭 시, 수동으로 슬라이드 화면 전환.)
    - React-Redux를 통한 Album 상세 정보를 표시해주는 모달 구현.
- Inquiry Page
    - 전반적인 Layout (테이블 사용)
    - 초기 Responsive Web
    - 문의 사항 모달 내, Ckeditor활용한 editor 구현.
    - 문의 사항 모달 내, react hook을 활용한 Select기능 구현.
    - 문의 목록 Create, Read, Delete 기능 구현.
    - 문의 사용자 정보 얻어오는 axios 기능 구현. -react-router-dom을 이용한 상세 페이지 라우팅 기능 구현.

### **[For Team]**

- 팀원들 덕분에 4주간의 프로젝트가 수월하게 끝날 수 있었습니다. 

</details>

<details>

<summary>박종혁</summary> 

<br></br>

> ## "어떻게든 다 할 수 있습니다."

### [BACK-END]

- **MongoDB및 mongoose 기반 개발 환경 세팅**
    - 서버-mongoose-mongoDB 연결 설정 세팅
    - mongoose 스키마, 모델 작성
- **Express 서버/라우팅 구성**
    - 서버 mvc 구조 구성
    - 전반적인 엔드포인트 기능 구현(CRUD)
    - 라우팅 엔드 포인트 내 로직 효율화
        - 회원가입시 중복 가입이 되지 않도록 하는 로직 구현
        - 회원정보 수정시 기존 유저의 고유 값이 겹치지 않도록 하는 로직 구현
        - 요청에 빈값 존재시 기존 값을 유지할 수 있도록 하는 로직 구현
        - 공유된 LP 및 문의 목록 최신순으로 정렬될 수 있도록 수정
    - 라우팅 과정중 발생하는 에러를 통합 처리할 수 있도록 구현
        - 미들웨어 내 에러시 응답분기 및 try catch 문법으로 통일하여 모든 요청에 대해 pending이 걸리지 않도록 구현
- **인증 로직 구성**
    - 인증 미들웨어 제작
    - JWT 토큰 ,bcrypt 분기 로직 구현
- **구글 API 소셜 로그인 구현**

### [FRONT-END]

- **랜딩 페이지**
    - 랜딩페이지와 커스텀 페이지, 공유페이지의 LP 회전 애니메이션 3단계 반응형 적용시 깨지지 않도록 조정
    - 구글 소셜 로그인 구현
    - Redux 상태관리 통한 토큰 처리 과정 개선
        - redux 상태관리시 비동기 처리에 의한 dipatch 실행 순서 차이로 발생한 오류 수정
- **커스텀 페이지**
    - 커스텀 페이지 내 입력한 정보값을 세션 스토리지를 이용해 옵션 탭 이동간에도 값이 저장될 수 있도록 구현
- **주문 페이지**
    - 주문 페이지 내 반응형 적용시 발생한 에러 수정

### [배포]

- **AWS와 mongoDB Atlas를 이용한 배포**
- **클라이언트**
    - AWS S3 서비스를 통한 http 방식의 클라이언트 생성
    - Cloud Front, ACM을 이용하여 커스텀 도메인 https로 클라이언트 구성
    - Route53을 통해 지역과 관계없이 서비스에 접속할 수 있도록 구현
- **서버**
    - AWS의 EC2 인스턴스를 이용하여 서버를 안정적으로 구동할 수 있도록 구성
    - Elastic load balancer를 이용하여 서버의 안정성을 향상시키고 클라이언트와 https통신을 할 수 있도록 구성
    - Route53을 통해 지역과 관계없이 서비스에 접속할 수 있도록 구현
- **데이터베이스**
    - mongoDB atlas를 이용해 cloud mongoDB 저장소 구성

### **[For Team]**

- 좋은 팀원들을 만나 4주동안 즐겁게 프로젝트를 진행하였습니다
- 쉽지않은 부분들도 많았지만 팀원들 덕분에 잘 마무리 지을 수 있었습니다
- 지금까지 수고한 팀원 모두 정말 감사합니다!

</details>

<details>

<summary>이재윤</summary> 

<br></br>

> ## "잠은 죽어서 자는겁니다"

### **[BACK-END]**

- Express 기반 개발 환경 세팅
    - 전반적인 엔드포인트 기능 구현 (CRUD)
- 서버 라우팅 설정
    - 태스크 진행 중 conflict 발생 방지를 위한 코드 세분화
    - 서버 MVC 구조 세팅
- 인증 관련
    - JWT 토큰 인증 미들웨어 구현
    - Bcrypt 활용한 PW 암호화 구현
- MongoDB Users, Custom, Question 스키마 & 모델 생성
- Multer
    - 클라이언트에서 보내는 이미지 데이터 저장
    - 클라이언트에 이미지 정적 파일 제공
- 카카오 API 소셜 로그인 구현

### **[FRONT-END]**

- 세션 스토리지 이용한 로그인 유지 구현
- 카카오 소셜 로그인 구현
- Redux
    - 소셜 로그인 관련 전역 상태 설정
- 로딩 페이지
    - CSS 이용한 로딩 애니메이션 구현
- 마이페이지
    - Multer 이용한 슬라이드 이미지 렌더링 구현
    - 공유 / 공유해제 기능 구현
    - 로컬 유저 / 카카오 / 구글 유저 구분한 데이터 처리
    - 반응형 UI 구현
- 커스텀 페이지
    - 모든 정보 작성되지 않을 시 / 송리스트 없이 추가 시도 시 Alert 모달 구현
    - 송리스트 곡 하나당 하나의 인풋 구현, 인풋 추가/제거 구현
    - 세션 스토리지 사용한 입력 현황 저장
    - 하단 라이브러리 CSS 수정
- 공유페이지
    - 공유된 커스텀 정보 기반 개별 커스텀 렌더링

### **[For Team]**

- 

</details>