
## Jedis vs Lettuce
- Lettuce 사용 (Jedis deprecated)

## RedisRepository vs RedisTemplate
- RedisRepository는 트랜잭션을 지원하지 않음 : 트랜잭션을 적용할 것인지 고찰 필요

## RedisTemplate
- 높은 수준의 추상화 : 특정 Entity 뿐 아니라 여러가지 원하는 타입을 입력 가능
- Serialize, Deserialize로 String을 사용하는 StringRedisTemplate을 통해 operation interface를 제공 : 원하는 타입에 맞는 Operations 꺼내서 사용

## ValueOperations vs HashOperations
- 사용자의 id, email 정보와 함께 refreshToken을 다루기 위해 생각한 두 가지 방법
- A. Redis + RDB
ValuesOperations 사용 : key-value 형식의 데이터 -> refreshToken값을 [[key]]로, id값을 [[value]]로 해서 저장         
  ex) "refreshTokenValue@#45xs234ydfsfsdfdg~~~~~~~" : "jinha-kim'sId"
      "refreshTokenValue*^%&DSwyt_sd32w0^&!~~~~~~~" : "jaemin-park'sId"
      "refreshTokenValue_+=4fd4gjljdsa234%$~~~~~~~" : "yeongho-cha'sId"
=> refreshToken정보로 id를 찾아오고, 해당 id를 사용해 RDB쪽 User테이블에서 email을 꺼내온다.

- B. Redis에 RDB내용 복제(RDB데이터 생성시 Redis에도 데이터 생성), RefreshToken으로 정보 찾아올때는 Redis에서만
HashOperations 사용 : key-HashMap 형식의 데이터(key, hashKey, value) -> "refreshToken"과 같은 키값이 될 특정 문자열을 [[key]]로, refreshToken값을 [[hashKey]]로, [id, email]의 list를 [[value]]로 저장
=> 
  1) "refreshTokenKey"라는 정해놓은 key값으로 hashMap데이터를 불러오면 
  2) 해당 데이터에 모든 사용자의 refreshToken값, id값, email값이 Map<String, List<<<String>>>> 의 형식으로 존재

**_고민되는 지점_**

A. 

장점 :
- Redis 내에서 데이터가 단순함
- RDB와 동시성 문제 고려에 대한 부담감 줄어듦 
- ValueOperations 인터페이스의 default void set(K key, V value, Duration timeout) 에서 Duration값을 인자로 전달하여 RefreshToken의 인메모리 상에서의 유효기간 설정 가능

단점 :
- refreshToken값으로 id와 email값을 알고자 할때 두 가지 종류의 DB 조회가 발생함
        
B. 

장점 :
- Redis내에서 refreshToken과 관련된 모든 정보를 가져올 수 있음

단점 :
- Redis내에서의 데이터 복잡도
- RDB와 정확히 클론한 id,email값을 유지할 수 있을지 문제
- HashOperations 인터페이스에서 Duration까지 지원하는 메서드는 없음


***


작성중..