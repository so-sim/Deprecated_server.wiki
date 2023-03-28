# OverView
OAuth 2.0 기능을 구현하면서 Redirect의 문제점과 백엔드 서버에서만 OAuth 토큰이 존재해야만 하는 문제점 발견 <br>
해당 페이지에서 직면한 문제점들의 고민과 해결 과정을 기록하겠습니다.

# Redirect URI 문제
![](https://velog.velcdn.com/images/perpose12/post/1d4b0a36-04b2-4423-8b60-3edc071aad14/image.png)
<br>
먼저 그림을 통해 문제점을 파악해야 합니다.<br>
서버 입장에서는 요청에 의한 응답을 내려주는 것이 아닌 강제적으로 프론트에게 유저 정보와 JWT에 대한 응답을 줘야 합니다.<br>
딱히 문제 될 것이 없지 않은가? <br>
localhost:3000 혹은, 프론트 도메인으로 강제 Redirect 시키면 가능하다. 단, 웹 브라우저를 이용하는 이용자만 적용됩니다.<br>

>방법 1. 서버에서 OAuth 관련 작업을 모두 수행 

### 코드

**SecurityConfig**<br>
```
http
		.userInfoEndpoint()
		.userService(customOAuth2UserService)

		.and()
		.successHandler(successHandler)
		.failureHandler(failureHandler);
```    
`Authorization` 코드를 지정해놓은 `Redirect URI` 서버를 통해 들어오면 `InfoEndpoint`에 지정해놓은 `userService`의 코드가 실행되는 흐름입니다.<br>
이 후, 성공과 실패를 각각 `Handler`를 통해 처리하게 됩니다.

**CustomOAuth2UserService**
```
@RequiredArgsConstructor
@Service
public class CustomOAuth2UserService implements OAuth2UserService<OAuth2UserRequest, OAuth2User> {
    private final UserRepository userRepository;

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
        OAuth2UserService<OAuth2UserRequest, OAuth2User> delegate = new DefaultOAuth2UserService();
        OAuth2User oAuth2User = delegate.loadUser(userRequest);
        return process(userRequest,oAuth2User);
    }
    private OAuth2User process(OAuth2UserRequest userRequest, OAuth2User oAuth2User) {
        String registrationId = userRequest.getClientRegistration().getRegistrationId().toUpperCase();
        String userNameAttributeName = userRequest.getClientRegistration().getProviderDetails().getUserInfoEndpoint().getUserNameAttributeName();

        OAuth2UserInfo attributes = OAuth2UserInfo.of(registrationId, userNameAttributeName, oAuth2User.getAttributes());

        Optional<User> userOptional = userRepository.findByEmail(attributes.getEmail());
        User user;

        if(userOptional.isPresent()){
            user = userOptional.get();
        } else {
            user = createUser(attributes,AuthProvider.valueOf(registrationId));
        }
        return CustomUserDetails.create(user,oAuth2User.getAttributes());
    }

    private User createUser(OAuth2UserInfo oAuth2UserInfo, AuthProvider authProvider) {
        User user = User.builder()
                .email(oAuth2UserInfo.getEmail())
                .name(oAuth2UserInfo.getName())
                .build();
        return userRepository.save(user);
    }
}
```
1. `AbstractAuthenticationProcessingFilter`의 `attemptAuthentication()`를 통해 `Authorization Sever`로 부터 `Authorization` 코드를 받아옵니다.<br>
2. `OAuth2AuthenticationToken`을 생성하기 위해 `OAuth2LoginAuthenticationProvider`의 `authenticate()`를 호출합니다.<br>
3. `authenticate()` 처리 과정에서 `OAuth2User`를 생성하기 위해 `OAuth2UserService`의 `loadUser()`를 호출합니다.<br><br>

해당 과정을 기반으로 `OAuth2UserService`를 상속하고 `CustomOAuth2UserService`를 정의했습니다.<br>
로그인 성공 시 `OAuth2AuthorizationSuccessHandler` 호출,<br>로그인 실패 시 `OAuth2AuthorizationFailureHandler` 호출됩니다.<br>

**SuccessHandler**
```
@Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, FilterChain chain, Authentication authentication) throws IOException, ServletException {
        String targetUrl = determineTargetUrl(request, response, authentication);
        clearAuthenticationAttributes(request, response);
        getRedirectStrategy().sendRedirect(request, response, targetUrl);
    }

    protected String determineTargetUrl(HttpServletRequest request, HttpServletResponse response, Authentication authentication) {
        Optional<String> redirectUri = CookieUtil.getCookie(request, REDIRECT_URI_PARAM_COOKIE_NAME)
                .map(Cookie::getValue);

        String targetUrl = "http://localhost:3000/oauth2/redirect";
        Token token = tokenFactory.createToken(authentication.getId());
        return UriComponentsBuilder.fromUriString(targetUrl)
                .queryParam("token", token)
                .build().toUriString();
    }
```

### 문제점
문제를 직면하게 된 코드는 `Handler`입니다.<br>`Rest API`를 설계하면 요청에 대한 응답을 내려주는 것이 상식입니다.<br>허나, 위의 코드 흐름상 요청에 대한 응답을 내려주는 것이 아닌 강제적인 `sendRedirect()`가 실행 되는것을 확인할 수 있습니다.<br>
그럼 위의 `request`는 무엇인지 의문이 들 수 있습니다.<br> 해당 `request`는 프론트의 요청이 아닌 `Spring Security`의 요청입니다.
따라서, `Redirect`를 하지 않는 이상, 넘겨줄 수 있는 방법이 없게 됩니다.<br>

> 서비스 고도화로 인해, 모바일 이용자가 생기면 더이상 `URL`, `Port`를 맞춰서 `Redicret`를 할 수 있는 여건이 되지 않는다.
즉, 코드의 수정이 불가피 하다.

## 해결 방안
>`Authorization` 코드를 `Front`가 받고 해당 코드를 바탕으로 `Back`으로 로그인 요청을 보낸다.

![](https://velog.velcdn.com/images/perpose12/post/25fab5ae-8db7-4431-83a3-7d82b0724112/image.png)

방법 1과 큰 차이는 `Front`가 `Authorization` 코드를 받고 해당 코드를 `Back`으로 전달하면서 로그인 요청을 보내게 됩니다.
해당 방식의 장점은 `Authorization Server`로 부터 받는 `Token`이 `Back`에만 존재하기 때문에 중간에 탈취 당하는 것을 방지할 수 있습니다.

또한, `Rest API`의 맞게끔 요청에 대한 응답을 내려주는 흐름이 됩니다.

### 코드

**SecurityConfig** -> 앞서 작성한 코드를 다 지워줍니다.

**OAuth2Controller**
```
@GetMapping
public ResponseEntity<?> login(@PathVariable("socialType") String socialType, @RequestParam("code") String code,
                                   HttpServletResponse response) throws JsonProcessingException {
    LoginResponse loginResponse = oAuth2Service.login(SocialType.getSocialType(socialType), code);
    CodeType successLogin = CodeType.SUCCESS_LOGIN;

    return new ResponseEntity<>(Response.create(successLogin, loginResponse), successLogin.getHttpStatus());
}
```
`Authorization` 코드를 받기 위한 `Controller`입니다.
`socialType`으로 어떠한 서비스의 소셜 로그인인지 정의 받고, `code`로 `Authorization` 코드를 전달 받았습니다.

**OAuth2Service**
```
@Service
@RequiredArgsConstructor
public class OAuth2Service {
    private final ObjectMapper OBJECT_MAPPER = new ObjectMapper().configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,false);
    private final InMemoryClientRegistrationRepository inMemoryRepository;
    private final UserService userService;
    private final JwtFactory jwtFactory;
    private final JwtService jwtService;

    @Transactional
    public LoginResponse login(SocialType socialType, String authorizationCode) throws JsonProcessingException {
        OAuth2UserInfoRequest userInfo = oAuthDance(socialType, authorizationCode);
        User user = userService.saveOrUpdate(user, userInfo);
        return createLoginResponse(user);
    }

    private OAuth2UserInfoRequest oAuthDance(SocialType socialType, String authorizationCode) throws JsonProcessingException {
        ClientRegistration type = inMemoryRepository.findByRegistrationId(socialType.name().toLowerCase());
        OAuth2TokenRequest oAuth2Token = getToken(type, authorizationCode);

        return getUserProfile(socialType, oAuth2Token, type);
    }

    private OAuth2TokenRequest getToken(ClientRegistration type, String authorizationCode) throws JsonProcessingException {
        HttpHeaders headers = new HttpHeaders();
        headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");

        HttpEntity request =
                new HttpEntity<>(tokenRequest(authorizationCode, type), headers);

        RestTemplate restTemplate = new RestTemplate();
        String responseBody;
        try {
            responseBody = restTemplate.exchange(
                    type.getProviderDetails().getTokenUri(),
                    HttpMethod.POST,
                    request,
                    String.class
            ).getBody();
        } catch (HttpStatusCodeException e) {
            throw new CustomException(CodeType.EXPIRE_AUTH_CODE);
        }

        return OBJECT_MAPPER.readValue(responseBody, OAuth2TokenRequest.class);
    }

    private MultiValueMap<String, String> tokenRequest(String authorizationCode, ClientRegistration type) {
        MultiValueMap<String, String> formData = new LinkedMultiValueMap<>();
        formData.add("code", authorizationCode);
        formData.add("grant_type", "authorization_code");
        formData.add("redirection_uri", type.getRedirectUri());
        formData.add("client_secret", type.getClientSecret());
        formData.add("client_id", type.getClientId());
        return formData;
    }

    private OAuth2UserInfoRequest getUserProfile(SocialType socialType, OAuth2TokenRequest token, ClientRegistration type) throws JsonProcessingException {
        Map<String, Object> userAttributes = getUserAttributes(type, token);
        return OAuth2UserInfoFactory.getOAuth2UserInfo(socialType, userAttributes);
    }

    private Map<String, Object> getUserAttributes(ClientRegistration type, OAuth2TokenRequest token) throws JsonProcessingException {
        HttpHeaders headers = new HttpHeaders();
        headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");
        headers.add("Authorization", "Bearer " + token.getAccessToken());
        headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);

        HttpEntity request =
                new HttpEntity<>(null, headers);

        RestTemplate restTemplate = new RestTemplate();

        String responseBody = restTemplate.exchange(
                type.getProviderDetails().getUserInfoEndpoint().getUri(),
                HttpMethod.GET,
                request,
                String.class
        ).getBody();

        return OBJECT_MAPPER.readValue(responseBody,Map.class);
    }

    private RefreshToken createServerJwt(User user) {
        RefreshToken refreshToken = RefreshToken.builder().id(String.valueOf(user.getId()))
                .refreshToken(jwtFactory.createRefreshToken()).build();
        jwtService.saveRefreshToken(refreshToken);

        return refreshToken;
    }

    private LoginResponse createLoginResponse(User user) {
        return LoginResponse.create(user, jwtFactory.createAccessToken(String.valueOf(user.getId())),
                createServerJwt(user).getRefreshToken());
    }
}
```
코드가 많이 길어 하나씩 살펴 보겠습니다.

우선적으로 해야할 작업은 요청으로 넘어온 `Authorization` 코드를 통해 `Token`을 받아오는 작업입니다.
```
spring:  #application-oauth.yml
  security:
    oauth2:
      client:
        registration:
          kakao:
            client-name: Kakao
            client-id: ${KAKAO_CLIENT_ID}
            client-secret: ${KAKAO_CLIENT_SECRET}
            redirect-uri: ${KAKAO_REDIRECT_URI}
            authorization-grant-type: authorization_code
            client-authentication-method: POST
            scope:
              - profile_nickname
              - account_email
                    provider:
            provider:
              kakao:
                authorization-uri: https://kauth.kakao.com/oauth/authorize
                token-uri: https://kauth.kakao.com/oauth/token
                user-info-uri: https://kapi.kakao.com/v2/user/me
                user-name-attribute: id
```

```
private OAuth2UserInfoRequest oAuthDance(SocialType socialType, String authorizationCode) throws JsonProcessingException {
    ClientRegistration type = inMemoryRepository.findByRegistrationId(socialType.name().toLowerCase());
    OAuth2TokenRequest oAuth2Token = getToken(type, authorizationCode);

	return getUserProfile(socialType, oAuth2Token, type);
}
```
해당 작업을 수행하기 위해선 `inMemoryRepository`에 저장되어 있는 해당 소셜의 정보를 받아옵니다. `yml, properties`로 데이터 주입을 받습니다.

```
private OAuth2TokenRequest getToken(ClientRegistration type, String authorizationCode) throws JsonProcessingException {
    HttpHeaders headers = new HttpHeaders();
    headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");

    HttpEntity request =
            new HttpEntity<>(tokenRequest(authorizationCode, type), headers);

    RestTemplate restTemplate = new RestTemplate();
    String responseBody;
    try {
        responseBody = restTemplate.exchange(
                type.getProviderDetails().getTokenUri(),
                HttpMethod.POST,
                request,
                String.class
        ).getBody();
    } catch (HttpStatusCodeException e) {
        throw new CustomException(CodeType.EXPIRE_AUTH_CODE);
    }

    return OBJECT_MAPPER.readValue(responseBody, OAuth2TokenRequest.class);
}
```
`Resource Server` 통신은 `RestTemplate` 로 진행했습니다.
`Authorization` 코드는 1회성이므로 만료된 코드로 요청을 보낼 시 `try-catch`로 예외를 추가 해주었습니다.

```
private OAuth2UserInfoRequest getUserProfile(SocialType socialType, OAuth2TokenRequest token, ClientRegistration type) throws JsonProcessingException {
    Map<String, Object> userAttributes = getUserAttributes(type, token);
    return OAuth2UserInfoFactory.getOAuth2UserInfo(socialType, userAttributes);
}

private Map<String, Object> getUserAttributes(ClientRegistration type, OAuth2TokenRequest token) throws JsonProcessingException {
    HttpHeaders headers = new HttpHeaders();
    headers.add("Content-type", "application/x-www-form-urlencoded;charset=utf-8");
    headers.add("Authorization", "Bearer " + token.getAccessToken());
    headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);

    HttpEntity request =
            new HttpEntity<>(null, headers);

    RestTemplate restTemplate = new RestTemplate();

    String responseBody = restTemplate.exchange(
            type.getProviderDetails().getUserInfoEndpoint().getUri(),
            HttpMethod.GET,
            request,
            String.class
    ).getBody();

    return OBJECT_MAPPER.readValue(responseBody,Map.class);
}
```
받아온 `Token`을 통해 `yml`에서 주입 받은 `user-info-uri`로 요청을 보냅니다.

이 후, `Back`은 유저 정보를 저장 혹은 업데이트를 진행하고 JWT를 발급하며 `Controller`로 들어온 요청에 대한 응답을 내려줍니다.

## Reference
[Spring Security + OAuth 2.0 + JWT](https://velog.io/@sophia5460/Spring-Boot-OAuth-2.0-JWT#%EC%9D%B8%EC%A6%9Dauthentication)

[Oauth 카카오 로그인 + Spring Boot + JWT 로그인 구현](https://velog.io/@do-hoon/Oauth-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8-Spring-Boot-JWT-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%841)