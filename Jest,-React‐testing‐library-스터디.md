# 📜 Study Info

- 스터디 시작일: 2023.06.12 (월)
- 스터디 종료일: 2023.07.03 (월)
- 스터디 목표: 6.25일 이후 리팩토링시 테스트 코드 접목
- 스터디 장소 : 슬랙
- 스터디 시간:  매주 월요일 회의 이후

# 📝 강의

[[【한글자막】 Jest 및 테스팅 라이브러리로 React 테스트하기](https://www.udemy.com/course/jest-testing-library/)](https://www.udemy.com/course/jest-testing-library/)

# 🗓 스터디 토론내용

- 챕터별 어려웠던 부분, 중요한 부분들을 얘기해 보아요
- 어디에 테스트를 적용하면 좋을까요?
- 호스트: 격주로 진행(이지윤, 박진아)

# 🤝 We Promised

- 미수강 1챕터당 천원 벌금 💵
    - 벌금내역
        
        지윤 
        
        - 6/19 섹션 2 미수강
        - 6/27 섹션 5 미수강
        
        진아 
        
        - 6/27 섹션 3 미수강
        - 6/27 섹션 5 절반 수강

# 💀 Blog

- 진돌
    
    https://dev-hamster.tistory.com/
    
- 지윤
    
    https://1yoouoo.tistory.com/

# 📝 스터디 기록

### Section1-2

- 개요 & 무엇을 테스트 하면 좋을까
    
    **Section 1: 소개**
    
    - 인상깊은 부분:
        - 테스팅과 접근성
            - 테스팅을 도입하면 자연스레 html 접근성을 높일 수 있음
            - 적절한 role을 부여하면 빠른 테스트에도 좋다
        - jest 테스트 실행 시점
            - 마지막 커밋 이후 변경 사항만 테스트
                - 효율적일거 같음!
        - TDD 장점:
            - 선 설계, 후 코딩:
                - 설계 후 코딩을 하면 완고하게
                - 설계 수정시간의 단축
                - 좋은 코드를 위한 방법
                - TDD 싸이클: 레드-그린 테스트
                    - 일부러 실패를 발생시키고
                    - 테스트 성공을 위해 코드 작성, 리팩토링
                    - 단점: 오래 걸림
                    - 장점: 이후 리팩토링시 빠름, 혹시 모를 미연의 오류를 검출 할 수 있음
                - 이후 리팩토링시 빠름, 혹시 모를 미연의 오류를 검출 할 수 있음
            - 문서화:
                - 테스트 문서의 대체 가능
                - 코드 주석 대신 테스트 코드에 주석 상세
            - 객체 지향적인 코드 개발:
                - 개발 시 기능별로 모듈화가 이루어진다. → 의존성과 종속성이 낮아진 모듈
                - 유닛테스트: 단일 함수에 해당하는 케이스 테스트
                    - ui 컴포넌트의 함수 / ui 컴포넌트 → 함수 개별테스트만 진행되므로 의존성이 낮아짐
    - 어려웠던 부분:
        - 가상돔은 브라우저 환경이랑 관련이 없나?
            - RTL screen 객체로 렌더링 감지
            - 가상돔
            - 브라우저 환경에 의존적인 코드는 가능한가? → mocking
                - 로그인 페이지 middleware인 경우
                    - nextRequest, mock 함수로 testing
        - role을 다 알아야하나
            - 경험치가 쌓이면 해결 가능
    
    **Section 2: 간단한 앱: Color Button**
    
    - 인상깊은 부분:
        - 기능 테스트와 유닛 테스트는 상호 배타적이지 않음
            - 기능 테스트: 사용자의 동작에 따른 최종 결과. 내부 기능 x. 마지막 결과, RTL, ui 테스트
            - 유닛 테스트: 메소드 하나만 테스트
        - 유닛 테스트가 기능 테스트를 보완
            - ui 컴포넌트의 함수 / ui 컴포넌트 → 함수 개별테스트만 진행되므로 의존성이 낮아짐
    - 어려웠던 부분:
        - 유닛테스트는 어디에 적용하면 좋을까
            - 유닛 테스트 권장
                - 함수:
                    - 여러 컴포넌트에서 사용하는 함수 → 로직을 중앙에 두자
                    - 복잡한 로직 → 컴포넌트에서 분리하자
                - 기능 테스트로 테스트하기엔 로직이 너무 복잡한 경우
                - 엣지 케이스가 많아 테스트하기 어려운 경우
            - 프로젝트 어디에서 적용하면 좋지?
                - 이미지 프로필 변경: 로직이 복잡함. 유닛 테스트로 가능할까? 감x
                - url 검증: 유닛 테스트에 적합; 컴포넌트에서 분리한 로직, 엣지케이스가 존재
                - 기능테스트가 더 중요하지 않나?:
                    - state에 의존할 경우 유닛 테스트는 깨질 것임
                    - “쏙쏙 들어오는 함수형 프로그래밍”
                        - 데이터, 계산, 액션
                            - 액션: state에 의존하는 함수
                            - 계산: 순수함수
                    - 유닛테스트로 이득을 볼 수 있는건 순수함수
        - global css
            
            ```jsx
            // App.js
            <button
            		// style={{ backgroundColor: disabled ? 'gray' : buttonColor }}
                onClick={() => setButtonColor(newButtonColor)}
                disabled={disabled}
            />
            
            // App.css
            button:disabled {
              background-color: gray;
            }
            ```
            
            - css transformer
                - 라이브러리 설치
                - jest config 설정
            - styled component
                - 라이브러리 설치
            - 번외 컴포넌트) [https://jestjs.io/docs/tutorial-react#:~:text=a snapshot file%3A-,Link.test.js,-import renderer from](https://jestjs.io/docs/tutorial-react#:~:text=a%20snapshot%20file%3A-,Link.test.js,-import%20renderer%20from)
    
    **어디에 테스트 코드를 적용하면 좋을까?, 무엇을 테스트 해야하나? 근본적인 질문**
    
    - ui 컴포넌트도 테스트 해야한다?
        - 회원가입 컴포넌트, submit:
            - ui 컴포넌트에 함수가 2개 있는경우 (inputChange, handleSubmit) →
            - ui 컴포넌트도 테스트 해야한다?
    - 기능이 위주인 컴포넌트
        - 기능 테스트만 위주
        - 그러므로 ui 컴포넌트는 테스트 안해도 댐
    - ui 컴포넌트 테스트:
        - 화면상에 인풋창에 사용자가 입력한 값이 잘 들어가 있는지, 모달창이 잘 뜨는지
        - jest 테스트가 가능한가?
        - QA에서 css가 미흡한 부분 → 사람의 자원이 들어가야 할 것 같습니다
    
    [[[Testing] 1. 프론트엔드, 무엇을 테스트 할 것인가](https://jbee.io/react/testing-1-react-testing/)](https://jbee.io/react/testing-1-react-testing/)
    
    - 동작에 집중하자
        - 이벤트 중심으로 테스트 하자

### Section 3-5

- 테스트 도입 방향과 보이지 않는 요소 그리고 모킹
    
    ### Section 3: 테스팅 라이브러리가 포함된 ESLint와 Prettier
    
    - eslint가 어떻게 테스트 라이브러리에 도움이 되는가
        - getByRole, 단언문 toBe~~ 적합한 단언문 eslint
    
    ### Section 4: 온디맨드 선데이 아이스크림: Form 복습과 팝오버
    
    본격적으로 테스트 적용
    
    - fireEvent, userEvent
        - fireEvent: DOM event dispatch
        - userEvent: 실제 사용자 상호작용: hover, mouse over
        
        <aside>
        💡 We recommend invoking `[userEvent.setup()](https://testing-library.com/docs/user-event/setup)`
        rtl의 철학에 적합한 객체
        https://testing-library.com/docs/user-event/intro/
        
        </aside>
        
    - setup, 유저 객체를 생성해서 테스트
    - userEvent, 비동기로 동작함
    - `render`
        - 안보이는데 렌더링: `opacity: 0` , `visibility: hidden`
        - 진짜 없는 경우 → userEvent를 활용함,  `display: none`  `:hover`
    - 컴포넌트 유닛테스트 파일 구조
        - `summaryFrom/test/summaryForm.test.jsx` 테스트 파일 네이밍
        - 테스트 도입후 파일 구조를 어떻게 잡아햐 할지 배웠습니다
    
    **테스트 프로젝트 도입 방향** 
    
    - 테스트는 테스트를 코드화, 자동화를 위한 도구임
    - 핵심 로직은 테스트 코드를 도입하고 그 외는 라이트하게 도입하자
    - 테스트 우선순위 정해서 해보자
        - 링크 추가하기
        - 프로필
    
    ### Section 5: Mock Service Worker(MSW)로 서버 응답 시뮬레이션
    
    - MSW 사용 이유 https://www.daleseo.com/mock-service-worker/
        1. 백엔드 API, 프론트 UI 개발이 동시에 진행
            - 실제로 모킹을 했는데 좋긴 좋았음 근데 세팅하기가 번거로움
            - 프론트의 셍신상!!!!
        2. 테스트 실행시 네트워크 호출대신 안정적인 api 서버 구축
            - cors, 해결할 수 없는 에러
    - Mock대신 Jest 모킹하면 되지 않나요?
        
        `axios` 모킹에 MSW를 사용하는 이유는 여러 가지입니다.
        
        1. 이 앱의 경우 동시에 두 가지를 요청(옵션 페이지에서 스쿱과 토핑)하는데, 모킹 반환값으로는 이를 관리하기 어려울 뿐만 아니라 불안정합니다. 페이지를 다시 정렬하면 모의 화면에서 반환값의 순서가 잘못되어 테스트가 실패할 수도 있습니다.
        → 지윤) axios로 모킹을 하게된다면 비동기적으로 처리하기 때문에 반환값의 순서가 뒤죽박죽이 될 수 있는점에서 테스트가 실패할 수도 있다고 하는 거 같아요.
        
        2. 요청의 POST 데이터 등에 따라 값을 반환하고 싶을 수 있습니다. MSW라면 핸들러 함수로 가능합니다.
        3. MSW는 쿠키, 이진 응답(예: 이미지) 등 요청의 정교한 측면을 처리할 수 있습니다.
        4. 서버 요청 시 사용할 메소드를 바꿀 수 있고, MSW는 어떤 메소드를 사용하든 작동합니다.
            
            ![스크린샷 2023-06-27 오후 1.59.27.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32488875-6b36-495f-8438-4e70614def69/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-06-27_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_1.59.27.png)
            
    - msw 설정 번거롭네여^^…
        - Create handlers
        - Create test server
        - Make sure test server listens during all tests
            - `setUpTests.js`
    - NEXT/api 로 mock 서버 대체
        - ‘진짜’ api 목적이 달라서 실제 배포에서는 후처리 해야 할텐데 후처리에 대한 효율성?
    - api get 태스트
        - 서버는 비동기이므로 `await` 테스트를 진행
        - ssr 적용된 페이지는 동기처리로 봐도 될까?
            - ssr 브라우저는 이미 DOM이 완성되었으므로 동기처리로 예상됨

### Section 5

- Mock Service Worker(MSW)로 서버 응답 시뮬레이션
    - Mock대신 Jest 모킹하면 되지 않나요?
        
        `axios` 모킹에 MSW를 사용하는 이유는 여러 가지입니다.
        
        1. 이 앱의 경우 동시에 두 가지를 요청(옵션 페이지에서 스쿱과 토핑)하는데, 모킹 반환값으로는 이를 관리하기 어려울 뿐만 아니라 불안정합니다. 페이지를 다시 정렬하면 모의 화면에서 반환값의 순서가 잘못되어 테스트가 실패할 수도 있습니다.
        2. 요청의 POST 데이터 등에 따라 값을 반환하고 싶을 수 있습니다. MSW라면 핸들러 함수로 가능합니다.
        3. MSW는 쿠키, 이진 응답(예: 이미지) 등 요청의 정교한 측면을 처리할 수 있습니다.
        4. 서버 요청 시 사용할 메소드를 바꿀 수 있고, MSW는 어떤 메소드를 사용하든 작동합니다.
    - 비동기 처리는 테스트에서도 중요하구나 라고 느낌
    - 비동기가 여러개일때
        - `waitFor`
        - 실제 적용해야 파악
    - jest 디버깅
        - 특정 테스트 파일 필터링
        - 테스트 파일 내에서 한 테스트만 실행
            - skip, only
        - 마지막 커밋 이후 여러 테스트가 발생한 경우 유용할 것 같음
    - before, after
        - 컴포넌트 렌더 시점에 테스트 가능
        - 코드 이해에 대해 비효율적인 의견도 존재
    - 목 서버 오버라이딩
        - 오버라이딩: 메소드의 동작만을 재정의하는 것이므로, 메소드의 선언부는 기존 메소드와 완전히 같아야 합니다.
        - 에러 발생
        
        ```jsx
        // server
        rest.get('http://localhost:3030/scoops', (req, res, ctx) => {
            return res(
              ctx.json([
                {
                  name: 'Chocolate',
                  imagePath: '/images/choclate.png',
                },
                {
                  name: 'Vanilla',
                  imagePath: '/images/vanilla.png',
                },
              ])
            );
          }),
        
        // OrderEntry.test.jsx
        server.resetHandlers(
          rest.get('http://localhost:3030/scoops', (req, res, ctx) => 
        		res(ctx.status(500))),
          rest.get('http://localhost:3030/toppings', (req, res, ctx) => 
        		res(ctx.status(500))),
        )
        ```
        
    - mock sever.js 에서 API리소스를 다 정의해야하는지 vs 해당 test 파일에서만 목 서버 만들어도 되는지 궁금
        - 조사 필요
        
        ```jsx
        import { rest } from 'msw';
        
        export const handlers = [
          rest.get('http://localhost:3030/scoops', (req, res, ctx) => {
            return res(
              ctx.json([
                {
                  name: 'Chocolate',
                  imagePath: '/images/choclate.png',
                },
                {
                  name: 'Vanilla',
                  imagePath: '/images/vanilla.png',
                },
              ])
            );
          }),
        
          rest.get('http://localhost:3030/toppings', (req, res, ctx) => {
            return res(
              ctx.json([
                { name: 'Cherries', imagePath: '/images/cherries.png' },
                { name: 'M&Mx', imagePath: '/images/m-and-ms.png' },
                { name: 'Hot fudge', imagePath: '/images/hot-fudge.png' },
              ])
            );
          }),
        ];
        ```
        
    - 네트워크 에러
        - UI수준에서(`alertBanner`가 렌더링 됐는지 유무) 판단하는게 아쉬움

### Section 6

- (Provider)에 래핑된 컴포넌트 테스트하기
    
    ## 전역 상태를 포함한 테스트
    
    상태 관리 라이브러리 `redux`, `react-query`
    
    `_App.tsx` `Provider` 
    
    ### [[wrapper](https://1yoouoo.tistory.com/33)](https://1yoouoo.tistory.com/33)
    
    커스텀 후 `render` export 
    
    ```jsx
    // test-utils/testing-library-utils.jsx
    import { render } from '@testing-library/react';
    import { OrderDetailsProvider } from '../contexts/OrderDetails';
    
    const renderWithContext = (ui, options) => 
    	render(ui, { wrapper: OrderDetailsProvider, ...options });
    
    export * from '@testing-library/react';
    
    export { renderWithContext as render } // overriding
    ```
    
    ## [[race condition으로 인한 테스트 에러](https://1yoouoo.tistory.com/34)](https://1yoouoo.tistory.com/34)
    
    ```html
    Warning: An update to Options inside a test wat not wrapped in act(...).
    Warning: Can't perform a React state update on an unmounted component.
    ```
    
    - 대부분 원인은 테스트가 언마운트 된 후 테스트가 수행
    - 비동기 상태가 업데이트 되기 전에 테스트가 종료됨
    
    `act` : unmount될 때까지 테스트
    
    불필요한 act를 사용하면서 의도치 않은 동작
    
    [[testing-library/react의 act는 언제 써야할까](https://flyingsquirrel.medium.com/testing-library-react%EC%9D%98-act%EB%8A%94-%EC%96%B8%EC%A0%9C-%EC%8D%A8%EC%95%BC%ED%95%A0%EA%B9%8C-c6036a8cd4b3)](https://flyingsquirrel.medium.com/testing-library-react의-act는-언제-써야할까-c6036a8cd4b3)
    
    ### race condition이 발생하는 이유
    
    ```jsx
    useEffect(() => {
        axios
          .get(`http://localhost:3030/${optionType}`)
          .then((response) => setItems(response.data))
          .catch((error) => {
            if (error.name !== "CanceledError") {
              setError(true);
            }
          });
      }, [optionType]);
    ```
    
    ![스크린샷 2023-07-18 오전 1.02.42.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7152e233-8eb5-411c-9af7-744ee32bdd79/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-18_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.02.42.png)
    
    1. 테스트 코드 컴포넌트가 렌더링
    2. 컴포넌트에서 네트워크 패치가 발생
    3. 테스트 함수가 실행
    4. 컴포넌트가 언마운트
    5. 비동기 동작 완료되어서 네트워크 call 발생
    
    경합조건: 언마운트 컴포넌트, 네트워크 호출로 에러 발생
    
    ### 해결하기
    
    - 컴포넌트가 언마운트될 때 클린업 추가
    - 테스트에서 명시적으로 컴포넌트를 언마운트
    
    클린업 O && 명시적 언마운트 x // 실패 
    
    ```jsx
    // 컴포넌트가 언마운트될 때 클린업 추가
    useEffect(()=>{
    	const controller = new AbortContoller();
    	axios
    		.get(``, { signal: controller.signal } )
    		.then()
    		.catch();
    		
    		// abort axios call on component unmout
    		return () => {
    			controller.abort();			
    		}
    }, [optionType])
    
    // 테스트에서 명시적으로 컴포넌트를 언마운트
    // test.jsx
    const { unmount } = render(<OrderEntry />);
    unmount();
    ```
    
    ## 행동 주도 테스트
    
    - [[https://appmaster.io/ko/blog/haengdong-jungsim-gaebal-bdd#:~:text=만들](https://appmaster.io/ko/blog/haengdong-jungsim-gaebal-bdd#:~:text=%EB%A7%8C%EB%93%A4) 수 있습니다.-,효과적인 BDD 시나리오 작성,-BDD 시나리오는 소프트웨어](https://appmaster.io/ko/blog/haengdong-jungsim-gaebal-bdd#:~:text=%EB%A7%8C%EB%93%A4%20%EC%88%98%20%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4.-,%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8%20BDD%20%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4%20%EC%9E%91%EC%84%B1,-BDD%20%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4%EB%8A%94%20%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4)
    - 사용자 행동에 집중: 사용자의 관점에서 행동을 설명하는 데 집중합니다. 이것은 사용자 중심의 관점을 유지하는 데 도움이 될 뿐만 아니라 **시나리오**가 사용자에게 가장 중요한 결과에 초점을 맞추도록 합니다
    - 현실적 유지: 시나리오를 **실제 사용 사례**에 기반하고 가상 상황을 피하십시오. 현실적인 시나리오는 이해하기 쉽고 팀이 진정한 사용자 가치를 제공하는 기능에 집중할 수 있도록 합니다.
    - 구현 세부 정보 피하기: BDD 시나리오는 구현 세부 정보보다는 동작을 강조해야 합니다. '방법' 대신 '무엇'에 집중하면 기본 구현이 변경되더라도 시나리오의 관련성을 유지할 수 있습니다.
    
    ## msw 컨벤션
    
    [[A Comprehensive Guide to Mock Service Worker (MSW) | blog {callstack}](https://www.callstack.com/blog/guide-to-mock-service-worker-msw)](https://www.callstack.com/blog/guide-to-mock-service-worker-msw)
    
    <aside>
    💡 mock sever.js 에서 API리소스를 다 정의해야하는지 vs 해당 test 파일에서만 목 서버 만들어도 되는지 궁금
    
    </aside>
    
    ### 디렉토리 구성
    
    feature마다 `handler` 생성
    
    ```jsx
    __tests__
    └───tools
    │   │   commonMswHandlers.js
    │   └───server.js 
    │
    └───featureA
    │   │   FeatureA.js
    |   |
    │   └───msw
    │       └───mswHandlers.js
    │   
    └───featureB
    │   │   FeatureB.js
    |   |
    │   └───msw
    │       └───mswHandlers.js
    ```
    
    ```jsx
    // __tests__/FeatureA.test.js
    import { setupServer } from "msw/node";
    import { FeatureAWithAPICall } from "../FancyComponentWithAPICall";
    
    const server = setupServer(
      rest.get("https://fancy-app.com/getSomeData", (req, res, ctx) => {
        return res(ctx.json({ data: "return this string" }));
      })
    );
    
    describe("<FeatureAWithAPICall />", () => {
      beforeAll(() => server.listen());
      afterAll(() => server.close());
      test("displays data from backend", async () => {
        // Render components, perform requests, receive mocked responses.
      });
    });
    ```
    
    ## 코멘트
    
    테스트 이점: 코드의 개선점 발견 
    
    - 의존성이 높은 redux 코드 발견
    - svg, 현재 svg 이용시 테스트를 할 수 없음