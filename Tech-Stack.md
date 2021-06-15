![Tech-Stack-final](https://user-images.githubusercontent.com/76784946/122067740-cabaf680-ce2e-11eb-98b2-08633c1057ab.png)

    1. react-hooks/router-dom/color/tab
    react를 이용하여 component를 작성하고 이를 재활용할 수 있다 component 유지보수에 용이하다 custom hook을 이용한 상태관리를 할 수 있다 react-router-dom을 통해 페이 
    지 이동을 구현하였다 react-color를 통해 컬러박스를 만들고 LP커스터마이즈 페이지에서 LP색 변환 기능을 구현하였다 react-tab으로 LP커스터마이즈 페이지의 탭 기능을 구현하였다



    2. ckeditor
    문의 페이지에서 문의 작성시 글쓰기 폼을 만드는데 이용하였다



    3. redux/thunk/react-redux
    component간 props를 여러차례 전달하면서 유지보수가 힘들어지는 상황을 고려하여 redux를 사용해 state를 중앙관리화 하였다 thunk middleware는 객체가 아니라 함수를 반환하는 
    action생성자를 만들 수 있고, 특정 action을 몇초 후에 실행하거나, 현재 상태에 따라 action이 실행되지 않게 할 수 있는 비동기 처리가 가능하기 때문에 사용하였다



    4. sass/scss
    css에서 하지 못하는 부모-자식 div간 계층화를 명확하게 보여줄 수 있다 공통적으로 사용하는 css요소를 한번에 처리하는데 용이하다



    5. styled component
    sass나 css에서 사용하는 class name을 배제함으로써, 코드상의 component를 확인하기 간결하게 만들어준다 css 코드가 전역으로 중첩되지 않도록 만들어 주는 장점이 있다



    6. axios
    axios는 automatic json data transform이 가능하고, IE11과 같은 브라우저까지 지원할 수 있기 때문에 사용하였다 response timeout기능이 있기 때문에 통신상의 요청이 
    delay때 발생하는 에러에 대해서 대응할 수 있다