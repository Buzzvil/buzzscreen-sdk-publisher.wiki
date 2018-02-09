# REFERENCES

### DB별 String 크기

> 사이즈: campaign_name 255자 기준으로 필요한 컬럼 사이즈

| DB 타입 | 데이터 타입 | 단위 | 캐릭터 셋 | 사이즈* | 비고 |
|-----|----|-----|----|-----|----|
| Oracle | VARCHAR2 | byte | EUC-KR,<br>KSC5601 | 510 | `NLS_LENGTH_SEMANTICS`가 byte인 경우, character-set에 따름 |
| Oracle	| VARCHAR2	| byte	| UTF-8	| 765	| `NLS_LENGTH_SEMANTICS`가 byte인 경우, character-set에 따름 |
| Oracle	| VARCHAR2	| char	| -	| 255	| `NLS_LENGTH_SEMANTICS`가 char인 경우, 최대 사이즈만큼 한글을 넣을 수 있음 |
| SQL Server/<br>MS-SQL	| VARCHAR	| byte	| -	| 510	| non-Unicode string data | 
| SQL Server/<br>MS-SQL	| NVARCHAR	| char	| -	| 255	| 최대 사이즈만큼 한글을 넣을 수 있음| 
| PostgreSQL/<br>PAAS	| VARCHAR	| char	| Unicode<br>(UTF-8)	| 255	| char 단위 | 
| MySQL <br>5.0 이상	| VARCHAR	| char	| -	| 255	| 5.0 이상은 char 단위, 4.0 이하는 byte 단위 | 
| MySQL <br>5.0 미만	| VARCHAR	| byte	| EUC-KR,<br>KSC5601	| 510	| | 
| MySQL <br>5.0 미만	| VARCHAR	| byte	| UTF-8	| 765	| | 
| MariaDB| 	VARCHAR	| char	| -	| 255	| char 단위| 