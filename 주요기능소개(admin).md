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
@RequestMapping("/admin")  //순수 조회만 하는 코드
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

//(페이징과 조회, 검색도 같이 하는 코드)
@Slf4j
@Controller
@RequestMapping("/admin")
public class AdminController {
    private final AdminService adminService;
    public AdminController(AdminService adminService) {
        this.adminService = adminService;
    }

    //전체회원 조회
    @GetMapping("/main-member")
    public String getMemberList(@RequestParam(defaultValue = "1") int page,
                                @RequestParam(required = false) String searchCondition,
                                @RequestParam(required = false) String searchValue,
                                @RequestParam(required = false) String rating, // 여기서 "rating" 파라미터를 받음
                                Model model) {

        if (rating == null) {
            rating = "전체";
        }

        log.info("검색버튼 클릭 시 들어오는 체크박스 선택 값 : {}", rating);                      //등급 체크박스 값 넘어오는지 확인
// 서비스 클래스에서 총 회원 수와 페이징 처리된 회원 목록을 가져오기

        /////////////////////////////////////////////////////////////////////////////////////
        // 서비스로 라디오체크 값 넘김 (ex : [일반회원, 펫시터회원], [일반회원], [펫시터회원], null)
        Map<String, Object> memberListAndPaging = adminService.getMemberList(page, searchCondition, searchValue, rating);
        // 밑에 기존코드
        // Map<String, Object> memberListAndPaging = adminService.getMemberList(page, searchCondition, searchValue);
        /////////////////////////////////////////////////////////////////////////////////////

        List<MemberDTO> memberList = (List<MemberDTO>) memberListAndPaging.get("memberList");
        int totalCount = adminService.getTotalMemberCount(searchCondition, searchValue, rating);
//      int searchResultCount = memberList.size(); // 검색 결과의 일치하는 전체 회원 수

        model.addAttribute("totalCount", totalCount);
        model.addAttribute("memberList", memberList);
        model.addAttribute("paging", memberListAndPaging.get("paging"));

        return "admin/member/main-member";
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
public class AdminService{ //순수 조회만 하는 코드

    private final MembersMapper membersMapper;

    public MemberService1(MembersMapper membersMapper) {this.membersMapper = membersMapper;}

    public List<MemberDTO> selectMemberList() {

        log.info("memberList : {} " , membersMapper.selectMemberList());

//        System.out.println(membersMapper.selectMemberList());

        return membersMapper.selectMemberList();

    }
}

//(페이징과 검색, 조회를 같이하는 코드)
@Slf4j
@Service
@Transactional
public class AdminService {

    private final AdminMapper adminMapper;

    public AdminService(AdminMapper adminMapper) {
        this.adminMapper = adminMapper;
    }

    public Map<String, Object> getMemberList(int page, String searchCondition, String searchValue, String rating) {
        // 밑에 기존코드
        // public Map<String, Object> getMemberList(int page, String searchCondition, String searchValue) {


        /* 1. 전체 게시글 수 확인 (검색어가 있는 경우 포함) => 페이징 처리를 위해 */
        int totalCount = adminMapper.selectTotalCount(searchCondition, searchValue, rating);
        log.info("memberList totalCount : {}", totalCount);

        /* 2. 페이징 처리와 연관 된 값을 계산하여 SelectCriteria 타입의 객체에 담는다. */
        int limit = 20;         // 한 페이지에 보여줄 게시물의 수
        int buttonAmount = 5;   // 한 번에 보여질 페이징 버튼의 수
        SelectCriteria selectCriteria = PagenationAdmin.getSelectCriteria(page, totalCount, limit, buttonAmount, searchCondition, searchValue, rating);
        log.info("memberList selectCriteria : {}", selectCriteria);

        /* 3. 요청 페이지와 검색 기준에 맞는 게시글을 조회해온다. */
        List<MemberDTO> memberList = adminMapper.selectMemberList(selectCriteria);
        log.info("memberList : {}", memberList);

        Map<String, Object> memberListAndPaging = new HashMap<>();
        memberListAndPaging.put("paging", selectCriteria);
        memberListAndPaging.put("memberList", memberList);
        memberListAndPaging.put("rating", rating); // rating 파라미터를 전달

        return memberListAndPaging;
    }
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
<select id="selectMemberList" resultMap="generalMemberResultMap">
        <!-- 회원 데이터를 검색하는 쿼리 (페이징과 검색을 뺸 순수 조회 코드)-->
        SELECT
        A.MEMBER_NO
        , A.MEMBER_ID
        , A.MEMBER_NAME
        , B.AUTHORITY_CODE
        , A.MEMBER_STAT
        , A.REGIST_DATE
        FROM MEMBER
        JOIN TBL_ROLE B ON (A.MEMBER_NO = B.MEMBER_NO)
</select>

 <!--     회원 목록 조회 + 검색 연동 쿼리-->
    <select id="selectMemberList" resultMap="generalMemberResultMap">
        <!-- 회원 데이터를 검색하는 쿼리 -->
        SELECT
        A.MEMBER_NO
        , A.MEMBER_ID
        , A.MEMBER_NAME
        , B.AUTHORITY_CODE
        , A.MEMBER_STAT
        , A.REGIST_DATE
        FROM (
        <!-- 서브 쿼리: 페이징을 위한 ROWNUM 적용 -->
        SELECT
        ROWNUM RNUM
        , B.MEMBER_NO
        , B.MEMBER_ID
        , B.MEMBER_NAME
        , B.MEMBER_STAT
        , B.REGIST_DATE
        FROM (
        <!-- 회원 데이터를 가져오는 쿼리 -->
        SELECT
          C.MEMBER_NO
        , C.MEMBER_ID
        , C.MEMBER_NAME
        , C.MEMBER_STAT
        , C.REGIST_DATE
        FROM TBL_MEMBER C
        <!-- 동적으로 생성되는 WHERE 절 -->
        <where>
            <!-- 검색값이 숫자만 가능하고 검색 조건이 'memberNo'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberNo' and searchValue != null and searchValue != '' and searchValue.matches('[0-9]+')">
                AND C.MEMBER_NO = #{searchValue}
            </if>
            <!-- 검색값이 영어와 한글 형태만 가능하고 검색 조건이 'memberName'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberName' and searchValue != null and searchValue != '' and searchValue.matches('[a-zA-Z가-힣]+')">
                AND C.MEMBER_NAME LIKE '%' || #{searchValue} || '%'
            </if>
            <!-- 검색값이 비어 있지 않고 검색 조건이 'memberId'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberId' and searchValue != null and searchValue != ''">
                AND C.MEMBER_ID LIKE '%' || #{searchValue} || '%'
            </if>
        </where>
        ORDER BY C.MEMBER_NO DESC
        )B
        <![CDATA[
            WHERE ROWNUM <= #{ endRow }
        ]]>
        )A
        <!-- 최종 결과에 대한 조인 -->
        JOIN TBL_ROLE B ON (A.MEMBER_NO = B.MEMBER_NO)
        WHERE A.RNUM >= #{ startRow }
            <if test="rating == '일반회원'">
                AND B.AUTHORITY_CODE = 3
            </if>
            <if test="rating == '펫시터회원'">
                AND B.AUTHORITY_CODE = 2
            </if>
        ORDER BY 1 DESC
    </select>
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549516/67404361-a299-4319-be00-6528dfe57be7)

</div>
</details>

***

### ☑️ 회원 정보 수정
- 회원의 상세 정보에 가입 시, 생성되는 Session 정보를 토대로 회원 상세 정보를 가져옴
- 등급과 관리자가 주는 경고, 적릭금을 제외하고 나머지 기본 정보는 수정 불가능
- 테이블 두개를 조인해야 해서 update할때는 xml을 나눠 썼음

### 🖥️ Code
<details>
<summary>AdminService.java</summary>
<div markdown="1">

```java
/*회원수정===========*/
    @PostMapping("/popManagementResult")
    public String setPoP_managementResultPage(@RequestParam("no") int no,
                                              @RequestParam("memberType") int memberType,
                                              @RequestParam("stat") String stat,
                                              @RequestParam("point") int point,
                                              Model model) {

        adminService.setPoP_managementResultPage(no, memberType, stat, point);

        model.addAttribute("id", no);
        log.info("파라미터 잘 전달되냐? : {}, {}, {}, {}", no, memberType, stat, point);

        return "admin/member/popManagementResult";
    }
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
<!-- 멤버의 상세 정보를 ID로 가져오는 쿼리 -->
    <select id="selectPoP_MemberById" resultMap="generalMemberResultMap">
        SELECT
            C.MEMBER_ID,
            C.MEMBER_NO,
            C.MEMBER_PWD,
            C.MEMBER_NAME,
            C.NICKNAME,
            B.AUTHORITY_CODE,
            C.PHONE,
            C.GENDER,
            C.POST_NO,
            C.ADDRESS,
            C.ADDRESS2,
            C.POINT,
            C.MEMBER_STAT,
            C.MEMBER_STAT_DATE,
            C.REGIST_DATE,
            C.WARNING_COUNT
        FROM TBL_MEMBER C
        JOIN TBL_ROLE B ON (C.MEMBER_NO = B.MEMBER_NO)
        WHERE C.MEMBER_NO = #{id}
    </select>

<!--     회원 정보 수정(멤버 테이블)============-->
    <update id="setPoP_Member" parameterType="com.mypet.petmily.member.dto.MemberDTO">
        UPDATE TBL_MEMBER
        SET MEMBER_STAT = #{stat},
            POINT = #{point}
        WHERE MEMBER_NO = #{no}
    </update>

    <!--     회원 등급 수정 (롤 테이블 따로)===============-->
    <update id="setPoP_Authority" parameterType="com.mypet.petmily.member.dto.MemberRoleDTO">
        UPDATE TBL_ROLE
        SET AUTHORITY_CODE = #{memberType}
        WHERE MEMBER_NO = #{no}
    </update>
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549516/4cabaa97-8620-4b56-bc28-d7a32a498580)

</div>
</details>

***

### ☑️ 펫시터 신청 회원 조회
- 펫시터를 지원한 회원만 따로 모아서 볼수 있음
- 관리자가 따로 승인 해주지 않으면 대기 디폴트로 들어감

### 🖥️ Code
<details>
<summary>AdminController.java</summary>
<div markdown="1">

```java
//펫시터 신청관리 ===========(페이징과 검색, 조회를 같이하는 코드)
    @GetMapping("/management")
    public String getPetSitterList(@RequestParam(defaultValue = "1") int page,
                                   @RequestParam(required = false) String searchCondition,
                                   @RequestParam(required = false) String searchValue,
                                   @RequestParam(required = false) String apply, // 여기서 "apply" 파라미터를 받음
                                   Model model) {

        if (apply == null) {
            apply = "전체";
        }

        log.info("검색버튼 클릭 시 들어오는 체크박스 선택 값 : {}", apply); //대기 or 승인

        Map<String, Object> PetSitterListAndPaging = adminService.getPetSitterList(page, searchCondition, searchValue, apply);

        List<PetSitterDTO> petSitterList = (List<PetSitterDTO>) PetSitterListAndPaging.get("petSitterList");
        int totalCount = adminService.getTotalPetSitterCount(searchCondition, searchValue, apply);
//      int searchResultCount = memberList.size(); // 검색 결과의 일치하는 전체 회원 수

        model.addAttribute("totalCount", totalCount);
        model.addAttribute("petSitterList", petSitterList);
        model.addAttribute("paging", PetSitterListAndPaging.get("paging"));

        return "admin/member/management";
    }
```

</div>
</details>
<details>
<summary>AdminService.java</summary>
<div markdown="1">

```java
//펫시터 신청 회원 조회 ===============================================
    public Map<String, Object> getPetSitterList(int page, String searchCondition, String searchValue, String apply) {

        /* 1. 전체 신청글 수 확인 (검색어가 있는 경우 포함) => 페이징 처리를 위해 */
        int totalCount = adminMapper.selectPetSitterTotalCount(searchCondition, searchValue, apply);
        log.info("petSitterList totalCount : {}", totalCount);

        /* 2. 페이징 처리와 연관 된 값을 계산하여 SelectCriteria 타입의 객체에 담는다. */
        int limit = 20;         // 한 페이지에 보여줄 게시물의 수
        int buttonAmount = 5;   // 한 번에 보여질 페이징 버튼의 수
        SelectPetSitterCriteria petSelectCriteria = PagenationAdmin.getPetSitterSelectCriteria(page, totalCount, limit, buttonAmount, searchCondition, 
        searchValue, apply);
        log.info("petSitterList selectCriteria : {}", petSelectCriteria); //ㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠ

        /* 3. 요청 페이지와 검색 기준에 맞는 신청글을 조회해온다. */
        List<PetSitterDTO> petSitterList = adminMapper.selectPetSitterList(petSelectCriteria);
        log.info("petSitterList : {}", petSitterList); //ㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠㅠ

        Map<String, Object> petSitterListAndPaging = new HashMap<>();
        petSitterListAndPaging.put("paging", petSelectCriteria);
        petSitterListAndPaging.put("petSitterList", petSitterList);

        return petSitterListAndPaging;
    }
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
    <!--     펫시터 신청 목록 조회 + 검색 연동 쿼리  -->
    <select id="selectPetSitterList" resultMap="petSitterResultMap">
        <!-- 펫시터 신청한 회원 데이터를 검색하는 쿼리 -->
        SELECT
        A.MEMBER_NO
        ,A.MEMBER_NAME
        ,A.MEMBER_ID
        ,B.PET_MEMBER_NO
        ,B.PET_REGIST_DATE
        ,B.PET_STAT
        FROM (
        <!-- 서브 쿼리: 페이징을 위한 ROWNUM 적용 -->
        SELECT
        ROWNUM RNUM
        , B.MEMBER_NO
        , B.MEMBER_NAME
        , B.MEMBER_ID
        FROM (
        <!-- 펫시터 신청한 회원의 데이터를 가져오는 쿼리 -->
        SELECT
          C.MEMBER_NO
        , C.MEMBER_NAME
        , C.MEMBER_ID
        FROM TBL_MEMBER C
        <!-- 동적으로 생성되는 WHERE 절 -->
        <where>
            <!-- 검색값이 숫자만 가능하고 검색 조건이 'memberNo'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberNo' and searchValue != null and searchValue != '' and searchValue.matches('[0-9]+')">
                AND C.MEMBER_NO = #{searchValue}
            </if>
            <!-- 검색값이 영어와 한글 형태만 가능하고 검색 조건이 'memberName'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberName' and searchValue != null and searchValue != '' and searchValue.matches('[a-zA-Z가-힣]+')">
                AND C.MEMBER_NAME LIKE '%' || #{searchValue} || '%'
            </if>
            <!-- 검색값이 비어 있지 않고 검색 조건이 'memberId'인 경우에만 검색 조건을 적용 -->
            <if test="searchCondition == 'memberId' and searchValue != null and searchValue != ''">
                AND C.MEMBER_ID LIKE '%' || #{searchValue} || '%'
            </if>
            <if test="apply == '대기'">
                AND B.PET_STAT = #{apply}
            </if>
        </where>
        ORDER BY C.MEMBER_NO DESC
        )B
        <![CDATA[
            WHERE ROWNUM <= #{ endRow }
        ]]>
        )A
        <!-- 최종 결과에 대한 조인 -->
        JOIN TBL_PET_SITTER B ON (A.MEMBER_NO = B.PET_MEMBER_NO)
        WHERE A.RNUM >= #{ startRow }

        ORDER BY 1 DESC
    </select>
```

</div>
</details>


### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549516/a9a7e348-42d1-4dc6-a47d-a60e360cfbbe)

</div>
</details>

***

### ☑️ 회원 삭제
- (1)회원이 탈퇴하면 탈퇴날짜를 기점으로 180일(6개월)뒤 관리자 페이지에서 회원 데이터가 자동 삭제됨
- (2)탈퇴한 회원을 삭제할 수 있다.

### 🖥️ Code
<details>
<summary>AdminController.java</summary>
<div markdown="1">

```java
@GetMapping("/management") //자동 삭제//
    public String getPetSitterList(@RequestParam(defaultValue = "1") int page,
                                   @RequestParam(required = false) String searchCondition,
                                   @RequestParam(required = false) String searchValue,
                                   @RequestParam(required = false) String apply, // 여기서 "apply" 파라미터를 받음
                                   Model model) {

       //탈퇴한지 180일 지난 회원 자동으로 삭제
        adminService.deleteMemebr();

       return "admin/member/management";
    }
```

</div>
</details>
<details>
<summary>AdminService.java</summary>
<div markdown="1">

```java
    @Transactional
    public void deleteMemebr() {  //회원 삭제

        adminMapper.deleteMember();
    }
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
    <!--    탈퇴 회원 삭제-->
    <delete id="deleteMember">
        DELETE FROM TBL_MEMBER
        WHERE MEMBER_STAT = '탈퇴'
        AND (TRUNC(SYSDATE) - MEMBER_STAT_DATE) > 180 <!--180일 후 삭제됨-->
    </delete>

```

</div>
</details>
<details>
<summary>AdminController.java</summary>
<div markdown="1">

```java
    @GetMapping("/ban-member") //회원 수동 삭제
    public String banMember(@RequestParam("id") int id) {
        adminService.banMember(id);

        return "admin/member/ban-member";
    }
```

</div>
</details>
<details>
<summary>AdminService.java</summary>
<div markdown="1">

```java
    public void banMember(int id) { //수동 삭제

        adminMapper.banMember(id);
    }
```

</div>
</details>
<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```xml
   <!--     회원 수동 삭제-->
    <delete id="banMember">
        DELETE FROM TBL_MEMBER
        WHERE MEMBER_NO = #{id}
    </delete>
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![image](https://github.com/HI-PETMILY/hiPetmily/assets/138549516/bfd60f5d-ba4a-473c-ad1e-7e878a443b06)

</div>
</details>