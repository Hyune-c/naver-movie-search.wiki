# 외부 Schema 

- movie_search

# 개념 & 내부 Schema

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

```sql
create table movie_search.movie_comment
(
	id bigint auto_increment
		primary key,
	content varchar(255) null comment '코멘트',
	created_at datetime not null,
	updated_at datetime not null,
	movie_id bigint null,
	user_id bigint null
)
comment '영화 코멘트';
```

```sql
create table movie_search.movie_comment_deleted
(
	id bigint auto_increment
		primary key,
	content varchar(255) null comment '코멘트',
	deleted_at datetime not null comment '삭제일시',
	movie_id bigint null,
	user_id bigint null
)
comment '삭제된 영화 코멘트';
```

```sql
create table movie_search.movie_genre
(
	id bigint auto_increment
		primary key,
	genre varchar(255) null comment '장르',
	movie_id bigint null comment '영화 ID'
)
comment '영화 장르';
```

```sql
create table movie_search.movie_rating
(
	id bigint auto_increment
		primary key,
	created_at datetime not null,
	deleted tinyint(1) not null,
	score int not null comment '평점',
	updated_at datetime not null,
	movie_id bigint not null comment '영화 ID',
	user_id bigint not null comment '회원 ID'
)
comment '영화 평점';
```