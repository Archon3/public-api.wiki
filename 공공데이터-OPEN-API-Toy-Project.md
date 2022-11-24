### [개요]

행정안전부_행정표준코드_법정동코드 OPEN API 연동 테스트를 할 수 있습니다.

공공데이터 포탈에서 데이터 활용 신청이 필수입니다.

https://www.data.go.kr/index.do


### [Sample Logic]

공공데이터 포탈에서 제공하는 Sample 코드를 Controller 단에서 테스트 진행. 

~/api/v1/sample/StanRegin


### [Main Logic] 

DTO(Requset, Response) 구성하여 OPEN API 데이터 연동정보 Parsing

**v1. RestTemplate **

~/api/v1/openapi/StanRegin_Blocking

**v2. WebClient **

~/api/v1/openapi/StanRegin_NonBlocking

> 스프링 5.0 에서 WebClient 사용을 권고하여 추가 구현

### [Test]
Swagger 2.0 버전 적용 

http://localhost:8080/swagger-ui.html

첨부 API 설계문서

[기술문서_행정안전부_행정표준코드_법정동코드.docx](https://github.com/Archon3/PublicDataAPI/files/10081078/_._._.docx)

