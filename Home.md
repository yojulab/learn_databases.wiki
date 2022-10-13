## 정의
- 데이터 묶음들
- 공유 사용 목적으로 체계화해 통합, 관리 가능

## 데이터 저장 방식 성장
- Variable(변수) → List or Dictionary(묶음) → Small Text File(파일) → Excel(계산 파일) → DB(큰 용량 파일) → Distributed system(나누어 파일 관리)

### 유사성(Excel vs DB)
- ![](https://miro.medium.com/max/1400/1*LQZkScL9-E5EDE3_EsIPXg.png)

### RDBMS vs NoSQL 
- ![](https://velog.velcdn.com/images/thehill_hannam/post/3fb12329-d446-4cad-ae1d-6828eef7658f/image.png)
- <img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FLJP0r%2FbtrpP4cri5H%2FEObXVGvua1k5WoqSL8o5M0%2Fimg.png" width=100%>
## SQL
- Structured Query Language, 구조화 질의어
- 관계형 데이터베이스 관리 시스템(RDBMS) 데이터를 관리 위해 특수 목적 프로그래밍 언어
- play ground : [ANSI SQL](https://www.w3schools.com/sql/sql_intro.asp), [MySQL](https://www.w3schools.com/mysql/default.asp)

### 명령어 종류
- ![종류](https://www.w3schools.in/wp-content/uploads/2014/08/SQL-Commands-1-700x470.png?ezimgfmt=ng%3Awebp%2Fngcb17%2Frs%3Adevice%2Frscb17-1)
- [데이터 정의 언어](https://ko.wikipedia.org/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%A0%95%EC%9D%98_%EC%96%B8%EC%96%B4) (DDL : Data Definition Language) : 
- **[데이터 조작 언어](https://ko.wikipedia.org/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%A1%B0%EC%9E%91_%EC%96%B8%EC%96%B4) (DML : Data Manipulation Language)**  
```
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s);
```
- [데이터 제어 언어](https://ko.wikipedia.org/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%A0%9C%EC%96%B4_%EC%96%B8%EC%96%B4) (DCL : Data Control Language)
- MySQL Doc API : https://dev.mysql.com/doc/refman/8.0/en/glossary.html

### [SQL Data Types](https://www.w3schools.com/sql/sql_datatypes.asp) : MySQL 기준
- String Data Types : VARCHAR(size), ...
- Numeric Data Types : INTEGER(size), DECIMAL(size, d), ...
- Date and Time Data Types : TIMESTAMP(fsp), ...

