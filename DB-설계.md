## E-R다이어그램
<p align="center">
  <img src="https://user-images.githubusercontent.com/57757719/122687840-aa869f80-d253-11eb-8ece-e6f7b43cf21f.png">
</p>
<br><br>

## 릴레이션 설계
- 회원<br>
(uid, 아이디, 비밀번호, 학교, 전화번호, 성별, 등급, 랭킹점수, 관리자여부, 신고횟수, 후기목록, 관심물품목록)<br><br>
- 물품<br>
(물품ID, 제목, 가격, 가격제안, 게시글 내용, 이미지, 좋아요 개수, uid)<br><br>
- 검색어<br>
(검색ID, 검색내용, 검색시간, 검색빈도, uid)<br><br>
- 후기<br>
(후기ID, 작성자, 작성자등급, 후기내용, 평점, uid)<br><br>
- 공지사항<br>
(공지ID, 작성자, 공지일자, 공지내용, uid)<br><br>
- Q&A<br>
(게시글ID, 게시일자, 게시글 내용, 답변상태, uid)<br><br>
- 쪽지<br>
(쪽지ID, 송신자ID, 수신자ID, 글 내용, 쪽지일자, uid)<br><br>
- 댓글<br>
(댓글ID, 작성자, 댓글내용, 댓글작성일자, 게시글ID, uid)<br><br>
