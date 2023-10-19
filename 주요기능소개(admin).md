# 📌 management
### ☑️ 가입회원조회
- 가입해서 DB에 회원의 넘버가 생기면 권한 테이블과 조인되어 페이지에 자동으로 조회됨

### 🖥️ Code
<details>
<summary>AdminController .java</summary>
<div markdown="1">

```java
  @Slf4j
@Controller
@RequestMapping("/admin")
public class AdminController {
    private final MemberService1 memberService1;

    public MemberController1(MemberService1 memberService1) {this.memberService1 = memberService1;}

    @GetMapping("/main-member")
    public String getMemberList(Model model){

         List<MemberDTO> memberList = memberService1.selectMemberList();
         log.info("memberList : {} ", memberList);

         model.addAttribute("memberList", memberList);

//        System.out.println(memberService1.selectMemberList());

        return "admin/member/main-member";
    }
}
```

</div>
</details>
<details>
<summary>AdminService.java</summary>
<div markdown="1">

```java
  @Slf4j
@Service
@Transactional
public class AdminService{

    private final MembersMapper membersMapper;

    public MemberService1(MembersMapper membersMapper) {this.membersMapper = membersMapper;}

    public List<MemberDTO> selectMemberList() {

        log.info("memberList : {} " , membersMapper.selectMemberList());

//        System.out.println(membersMapper.selectMemberList());

        return membersMapper.selectMemberList();

    }
}
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
<select id="selectMemberList" resultMap="generalMemberResultMap">
        <!-- 회원 데이터를 검색하는 쿼리 -->
        SELECT
        A.MEMBER_NO
        , A.MEMBER_ID
        , A.MEMBER_NAME
        , B.AUTHORITY_CODE
        , A.MEMBER_STAT
        , A.REGIST_DATE
        FROM MEMBER
        JOIN TBL_ROLE B ON (A.MEMBER_NO = B.MEMBER_NO)
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">
이미지
</div>
</details>

***

### ☑️ 어쩌고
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

### ☑️ 어쩌고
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
