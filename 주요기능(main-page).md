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

### 🎞️ View
<details>
<summary>MemberController.java</summary>
<div markdown="1">
이미지
</div>
</details>

***

### ☑️ MyPage(회원 정보 수정)
- 설명

### 🖥️ Code
<details>
<summary>이미지</summary>
<div markdown="1">

코드 내용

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

코드 내용

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

이미지 넣으세요

</div>
</details>
