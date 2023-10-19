# 📌 member
### ☑️ 회원가입
- 로그인 시 뭘 사용해서 무슨방식으로 DB에 저장된 ID와 PWD가져와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용.
- ..
- ..

### 🖥️ Code
<details>
<summary>MemberController.java</summary>
<div markdown="1">

```java
    @Slf4j
    @Controller
    @RequestMapping("/member")
    public class MemberController {

    private final MemberService memberService;
    private final AuthenticationService authenticationService;
    private final MessageSourceAccessor messageSourceAccessor;
    private final PasswordEncoder passwordEncoder;

    @Value("${image.image-dir}")
    private String IMAGE_DIR;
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
