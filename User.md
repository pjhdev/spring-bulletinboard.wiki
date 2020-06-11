### 유저 기능 개발
[Pull Requset - Add user api ](https://github.com/pjhdev/spring-bulletinboard/pull/1)<br>
* 유저 컨트롤러, 엔티티, 서비스, 레퍼지토리 추가
* api
  * 유저 생성(회원가입)
    * GET /user/new 는 가입 페이지
    * POST /user/new 는 가입 페이지에서 입력한 데이터를 통해 실제 회원가입 진행. 이후 가입한 정보를 포함하여 단건조회로 redirect 시킴.
  * 유저 단건 조회
  * 유저 전체 조회