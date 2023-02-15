
## Jedis vs Lettuce
- Lettuce 사용 (Jedis deprecated)

## RedisRepository vs RedisTemplate
- RedisRepository는 트랜잭션을 지원하지 않음 : 트랜잭션을 적용할 것인지 고찰 필요

## RedisTemplate
- 높은 수준의 추상화 : 특정 Entity 뿐 아니라 여러가지 원하는 타입을 입력 가능
- Serialize, Deserialize로 String을 사용하는 StringRedisTemplate을 통해 operation interface를 제공 : 원하는 타입에 맞는 Operations 꺼내서 사용

작성중..