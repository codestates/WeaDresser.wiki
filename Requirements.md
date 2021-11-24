# 프로젝트 요구사항

## Bare minimum requirements

<details>
<summary>공통</summary>
<div markdown="1">       

- Loading 컴퍼넌트 제작

- header 제작
  - 로고 버튼에 라우터 기능 추가하여 클릭시 랜딩 페이지 이동
  - 홈버튼(로고 이미지)
  - 로그인상태 : 개인정보, 로그아웃 버튼
  - 로그아웃 상태 : 로그인 버튼

- footer 제작 
  
- 반응형 사이즈 변화추가
</div>
</details>

<details>
<summary>홈 화면</summary>
<div markdown="1">  
 
- 현재 유저 위치의 날씨(위치 및 날씨 api 사용)
- 로그인 안했을 경우 혹은 과거의 유저 데이터가 없을 경우 랜덤한 타 유저의 이미지
- 로그인 한 경우 그리고 과거의(꼭 과거 뿐만이 아니라 현재 날씨와 비슷한 날씨에 유저가 작성한 글이 없는 경우) 유저 데이터가 있는경우 해당 유저의 과거 이미지
- 현재 최다 좋아요를 받은 유저의 이미지
- 다이어리 작성하기 버튼
- OutFitOfTheday(타 유저가 올린 이미지 모임) List 페이지 이동 버튼

</div>
</details>

<details>
<summary>인증/보안/개인정보</summary>
<div markdown="1">       
 
- 로그인안한 상태
  - 버튼 누르면  < 로그인 모달창 > 생성
  - 로그인 모달창 내부에 OAuth 로그인 버튼(회원 가입 버튼은 따로 없고 모달창만 있음)(깃 Oauth 로그인 : 깃의 이메일, 프로필, username, TIL블로그 주소가 개인정보의 이메일, 프로필이미지,닉네임, TIL블로그 주소에 입력된다.)

  - 로그인 내부의 회원가입버튼 클릭시 회원가입 모달창
  - 회원가입시 유효성 체크(아이디 닉네임 중복, 비번 Capslock 알림등)
  - 비밀번호 암호화 복호화(서버, Bcrypt)
  - JWT 토큰 발급

- 로그인 한 상태
  - 로그아웃
  - 개인정보 변경(이미지, 유저네임, 패스워드 변경 가능)
  - 다이어리 기능

</div>
</details>


<details>
<summary>다이어리 업로드 기능</summary>
<div markdown="1">       

 - 이미지 업로드 기능
 - 태그 컨텐츠 별로 클릭 및 추가 기능( ex) category:외투 -> [롱패딩, 코트] -> 코트, category:상의 -> [맨투맨, 니트] -> 맨투맨)
 - 간단한 텍스트 작성 기능

</div>
</details>

<details>
<summary>내모임 홈페이지</summary>
<div markdown="1">       

- `Room` 컴퍼넌트에 라우터 기능 추가하여 클릭시 < 모각코 방 정보 > 페이지로 이동

</div>
</details>

<details>
<summary>Outfit Of The Day List(다른 유저가 올린 코디 리스트 페이지)</summary>
<div markdown="1">       

- 다른 유저가 올린 코디들의 이미지 나열
- 좋아요 기능
- 이미지 슬라이드 기능
- 스크롤 이벤트로 

</div>
</details>

<details>
<summary>유저 개인 페이지(다이어리, 개인정보)</summary>
<div markdown="1">       

- 다이어리
 - 달력 구현 
 - 달력(날짜) 클릭시 해당 유저가 해당 날짜에 유저가 입력한 다이어리 및 날씨 표시
- 개인 정보
 - 유저 네임, 패스워드(변경 할 비밀번호 및 비밀번호 확인), 
 - 수정 완료 버튼 및 회원 탈퇴 버튼

</div>
</details>


## Advanced
<details>
<summary>다이어리 업로드 기능</summary>
<div markdown="1">       

 - 이미지 촬영 업로드 기능
 - 

</div>
</details>

<details>
<summary>Outfit Of The Day List(다른 유저가 올린 코디 리스트 페이지)</summary>
<div markdown="1">       

 - 이미지 슬라이드의 

</div>
</details>

<details>
<summary>홈 화면</summary>
<div markdown="1">       

 - 지도 api에 추가로 해당 위치를 검색 및 클릭시 위치가 수정 되어 

</div>
</details>


## Nightmare

<details>
<summary>모각코 참여, 모각코 만들기</summary>
<div markdown="1">       

  - 지역인증 기능추가 (누군가 장난으로 아무 방에 참여하여 참여 인원수를 차지 하는 일이 없도록 지역이 인증된사람만 지역내 모임을 갈 수 있음)

</div>
</details>
 

마이페이지에 본인이 참여중인 방 목록(참여 할 수 있는 방의 최대 개수 및 만들 수 있는 방의 최대 개수를 제한하면 좋을거 같습니다. 밑에서 말한 일이 일어나지 않도록) 
 ㄴ 어차피 지역인증 기능 있으면 해결됨. 그리고 방 최대개수 정해놓는건 자율성 통제라는 생각이 든다.



