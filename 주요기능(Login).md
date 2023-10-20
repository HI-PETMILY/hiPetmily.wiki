# 📌 Login
### ☑️ 로그인
- 스프링 시큐리티 세션 방식을 사용하여 로그인 구현

### 🖥️ Code
<details>
<summary>MemberController.java</summary>
<div markdown="1">

```java
    @Controller
    @RequestMapping("/member")
    public class MemberController {

     @GetMapping("/login")
    public void loginPage() {}

     /* 로그인 실패 시 */
    @PostMapping("/loginfail")
    public String loginFailed(RedirectAttributes rttr) {
        rttr.addFlashAttribute("message", messageSourceAccessor.getMessage("error.login"));
        return "redirect:/member/login";
    }
```

</div>
</details>

<details>
<summary>AuthemticationService.java</summary>
<div markdown="1">

```java
    @Service
public class AuthenticationService implements UserDetailsService {

    private final MemberMapper memberMapper;

    public AuthenticationService(MemberMapper memberMapper) {
        this.memberMapper = memberMapper;
    }

    @Override
    public UserDetails loadUserByUsername(String memberId) throws UsernameNotFoundException {

       MemberDTO member = memberMapper.findMemberById(memberId);

       if(member == null) throw new UsernameNotFoundException("회원정보가 존재하지 않습니다.");

       return member;
    }

}
```

</div>
</details>

<details>
<summary>MemberMapper.java</summary>
<div markdown="1">

```java
   @Mapper
public interface MemberMapper {

    MemberDTO findMemberById(String memberId);
}
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">
![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549058/72173012-f711-40c0-ae8e-25a528c2fada)

</div>
</details>

***

### ☑️ ID찾기
- 가입 시 입력한 회원의 이름과 휴대폰 번호를 저장된 정보와 일치하는 회원의 아이디를 조회

### 🖥️ Code
<details>
<summary>MemberController.java</summary>
<div markdown="1">

```
 @PostMapping("/find_id")
    public String findId(@RequestParam("memberName") String memberName,
                         @RequestParam("phone") String phone,
                         Model model) {
        System.out.println("name: " + memberName + ", phone: " + phone);
        String result = memberService.findId(memberName, phone);
        if (result != null) {
            model.addAttribute("result", result);   // 검색 결과를 Model에 추가
            // model.addAttribute("showResult", true); // 결과를 보여주기 위한 플래그 추가
        } else {
            model.addAttribute("findIdError", "해당하는 사용자를 찾을 수 없습니다.");
        }
        return "/member/find_id_result";
    }
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549058/969a0196-62a4-4a1a-a605-73ed3d666bda)

</div>
</details>

***

### ☑️ 임시 비밀번호 발급
- 회원의 이름과 아이디(이메일)을 입력받아 정보와 일치하는 회원의 비밀번호를 임의로 생성된 임시 비밀번호로 업데이트 후 회원에게 화면으로 보여줌

### 🖥️ Code
<details>
<summary>MemberController.java</summary>
<div markdown="1">

```
     @PostMapping("/find_pwd")
    public String findPwdCheck(Model model, @RequestParam String memberName,
                               @RequestParam String memberId, MemberDTO dto) {

        try {
            dto.setMemberId(memberId);
            dto.setMemberName(memberName);
            int search = memberService.pwdCheck(dto);

            if (search == 0) {
                model.addAttribute("message", "입력 정보가 잘못되었습니다. 다시 입력해주세요.");
            }

            char[] charSet = new char[]{'0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'A', 'B', 'C', 'D', 'E', 'F',
                    'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'};

            String tempPwd = "";
            int idx = 0;
            for (int i = 0; i < 10; i++) {
                idx = (int) (charSet.length * Math.random());
                tempPwd += charSet[idx];
            }

            dto.setMemberPwd(tempPwd);
            memberService.pwdUpdate(dto);
            model.addAttribute("tempPwd", tempPwd);

        } catch (Exception e) {
            e.printStackTrace();
            model.addAttribute("message", "오류가 발생했습니다.");
        }
        return "member/find_pwd_result";
    }
```


</div>
</details>

<details>
<summary>MemberService.java</summary>
<div markdown="1">

```
    /* 비밀번호 찾기 */
    public int pwdCheck(MemberDTO dto) {
        return memberMapper.pwdCheck(dto);
    }

    /* 비밀번호 업데이트 */
    public void pwdUpdate(MemberDTO dto) {
        String newUpdatePwd = passwordEncoder.encode(dto.getPassword());
        dto.setMemberPwd(newUpdatePwd);
        memberMapper.pwdUpdate(dto);
    }
```


</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549058/9b718c93-46a3-4fe3-aac5-9057b260bdfc)

</div>
</details>
