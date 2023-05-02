# 창고검색페이지
## ✔️ 백엔드 진행률
![짐캐리 백엔드진행도_김주연개인](https://user-images.githubusercontent.com/122768623/235558251-d7c934ea-6299-4e14-b0d5-578e06083320.jpg)

## ✔️ 창고검색 
 - REST 방식의 창고목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 필터 클릭 시 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 필터에 해당되는 창고목록 조회
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 창고의 지역별, 사이즈별, 순서별, 키워드 기능 구현
 - 4가지 필터 중복 가능 (지역별, 사이즈별, 순서별, 키워드)

### 📷 View
<details>
<summary> 창고검색 </summary>

![검색페이지](https://user-images.githubusercontent.com/122768623/235559002-2915c4a0-5fb9-404c-941a-c6e9579a713c.png)

</details>

***

## ✔️ 창고관리
 - Get 방식의 창고목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 상세보기 클릭 시 모달에서 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 창고정보 조회
 - 상세보기 창고 조회 시 Post 방식으로 Ajax 비동기 통신 처리와 Redirct 방식 이용해 수정 기능 구현
 - Ajax를 이용한 REST 방식으로 삭제기능 구현
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 이름과 주소 검색 기능 구현

### 📷 View
<details>
<summary> 창고관리 </summary>

![창고관리](https://user-images.githubusercontent.com/122762287/233547090-4a95c47d-11e0-4199-acf4-58352fcfbff1.PNG)

</details>

***

## ✔️ 문의관리
 - Get 방식의 문의목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 상세보기 클릭 시 모달에서 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 문의 정보 조회
 - 상세보기 문의 조회 시 Post 방식으로 Ajax 비동기 통신 처리와 Redirct 방식 이용해 수정 기능 구현
 - Ajax를 이용한 REST 방식으로 삭제기능 구현
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 이름과 아이디, 제목, 내용 검색 기능 구현

### 📷 View
<details>
<summary> 문의관리 </summary>

![문의관리](https://user-images.githubusercontent.com/122762287/233547123-bdcae614-09c1-4c60-a84a-80baf80340b6.PNG)

</details>

***

## ✔️ 리뷰관리
 - Get 방식의 리뷰목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 상세보기 클릭 시 모달에서 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 리뷰정보와 이미지 파일 조회
 - 상세보기 리뷰 조회 시 Post 방식으로 Ajax 비동기 통신 처리와 Redirct 방식 이용해 상세 내용과 이미지파일 수정 기능 구현
 - Ajax를 이용한 REST 방식으로 삭제 기능 구현
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 제목과 내용 검색 기능 구현

### 📷 View
<details>
<summary> 리뷰관리 </summary>

![리뷰관리](https://user-images.githubusercontent.com/122762287/233547154-0973ebf0-3a25-4c29-942c-de2501ef52e1.PNG)

</details>

***

## ✔️ 결제내역
 - Get 방식의 결제목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 상세보기 클릭 시 모달에서 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 결제정보 조회
 - Ajax를 이용한 REST 방식으로 삭제기능 구현
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 창고위치와 창고크기 검색 기능 구현

### 📷 View
<details>
<summary> 결제관리 </summary>

![결제관리](https://user-images.githubusercontent.com/122762287/233547195-a744c7e9-62e5-43ff-9035-9e219ec75e5e.PNG)

</details>

***

## ✔️ 공지사항
 - Get 방식의 공지사항 목록 조회, Criteria와 PageDTO를 이용해 페이징처리 구현
 - 상세보기 클릭 시 모달에서 Ajax를 사용하여 비동기 방식으로 DB에서 저장된 공지정보 조회
 - 상세보기 공지사항 조회 시 Post 방식으로 Ajax 비동기 통신 처리와 Redirct 방식 이용해 상세 내용 수정 기능 구현
 - 공지사항 작성 시 Post 방식으로 Ajax 비동기 통신 처리와 Redirct 방식을 이용한 공지 사항 작성 기능 구현
 - Ajax를 이용한 REST 방식으로 삭제 기능 구현
 - SearchDTO를 이용해 searchType과 keyword 검색 기준으로 제목과 내용 검색 기능 구현

### 📷 View
<details>
<summary> 공지사항 </summary>

![공지관리](https://user-images.githubusercontent.com/122762287/233547212-4ad9154b-dd8f-429b-b8ae-4450066beeda.PNG)

</details>

***
