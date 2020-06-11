### 유저 기능 개발
[Pull Requset - Add board api ](https://github.com/pjhdev/spring-bulletinboard/pull/2)<br>
* 게시글 컨트롤러, 엔티티, 서비스, 레퍼지토리 추가
* api
  * 게시글 생성
    * GET /board/new 는 게시글 작성 페이지
    * POST /user/new 는 게시글 작성 페이지에서 입력한 데이터를 통해 실제 게시글 생성 진행. 이후 생성된 게시글 정보를 포함하여 단건조회로 redirect 시킴.
  * 게시글 단건 조회
  * 게시글 전체 조회