## 단위 기능
### A. 엑셀 데이터를 읽어서 DB에 저장
**필요성**
- 공공데이터포털 API는 하루 1000건의 호출 제약이 있으므로 국토교통부에서 제공하는 연단위 데이터를 이용해 초기 데이터 생성

**실거래가 정보와 아파트 정보 테이블 분리 저장**
- 서울 실거래가 정보는 2020.11.10 ~ 2020.11.09 기준 53272건.
- 정보를 그대로 저장하기엔 중복된느 데이터들과 용량이 너무 큼
- 중복되는 아파트 정보를 테이블로 따로 분리. -> apartment, apartment_prices

**구현 내용**
- 패키지 경로:src/main/java/kancho/realestate/utils
- 프로그램 설명
  - 메인 클래스 : StorePricesMain.java
  - Spring Boot의 웹서버 기능을 제거하고 프로세스가 다 끝나면 종료되도록 함
  - ApartmentInfoStore 클래스에서 ApplicationRunner를 implement하여 run에서 로직이 처리되도록 함
- 아파트 정보 엑셀 만든 방법
  - 1)3년치 아파트 실거래가에서 가격정보를 제외하고,
  - 2)아파트를 독립적으로 식별할수 있는 속성(=> 지역코드, 구, 지번, 아파트명) 으로 중복 제거
- 엑셀 저장 방법
  - 아파트를 독립적으로 식별할수 있는 속성으로 등록되어있는 아파트인지 조회하여 있으면 skip, 없으면 insert
  - 엑셀 파싱을 위해 외부 라이브러리 사용
    - implementation 'org.apache.poi:poi:5.0.0'
    - implementation 'org.apache.poi:poi-ooxml:5.0.0'
- 쿼리 속도를 위해 index 생성
  - index idx_unique_apartment (regional_code,dong,jibun,apartment_name)

**주의점**
- jar로 실행할때 엑셀파일은 실행대상 jar 파일과 동일 레벨에 있는 realestate-prices 디렉토리 하위로 넣는다.
- StorePricesMain를 main class로 지정하여 comparingprices와는 별도의 jar를 생성해야한다.
- jar 실행시 설정 파일명을 넘겨주어야 한다. --spring.config.name=application

### B. 아파트 조회 기능

**인증 유무** : 불필요

- 단지명으로 검색
- 지번으로 검색
- 도로명 주소로 검색
- 시, 구 단위로 검색(?)

### C. 관심 비교군 그룹 생성
DB Table : comparing_group

**인증 유무** : 필요

- 아파트 등록 절차와는 분리하여 그룹만 생성
- DB 설계 필요 : 사용자 ID 그룹 고유ID.. 그룹명 등.... 사용자ID와 그룹고유ID를 복합키(primary key)로 설정하면 조회시 빠를 것 같음

### D. 비교군 그룹에 아파트 등록
DB Table : comparing_group_detail

**인증 유무** : 필요

- 아파트 조회 기능으로 특정 아파트를 선택한 후를 가정.
- 조회된 아파트 리스트 중 선택하여 추가할 그룹을 선택 후 등록 요청
- 최대 10개 까지
- DB 설계 필요 : 그룹 고유ID, 아파트 ID...

### E. 비교군 그룹 조회

**인증 유무** : 필요

- 특정 그룹의 아파트 리스트 조회
- 핵심 기능을 위해서는 실거래가까지 같이 가져와야 하지만, 범위가 많을 수 있으니 이번에는 apartment 테이블에 있는 기본 정보만 리턴해주는 정도도 괜찮을 것 같음

### F. 특정 아파트의 실거래가 조회

**인증 유무** : 불필요

- 아파트 조회 기능으로 아파트를 선택 한 후를 가정.
- 아파트 고유ID, 조회기간 등으로 요청

### G. 급상승 부동산 조회 API 구현

**인증 유무** : 필요

**기능 정의**

전년도 대비 금액 상승률(예:20%)이 가장 많이 오른 부동산, 전년도 대비 금액(예:10억원)이 가장 많이 오른 부동산 조회
- 구현 클래스 : SoaringPricesController, SoaringPricesService
- 테스트 클래스 : SoaringPricesControllerTest, SoaringPricesServiceTest
- 세부 설명: 전년도 대비 금액 상승률(예:20%)이 가장 많이 오른 부동산, 전년도 대비 금액(예:10억원)이 가장 많이 오른 부동산을 조회하는 api를 구현했습니다.
- 서비스 url
  - 금액 상승률이 가장 높은 부동산 정보 조회 : http://slb-8917521.ncloudslb.com/soaring-prices/percent
  - 금액이 가장 많이 오른 부동산 정보 조회: http://slb-8917521.ncloudslb.com/soaring-prices/won

### H. 급상승 부동산 데이터 생성 기능
- 부동산 실거래가 데이터를 이용하여 전년도 대비 금액과 상승률을 계산
- 실시간성 데이터가 아니기 때문에 배치로 데이터를 미리 생성하여 별도의 DB Table 구성
  - 배치주기 설정 필요(부동산 실거래가 API의 데이터 업데이트 주기에 따름)

```
CREATE TABLE soaring_apartment_price (
id int(11) NOT NULL COMMENT '가격정보 ID',
apartment_id int(11) DEFAULT NULL COMMENT '아파트 ID',
past_date date DEFAULT NULL COMMENT '비교할 과거 날짜',
past_price bigint(20) DEFAULT NULL COMMENT '비교할 과거 금액 (만원)',
latest_date date DEFAULT NULL COMMENT '비교할 최근 날짜',
latest_price bigint(20) DEFAULT NULL COMMENT '비교할 최근 금액 (만원)',
price_difference_unit varchar(10) DEFAULT NULL COMMENT '가격 비교 단위 ex) 퍼센트, 원, 달러',
price_difference float DEFAULT NULL COMMENT '비교한 금액',
create_ddtm datetime DEFAULT NULL COMMENT '데이터 생성 날짜',
PRIMARY KEY (id)
)
```