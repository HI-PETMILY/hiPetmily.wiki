# 📌 member
### ☑️ 회원가입
- 비회원이 회원가입시 필요한 정보를 입력한다. 중복되는 부분과 가입시 필요한 필수적인 정보들을 인지한다.
- 필수적인 요소로는 이메일, 이름, 닉네임, 성별, 휴대전화번호, 패스워드가 있다.
- 부가적인 요소로는 주소가 있다.
- 약관[필수]를 체크하지 않으면 가입이 불가하다.

### 🖥️ Code
<details>
<summary>MemberController.java</summary>
<div markdown="1">

```java
/* 회원 가입 */
 @PostMapping("/regist")
    public String registMember(MemberDTO member, Integer postNo, String address, String address2,
                               RedirectAttributes rttr) throws MemberRegistException {

        member.setPostNo(postNo);
        member.setAddress(address);
        member.setAddress2(address2);
        member.setMemberPwd(passwordEncoder.encode(member.getPassword()));

        log.info("Request regist member : {}", member);

        memberService.registMember(member);

        Calendar calendar = Calendar.getInstance();
        Date currentDate = new Date(calendar.getTime().getTime());

        Timestamp currentTimestamp = new Timestamp(currentDate.getTime());

        member.setMemberStatDate(currentTimestamp);

        rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("member.regist"));
        rttr.addFlashAttribute("nickname", member.getNickName());
        return "redirect:/member/completedRegist";
    }

    /* 닉네임 중복 확인 */
    @PostMapping("/nickNameDupCheck")
    public ResponseEntity<String> checkDuplication(@RequestBody MemberDTO member) {

        log.info("Request Check nickName : {}", member.getNickName());

        String result = "사용 가능한 닉네임입니다.";

        if (memberService.selectMemberByNickName(member.getNickName())) {
            result = "중복 된 닉네임이 존재합니다.";
        }
        return ResponseEntity.ok(result);
    }


    /* 이메일 중복 확인 */
    @PostMapping("/idDupCheck")
    public ResponseEntity<String> checkDuplication2(@RequestBody MemberDTO member) {

        log.info("Request Check memberId : {}", member.getMemberId());

        String result = "사용 가능한 이메일입니다.";

        if (memberService.selectMemberByMemberId(member.getMemberId())) {
            result = "중복 된 이메일이 존재합니다.";
        }
        return ResponseEntity.ok(result);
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
- 회원의 정보를 수정할 수 있다.
- 닉네임, 주소, 패스워드를 변경할 수 있고 해당 페이지에서 회원탈퇴가 가능하다.

### 🖥️ Code
<details>
<summary>이미지</summary>
<div markdown="1">

```java

    /* 회원 정보 수정 */
    @PostMapping("/update")
    public String modifyMember(MemberDTO modifyMember, Integer postNo, String address, String address2,
                               @AuthenticationPrincipal MemberDTO loginMember, RedirectAttributes rttr
            , MultipartFile attachImage) throws MemberModifyException {

        modifyMember.setPostNo(postNo);
        modifyMember.setAddress(address);
        modifyMember.setAddress2(address2);
        modifyMember.setMemberNo(loginMember.getMemberNo());

        log.info("modifyMember request Member : {}", modifyMember);

        memberService.modifyMember(modifyMember);

        /* 로그인 시 저장 된 Authentication 객체를 변경 된 정보로 교체한다. 아래 메소드 참조 */
        SecurityContextHolder.getContext().setAuthentication(createNewAuthentication(loginMember.getMemberId()));

        rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("member.modify"));

        return "redirect:/member/mypage";


 /* 패스워드 변경하기 */
    @PostMapping("/updatePassword")
    public String modifyPassword(MemberDTO modifyPassword,
                                 @AuthenticationPrincipal MemberDTO loginMember, RedirectAttributes rttr,
                                 String updatePassword1,
                                 String updatePassword2) throws MemberPasswordUpdateException {

        if (updatePassword1.equals(updatePassword2)) {
            String hashedPassword = passwordEncoder.encode(updatePassword1);
            modifyPassword.setMemberId(loginMember.getMemberId());
            modifyPassword.setMemberPwd(hashedPassword);
            modifyPassword.setMemberNo(loginMember.getMemberNo());

            memberService.modifyPassword(modifyPassword);

            SecurityContextHolder.getContext().setAuthentication(
                    createNewAuthentication(modifyPassword.getMemberId()));

            rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("member.modify.success"));

        } else {
            rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("member.modify.password.error"));
        }

        return "redirect:/";
    }


    /* 회원 탈퇴 */
    @GetMapping("/delete")
    public String deleteMember(@AuthenticationPrincipal MemberDTO member, RedirectAttributes rttr) throws MemberRemoveException {

        log.info("login member : {}", member); //

        memberService.removeMember(member);

        SecurityContextHolder.clearContext();

        rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("member.delete"));

        return "redirect:/";
    }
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

### ☑️ 마이페이지
- 회원의 활동을 마이페이지에서 확인하고 등록할 수 있다.
- 헤더 바를 통해 펫시터 권한이 있는 경우 펫시터 마이페이지로 이동할 수 있다.

### 🖥️ Code
<details>
<summary>이미지</summary>
<div markdown="1">

```java
@GetMapping("/mypage")
    public String headerMemberMypage(@AuthenticationPrincipal MemberDTO member, Model model) {

        model.addAttribute("member", member.getMemberId());

        PetDTO petProfile = memberService.viewFirstPetProfile(member);


        model.addAttribute("petProfile", petProfile);

        log.info("role :{}" , member);

        return "member/mypage";
    }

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
