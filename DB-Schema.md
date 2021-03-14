```sql
create table movie_search.user
(
	id bigint auto_increment comment '회원 PK'
		primary key,
	login_id varchar(64) not null comment '로그인 ID',
	password varchar(64) not null comment '비밀번호',
	created_at datetime not null comment '가입일시',
	updated_at datetime not null comment '수정일시',
	deleted tinyint(1) not null comment '탈퇴여부'
)
comment '회원';
```

```sql
create table movie_search.user_session
(
	id binary(16) not null comment '세션 UUID'
		primary key,
	user_id bigint not null comment '로그인 회원 ID',
	constraint user_session_userId_uindex
		unique (user_id)
)
comment '회원 세션';
```

```sql
create table movie_search.http_log
(
	id bigint auto_increment comment 'HTTP 로그 ID'
		primary key,
	basic_data text not null comment '기본 데이터',
	request_params text null comment 'Request Params',
	request_body text not null comment 'Request Body',
	response_body text not null comment 'Response Body',
	created_at datetime not null comment '생성일시'
)
comment 'HTTP 로그';
```