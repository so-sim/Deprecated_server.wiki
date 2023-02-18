
## Jedis vs Lettuce
- Lettuce 사용 (Jedis deprecated)

## RedisRepository vs RedisTemplate
- RedisRepository는 트랜잭션을 지원하지 않음 : 트랜잭션을 적용할 것인지 고찰 필요

## RedisTemplate
- 높은 수준의 추상화 : 특정 Entity 뿐 아니라 여러가지 원하는 타입을 입력 가능
- Serialize, Deserialize로 String을 사용하는 StringRedisTemplate을 통해 operation interface를 제공 : 원하는 타입에 맞는 Operations 꺼내서 사용

## ValueOperations vs HashOperations
- 사용자의 id, email 정보와 함께 refreshToken을 다루기 위해 생각한 두 가지 방법
1. ValuesOperations 사용 : key-refreshToken값을 id로 해서 value에 id를 저장하고 RDB쪽 User테이블에서 id로 email을 꺼내온다.
2. refreshToken, id, email이렇게 일렬로 된 데이터를 저장 :
        // 맵 형태로 저장 : key-id, value-[refreshToken, email]

작성중..