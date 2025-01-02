## 1. 임시 회원가입
![image](https://github.com/user-attachments/assets/4ee9a140-9efc-4dfd-a872-267c903b42b2)




## 2. 좌석 예약 서비스 이용 회원 대기 토큰 생성 
![image](https://github.com/user-attachments/assets/6fa6c5dd-e5ce-4c5e-b28b-39bd169feda4)


## 3. 좌석 예약 서비스 이용 회원 대기 토큰 정보 미리 등록해놓은 active 스케줄러로 수정(상태 active로)
![image](https://github.com/user-attachments/assets/2eb16ab0-a8a3-4bc6-9f6b-4c919f99f729)



## 4. 좌석 예약 서비스 이용 회원 대기 토큰 정보 미리 등록해놓은 expire 스케줄러로 수정(상태 expired로 하고, deleted_at에 데이터 추가) 
![image](https://github.com/user-attachments/assets/8586b4c7-f671-4132-abd4-1a52eda6b994)
 

## 4. 콘서트 기본 정보 목록 조회(concert_basics)
![image](https://github.com/user-attachments/assets/c4c9e039-e5e3-4e76-85e6-232a427a779e)


## 5. 콘서트 예약 가능 날짜 조회(concert_details, 선택한 콘서트의 예약 가능한 실제 공연 정보 조회)
![image](https://github.com/user-attachments/assets/151f1afb-3ed1-4009-9700-8c1cf35b8a40)



## 6. 선택한 실제 공연의 예약 가능 좌석 목록 조회
![image](https://github.com/user-attachments/assets/da688289-d240-41a2-9594-a58e75cb88a4)


## 7. 선택한 실제 공연의 예약 가능 좌석에 대한 임시 예약 등록(좌석 임시 예약 정보 등록, 좌석 상태는 임시 예약 상태로 수정하였고 이는 곧 예약 불가, 동적 스케줄러 생성)
![image](https://github.com/user-attachments/assets/c986a698-f5ec-4088-921e-e32487889e79)

## 8. 좌석 임시 예약 정보 상태를 결제 완료 상태로 수정(금액 결제, 회원 잔고 차감, 좌석 상태는 완전 예약 상태로 수정하였고 완전히 예약 불가, 동적 스케줄러 중단)
![image](https://github.com/user-attachments/assets/72ccccd6-b14d-4775-bf9b-47712e0b4a1a)


## 9. 좌석 임시 예약 정보를 동적 스케줄링으로 수정(좌석 임시 예약 정보 등록 시 동적으로 생성한 스케줄러가 아직 살아있으면 미리 예고한 특정 시점에 임시 예약 정보를 검사, 임시 예약 정보의 상태가 결제 완료 상태가 아니면, 임시 예약 정보 상태를 deleted로 하고, deleted_at에 데이터 추가, 임시 예약이었던 좌석 상태는 예약 가능 상태로) 