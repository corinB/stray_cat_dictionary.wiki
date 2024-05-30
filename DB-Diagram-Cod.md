# DB Table Code

// pseudo-code

```pseudo
Table user_t{
  indexes bigint [pk, increment]
  nick varchar [unique]
  email varchar [unique]
}

Table user_cat{
  indexes bigint [pk, increment]
  name varchar [not null]
  user_idx bigint //키우는 사람
  text varchar //기타 특징 설명
}

Table street_cat{
  indexes bigint [pk, increment]
  name varchar [not null]
  user_idx bigint //발견한 사람
  text varchar //기타 특징 설명
}

Table cat_breed{
  indexes bigint [pk, increment]
  cat_idx bigint
  breed varchar // 종 분류
  breed_per double // 정확도 확률
}

Table peed_t{ //게시물
  indexes bigint [pk, increment]
  user_idx bigint
  text varchar [not null]
}

Table peed_tag{ //게시물 테그
  indexes bigint [pk, increment]
  peed_idx bigint
  name varchar [not null]
}

Table peed_ike{ //게시물 좋아요
  indexes bigint [pk, increment]
  user_idx bigint
  peed_idx bigint
}

Table peed_cat{ //길고양이 게시물 관련 정보
  indexes bigint [pk, increment]
  street_cat_idx bigint
  peed_idx bigint
  loc varchar
}

Table peed_comment{ //댓글
  indexes bigint [pk, increment]
  peed_idx bigint
  user_idx bigint
  text varchar
}

Table lost_cat{ //분실묘
  indexes bigint [pk, increment]
  user_cat_idx bigint
  loc varchar
  text varchar
}

Ref: user_t.indexes < user_cat.user_idx [delete: cascade]
Ref: user_t.indexes < street_cat.user_idx
Ref: user_cat.indexes < cat_breed.indexes [delete: cascade]
Ref: street_cat.indexes < cat_breed.indexes
Ref: user_t.indexes < peed_t.user_idx [delete: cascade]
Ref: peed_t.indexes < peed_cat.peed_idx
Ref: street_cat.indexes < peed_cat.street_cat_idx [delete: cascade]
Ref: user_cat.indexes - lost_cat.user_cat_idx [delete: cascade]
Ref: peed_t.indexes < peed_tag.peed_idx [delete: cascade]
Ref: user_t.indexes < peed_ike.user_idx
Ref: peed_t.indexes < peed_ike.peed_idx [delete: cascade]
Ref: user_t.indexes < peed_comment.user_idx [delete: cascade]
Ref: peed_t.indexes < peed_comment.peed_idx [delete: cascade]