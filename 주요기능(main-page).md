# 📌 Main
### ☑️ 각종 화면 이동
- 각종 버튼을 통해 페이지 이동

### 🖥️ Code
<details>
<summary>MainController.java</summary>
<div markdown="1">

```java
    
    @PostMapping("/")
    public String redirectMain(){
        return "redirect:/";
    }


    /* Header 부분 page 이동 */
    // 공지사항
    @GetMapping("/board/notice")
    public String headerNotice() {
        return "board/notice";
    }

    // 펫시터 찾기
    @GetMapping("/petSitter/search")
    public String headerPetsitterSearch( Model model) {

       return "petSitter/searchPage";
    }

    // 펫시터 지원
    @GetMapping("/petSitterNew/regist")
    public String headerPetsitterJoin() {
        return "petSitterNew/petSitterRegist";
    }

    // 고객센터
    @GetMapping("/board/info")
    public String headerInfo() {
        return "board/info";
    }

    // 회원가입
    @GetMapping("/member/join")
    public String headerMemberJoin() {
        return "member/join";
    }


    // 로그아웃
    @GetMapping("/member/logout")
    public String headerMemberLogout() {
        return "member/logout";
    }

    // 관리자
    @GetMapping("/admin/main")
    public String headerAdminMain() {
        return "admin/main";
    }


    /* footer 부분 page 이동 */
    // 이용약관
    @GetMapping("/board/terms")
    public String footerTerms() {
        return "board/terms";
    }

    // 개인정보처리방침
    @GetMapping("/board/policy")
    public String footerPolicy() {
        return "board/policy";
    }

    // 안전보상프로그램
    @GetMapping("/board/safe")
    public String footerSafe() {
        return "board/safe";
    }
```

</div>
</details>
<details>
<summary>mainPage.js</summary>
<div markdown="1">

```js
    
// 컨테이너 펫시터 찾기 버튼
if(document.getElementById("detail_button_search")) {

    const $detail_button_search = document.getElementById("detail_button_search");

    $detail_button_search.addEventListener("click", (event) => {

        location.href = "/petSitter/searchPage";
    });
}

// 컨테이너 펫시터 지원 버튼(로그인 전)
if(document.getElementById("detail_button_apply1")) {

    const $detail_button_apply = document.getElementById("detail_button_apply1");

    $detail_button_apply.addEventListener("click", (event) => {

        alert("비회원은 회원가입부터 해주세요.\n회원일 경우 로그인하고 다시 눌러주세요.");

        location.href = "/member/mainRegist";
    });
}

// 컨테이너 펫시터 지원 버튼(로그인상태)
if(document.getElementById("detail_button_apply2")) {

    const $detail_button_apply = document.getElementById("detail_button_apply2");

    $detail_button_apply.addEventListener("click", (event) => {

        location.href = "/petSitterNew/regist";
    });
}

// 컨테이너 이용 프로세스 버튼
if(document.getElementById("detail_button_terms")) {

    const $detail_button_terms = document.getElementById("detail_button_terms");

    $detail_button_terms.addEventListener("click", (event) => {

        location.href = "/board/usingprocess";        // 추후 연결
    });
}


// 후기 더보기 버튼
if(document.getElementById("review_detail_button")) {

    const $review_detail_button = document.getElementById("review_detail_button");

    $review_detail_button.addEventListener("click", (event) => {

        location.href = "/";        // 추후 연결
    });
}
  
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![main헤더](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/e9708722-dbfa-4afc-a1f8-52f2df213aae)

![main중간](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/75afed01-04bb-4150-ab0c-f800429456f2)

![main푸터](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/c1600c93-dbfe-46b0-ae83-b9cf91225151)

</div>
</details>

***

### ☑️ 배너 슬라이드
- 3가지 배너 사진이 5초마다 슬라이드됨
- 중앙 하단 버튼과 좌우 버튼 클릭시 해당 이미지로 변경

### 🖥️ Code
<details>
<summary>mainPage.html</summary>
<div markdown="1">

```html

<div class="slide slide_wrap">
        <div class="slide_banner banner1">
            <img src="/static_Image/common/main/banner1.png" alt="메인배너1">
        </div>
        <div class="slide_banner banner2">
            <img src="/static_Image/common/main/banner2.png" alt="메인배너2">
        </div>
        <div class="slide_banner banner3">
            <img src="/static_Image/common/main/banner3.png" alt="메인배너3">
        </div>
        <div class="slide_prev_button slide_button"><</div>
        <div class="slide_next_button slide_button">></div>
        <ul class="slide_pagination"></ul>
    </div>
</div>

```

</div>
</details>
<details>
<summary>mainPage.js</summary>
<div markdown="1">

```js

// 슬라이드 전체 크기(width)
const $slide = document.querySelector(".slide");
let slideWidth = $slide.clientWidth;

// 좌우 버튼
const $prevBtn = document.querySelector(".slide_prev_button");
const $nextBtn = document.querySelector(".slide_next_button");

// 슬라이드 전체 선택
let slideBanners = document.querySelectorAll(".slide_banner");

// 슬라이드 개수
const maxSlide = slideBanners.length;

// 현재 슬라이드
let currSlide = 1;

// pagination 생성
const $pagination = document.querySelector(".slide_pagination");

for (let i = 0; i < maxSlide; i++) {

    if (i === 0) {
        $pagination.innerHTML += `<li class="active">•</li>`;
    } else {
        $pagination.innerHTML += `<li>•</li>`;
    }
}

// 생성된 pagination 리스트
const paginationItems = document.querySelectorAll(".slide_pagination > li");

// 무한 슬라이드를 위해 start, end 슬라이드 복제
const startSlide = slideBanners[ 0 ];
const endSlide = slideBanners[ slideBanners.length - 1 ];
const startElem = document.createElement("div");
const endElem = document.createElement("div");

// 생성된 div에 css 복제
startSlide.classList.forEach((c) => startElem.classList.add( c ));
startElem.innerHTML = startSlide.innerHTML;
endSlide.classList.forEach((c) => endElem.classList.add( c ));
endElem.innerHTML = endSlide.innerHTML;

// 각 복제한 엘리먼트 추가
slideBanners[ 0 ].before( endElem );
slideBanners[ slideBanners.length - 1 ].after( startElem );

// 슬라이드 전체 선택
slideBanners = document.querySelectorAll(".slide_banner");

// 1903 + 1 = 1904
let offset = slideWidth + currSlide;
slideBanners.forEach((banner) => {
    banner.setAttribute("style", `left: ${-offset}px`);
});

function nextMove() {

    currSlide++;
    // 마지막 슬라이드까지만
    if ( currSlide <= maxSlide ) {

        // 슬라이드를 이동시키기 위한 offset 계산
        const offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        slideBanners.forEach((banner) => {
            banner.setAttribute("style", `left: ${-offset}px`);
        });

        // 슬라이드 이동 시 현재 활성화된 pagination 변경
        paginationItems.forEach((page) => page.classList.remove("active"));
        paginationItems[ currSlide - 1 ].classList.add("active");

    } else {
        // 무한 슬라이드(마지막 슬라이드시 다시 처음)
        currSlide = 0;

        let offset = slideWidth * currSlide;

        slideBanners.forEach((banner) => {
            banner.setAttribute("style", `transition: ${0}s; left: ${-offset}px`);
        });

        currSlide++;

        offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        setTimeout(() => {
            slideBanners.forEach((banner) => {
                banner.setAttribute("style", `transition: ${0.15}s; left: ${-offset}px`);
            });
        }, 0);

        // 슬라이드 이동 시 현재 활성화된 pagination 변경
        paginationItems.forEach((page) => page.classList.remove("active"));
        paginationItems[ currSlide - 1 ].classList.add("active");
    }
}

function prevMove() {

    currSlide--;

    // 1번째 슬라이드 이하로 넘어가지 않게 하기 위해서
    if (currSlide > 0) {

        // 슬라이드를 이동시키기 위한 offset 계산
        const offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        slideBanners.forEach((banner) => {
            banner.setAttribute("style", `left: ${-offset}px`);
        });

        // 슬라이드 이동 시 현재 활성화된 pagination 변경
        paginationItems.forEach((page) => page.classList.remove("active"));
        paginationItems[ currSlide - 1 ].classList.add("active");

    } else {

        // 무한 슬라이드
        currSlide = maxSlide + 1;
        let offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        slideBanners.forEach((banner) => {
            banner.setAttribute("style", `transition: ${0}s; left: ${-offset}px`);
        });

        currSlide--;

        offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        setTimeout(() => {
            slideBanners.forEach((banner) => {
                banner.setAttribute("style", `transition: ${0.15}s; left: ${-offset}px`);
            });
        }, 0);

        // 슬라이드 이동 시 현재 활성화된 pagination 변경
        paginationItems.forEach((page) => page.classList.remove("active"));
        paginationItems[ currSlide - 1 ].classList.add("active");

    }
}

// 좌우 버튼 이벤트
$nextBtn.addEventListener("click", () => {
    nextMove();
});
$prevBtn.addEventListener("click", () => {
    prevMove();
});

// 브라우저 화면이 조정될 때 마다 slideWidth를 변경
window.addEventListener("resize", () => {
    slideWidth = $slide.clientWidth;
});

// 각 pagination 클릭 시 해당 슬라이드로 이동
for (let i = 0; i < maxSlide; i++) {

    // 각 클릭 이벤트 추가
    paginationItems[ i ].addEventListener("click", () => {

        // currSlide는 시작 위치가 1이기 때문에 + 1
        currSlide = i + 1;

        const offset = slideWidth * currSlide;

        // 각 슬라이드 아이템의 left에 offset 적용
        slideBanners.forEach((banner) => {
            banner.setAttribute("style", `left: ${-offset}px`);
        });

        // 슬라이드 이동 시 현재 활성화된 pagination 변경
        paginationItems.forEach((page) => page.classList.remove("active"));
        paginationItems[ currSlide - 1 ].classList.add("active");

    });

}

// 슬라이드 배너 인터벌
let loopInterval = setInterval(() => {
    nextMove();
}, 5000);

```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image 48](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/144ee2f4-9b24-40c6-8dfb-dbdd7bd93af2)

</div>
</details>

***

### ☑️ 세션에 따라 Header 버튼 변경
- 메인페이지에서는 black버전 사용, 나머지 페이지는 white버전 사용
- 관리자, 펫시터, 일반회원 각 로그인에 따라 보여지는 버튼 변경

### 🖥️ Code
<details>
<summary>header_black.html, header_white.html</summary>
<div markdown="1">

```html

<div class="header_right">
        <ul>

            <th:block sec:authorize="isAnonymous()">
            <li id="headerJoin" class="headerJoin">
                <div class="header_right_img">
                    <img src="/static_Image/common/main/add_user_wh.png" id="headerJoinImg" alt="회원가입" >
                </div>
            </li>
            <li id="headerLogin" class="headerLogin">
                <div class="header_right_img">
                    <img src="/static_Image/common/main/login_wh.png" id="headerLoginImg" alt="로그인">
                </div>
            </li>
            </th:block>

            <th:block sec:authorize="isAuthenticated()">
            <!-- 마이페이지 로그인시 보여지는 버튼 default : hide -->
            <li id="headerMypage" class="headerMypage">
                <div class="header_right_img">
                    <img src="/static_Image/common/main/mypage_wh.png" id="headerMypageImg" alt="마이페이지">
                </div>
            </li>

            <!-- 로그아웃 로그인시 보여지는 버튼 default : hide -->
            <li id="headerLogout" class="headerLogout">
                <div class="header_right_img">
                    <img src="/static_Image/common/main/logout_wh.png" id="headerLogoutImg" alt="로그아웃">
                </div>
            </li>
            </th:block>

            <!-- 로그인해서 관리자만 보여지는 버튼 -->
            <li id="headerAdmin" class="headerAdmin" th:if="${#authorization.expression('hasRole(''ROLE_ADMIN'')')}">
                <div class="header_right_img">
                    <a href="admin/main-member">
                        <img src="/static_Image/common/main/admin_wh.png" id="headerAdminImg" alt="관리자">
                    </a>
                </div>
            </li>
        </ul>
    </div>

```

</div>
</details>

<details>
<summary>headerFooter.js</summary>
<div markdown="1">

```js

// 회원가입 버튼
    if(document.getElementById("headerJoin")) {

        const $headerJoin = document.getElementById("headerJoin");
        const $headerJoinImg = document.getElementById("headerJoinImg");

        $headerJoin.addEventListener("click", (event) => {

            location.href = "/member/mainRegist";
        });

        $headerJoin.addEventListener("mouseover", (event) => {

            $headerJoinImg.setAttribute("src","/static_Image/common/main/add_user_bu.png");

            $headerJoinImg.style.width = "62px";
            $headerJoinImg.style.height = "50px";
            $headerJoin.style.transform = "scale(1.07)";
            $headerJoin.style.zIndex = "1";
            $headerJoin.style.transition = "all 0.1s";

        });

        $headerJoin.addEventListener("mouseleave", (event) => {

            if( classList.contains("white") ) {
                $headerJoinImg.setAttribute("src","/static_Image/common/main/add_user_bl.png");
            } else {
                $headerJoinImg.setAttribute("src","/static_Image/common/main/add_user_wh.png");
            }

            $headerJoinImg.style.width = "62px";
            $headerJoinImg.style.height = "52px";
            $headerJoin.style.transform = "scale(1)";
            $headerJoin.style.zIndex = "0";
            $headerJoin.style.transition = "all 0.1s";

        });

    }

    // 로그인 버튼
    if(document.getElementById("headerLogin")) {

        const $headerLogin = document.getElementById("headerLogin");
        const $headerLoginImg = document.getElementById("headerLoginImg");

        $headerLogin.addEventListener("click", (event) => {

            location.href = "/member/login";
        });

        $headerLogin.addEventListener("mouseover", (event) => {

            $headerLoginImg.setAttribute("src","/static_Image/common/main/login_bu.png");

            $headerLoginImg.style.width = "62px";
            $headerLoginImg.style.height = "50px";
            $headerLogin.style.transform = "scale(1.07)";
            $headerLogin.style.zIndex = "1";
            $headerLogin.style.transition = "all 0.1s";

        });

        $headerLogin.addEventListener("mouseleave", (event) => {

            if( classList.contains("white") ) {
                $headerLoginImg.setAttribute("src","/static_Image/common/main/login_bl.png");
            } else {
                $headerLoginImg.setAttribute("src","/static_Image/common/main/login_wh.png");
            }

            $headerLoginImg.style.width = "62px";
            $headerLoginImg.style.height = "50px";
            $headerLogin.style.transform = "scale(1)";
            $headerLogin.style.zIndex = "0";
            $headerLogin.style.transition = "all 0.1s";
        });

    }

    // 마이페이지 버튼
    if(document.getElementById("headerMypage")) {

        const $headerMypage = document.getElementById("headerMypage");
        const $headerMypageImg = document.getElementById("headerMypageImg");

        $headerMypage.addEventListener("click", (event) => {

            location.href = "/member/mypage";
        });

        $headerMypage.addEventListener("mouseover", (event) => {

            $headerMypageImg.setAttribute("src","/static_Image/common/main/mypage_bu.png");

            $headerMypageImg.style.width = "62px";
            $headerMypageImg.style.height = "50px";
            $headerMypage.style.transform = "scale(1.07)";
            $headerMypage.style.zIndex = "1";
            $headerMypage.style.transition = "all 0.1s";

        });

        $headerMypage.addEventListener("mouseleave", (event) => {

            if( classList.contains("white") ) {
                $headerMypageImg.setAttribute("src","/static_Image/common/main/mypage_bl.png");
            } else {
                $headerMypageImg.setAttribute("src","/static_Image/common/main/mypage_wh.png");
            }

            $headerMypageImg.style.width = "62px";
            $headerMypageImg.style.height = "50px";
            $headerMypage.style.transform = "scale(1)";
            $headerMypage.style.zIndex = "0";
            $headerMypage.style.transition = "all 0.1s";
        });

    }

    // 로그아웃 버튼
    if(document.getElementById("headerLogout")) {

        const $headerLogout = document.getElementById("headerLogout");
        const $headerLogoutImg = document.getElementById("headerLogoutImg");

        $headerLogout.addEventListener("click", (event) => {

            location.href = "/member/logout";
        });

        $headerLogout.addEventListener("mouseover", (event) => {

            $headerLogoutImg.setAttribute("src","/static_Image/common/main/logout_bu.png");

            $headerLogoutImg.style.width = "62px";
            $headerLogoutImg.style.height = "50px";
            $headerLogout.style.transform = "scale(1.07)";
            $headerLogout.style.zIndex = "1";
            $headerLogout.style.transition = "all 0.1s";

        });

        $headerLogout.addEventListener("mouseleave", (event) => {

            if( classList.contains("white") ) {
                $headerLogoutImg.setAttribute("src","/static_Image/common/main/logout_bl.png");
            } else {
                $headerLogoutImg.setAttribute("src","/static_Image/common/main/logout_wh.png");
            }

            $headerLogoutImg.style.width = "62px";
            $headerLogoutImg.style.height = "50px";
            $headerLogout.style.transform = "scale(1)";
            $headerLogout.style.zIndex = "0";
            $headerLogout.style.transition = "all 0.1s";
        });

    }

    // 관리자 버튼
    if(document.getElementById("headerAdmin")) {

        const $headerAdmin = document.getElementById("headerAdmin");
        const $headerAdminImg = document.getElementById("headerAdminImg");

        $headerAdmin.addEventListener("click", (event) => {

            location.href = "/";    // 추후 연결
        });

        $headerAdmin.addEventListener("mouseover", (event) => {

            $headerAdminImg.setAttribute("src","/static_Image/common/main/admin_bu.png");
            $headerAdminImg.style.width = "62px";
            $headerAdminImg.style.height = "50px";
            $headerAdmin.style.transform = "scale(1.07)";
            $headerAdmin.style.zIndex = "1";
            $headerAdmin.style.transition = "all 0.1s";
        });

        $headerAdmin.addEventListener("mouseleave", (event) => {

            if( classList.contains("white") ) {
                $headerAdminImg.setAttribute("src","/static_Image/common/main/admin_bl.png");
            } else {
                $headerAdminImg.setAttribute("src","/static_Image/common/main/admin_wh.png");
            }

            $headerAdminImg.style.width = "62px";
            $headerAdminImg.style.height = "50px";
            $headerAdmin.style.transform = "scale(1)";
            $headerAdmin.style.zIndex = "0";
            $headerAdmin.style.transition = "all 0.1s";
        });

    }

```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">


![main 헤더버튼1](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/d5c6db02-ab24-41ae-a49f-926ee2a625f3)

![main 헤더버튼2](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/220dc577-1ffa-4478-b957-487785c00024)

![main 헤더버튼3](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/f1065853-d2d2-41a3-848c-47b1411f08b6)

![main 헤더버튼4](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/7ad6131f-62de-4a0c-bf2d-ea04d4045506)

![main 헤더버튼5](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/67b05cc3-a980-4747-9aab-a335917c9d15)

![main 헤더버튼6](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/af93318b-40f9-4146-bf76-bffe15d269e6)


</div>
</details>

***

### ☑️ 최신 리뷰 3개 조회
- 사용완료 회원이 작성한 최신 리뷰 3가지 조회

### 🖥️ Code
<details>
<summary>mainPage.html</summary>
<div markdown="1">

```html

<div class="container_item_review">

                <th:block th:if="${ !reviewList.isEmpty() }">
                    <div class="review_item" th:each="index : ${ #numbers.sequence(0, 2) }">
                        <div class="review_item_img">
                            <img th:src="'/static_Image/common/main/mainReview' + ${index} +'.jpg'" alt="반려견사진1">
                        </div>
                        <div class="review_item_title">
                            <div class="review_item_name"><span th:text="${ reviewList.get(index).getMember().getNickName()} + ' '"></span>님</div>
                            <div class="review_star_img">
                                <img th:each="index : ${ #numbers.sequence(1, reviewList.get(index).revScore) }" src="/static_Image/petSitter/star_1.png" alt="후기별">
                            </div>
                        </div>
                        <p class="review_item_content" th:text="${ reviewList.get(index).getRevContent() }"></p>
                        <div class="review_item_btnDiv">
                            <div class="review_all_btn">
                                <a th:href="'/petSitterNew/petSitterProfile?petMemberNo=' + ${ reviewList.get(index).getPetMemberNo()} + '#reviewPoint'">자세히 보기 ></a>
                            </div>
                        </div>
                    </div>
                </th:block>

            </div>


```

</div>
</details>

<details>
<summary>MainController.java</summary>
<div markdown="1">

```java

@GetMapping(value = {"/", "/main"})
    public String defaultLocation(Model model) {

        // mainpage review
        List<SitterReviewDTO> reviewList = mainService.selectAllReviews();

        log.info("-- reviewList : {}", reviewList);

        model.addAttribute("reviewList", reviewList );

        return "/main/mainPage";
    }


```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![main리뷰](https://github.com/HI-PETMILY/hiPetmily/assets/23203621/2614fea8-b44f-4a4c-a9d8-bb7fa550b098)

</div>
</details>
