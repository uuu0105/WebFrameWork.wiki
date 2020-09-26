## Welcome to the WebFrameWork wiki!

WebFrameWork 과제 보고서

### **Register 기능 구현 위한 파일 추가**
---
1. view pkg
   - registerForm.jsp : 회원 등록 시 등록페이지
   - registerSuccess.jsp : 회원 등록 성공페이지
   - registerFail.jsp : 회원 등록 실패페이지
2. controller pkg
   - DoRegister.java : 회원 등록 처리

### **Points** 
---
1. post: post방식으로 폼 데이터 전송
2. 회원등록 실패: 이미 등록된 ID라면 다른 ID로 재등록을 요청
