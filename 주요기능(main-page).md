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
<summary>MemberController.java</summary>
<div markdown="1">
이미지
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

```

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

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

이미지 넣으세요

</div>
</details>

***

### ☑️ .....
- 설명

### 🖥️ Code
<details>
<summary>이미지</summary>
<div markdown="1">

```



```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

이미지 넣으세요

</div>
</details>
