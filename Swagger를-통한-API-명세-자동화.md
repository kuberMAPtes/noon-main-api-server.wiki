## Swagger란?
Swagger는 API 구조를 문서화하는 방법에 대해 기술한 명세(Specification)이다.
Swagger를 통해:
- API가 어떤 operations를 지원하는지 정의할 수 있다.
- 어떤 파라미터(Query Parameter, Path Parameter, Request Body)가 필요하고, 어떤 형식(Representation)의 데이터(Resource)를 리턴하는지 정의할 수 있다.
- API가 Authorization이 필요한지 정의할 수 있다.
- API를 활용하기 위해 필요한 라이선스를 정의할 수 있다.

Swagger 2.0 버전부터 Open API Specification (OAS)라는 이름을 사용하지만, Swagger라는 이름도 여전히 통용된다.

Swagger를 통해 API를 명세화할 때, 보통 YAML 형식으로 작성하지만, Spring Boot에 SpringDoc 라이브러리를 추가함으로써 코드에서 자동화할 수 있다.

## 설정

다음 Dependency를 추가한다.
```
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.0.2</version>
</dependency>
```

이것만 추가해도 Swagger UI를 사용할 수 있다.

```http://localhost:8080/swagger-ui/index.html```로 접속

![image](https://github.com/kuberMAPtes/noon-main-api-server/assets/60085941/9ae9c684-6350-4cbd-affd-490168559022)

## 문서 작성
Swagger 라이브러리를 추가하기만 해도 API 서버에 어떤 API가 있는지 확인할 수 있지만, 어노테이션을 사용해 더 구체적인 API 명세서를 작성할 수 있다.

### 샘플 코드
```java
package com.kube.noon.setting.controller;

import com.kube.noon.common.validator.IllegalServiceCallException;
import com.kube.noon.common.validator.Problems;
import com.kube.noon.setting.dto.SettingDto;
import com.kube.noon.setting.service.SettingService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@Tag(name = "Setting", description = "사용자 환경설정 API")
@RestController
@RequestMapping("/setting")
@RequiredArgsConstructor
public class SettingRestController {
    private final SettingService settingService;

    @Operation(summary = "회원 환경설정 업데이트", description = "회원의 환경설정을 업데이트합니다.")
    @ApiResponses({
            @ApiResponse(
                    responseCode = "200",
                    description = "업데이트 성공"
            ),
            @ApiResponse(
                    responseCode = "400",
                    description = "유효하지 않은 파라미터"
            )
    })
    @PostMapping("/updateSetting/{memberId}")
    public ResponseEntity<Problems> updateSetting(@PathVariable("memberId") String memberId,
                                                  @RequestBody SettingDto requestDto) {
        try {
            this.settingService.updateSetting(memberId, requestDto);
            return new ResponseEntity<>(HttpStatus.OK);
        } catch (IllegalServiceCallException e) {
            return new ResponseEntity<>(e.getProblems(), HttpStatus.BAD_REQUEST);
        }
    }

    @Operation(summary = "회원 환경설정 조회", description = "회원의 환경설정을 조회합니다.")
    @ApiResponses({
            @ApiResponse(
                    responseCode = "200",
                    description = "회원 환경설정 정보 조회"
            ),
            @ApiResponse(
                    responseCode = "400",
                    description = "유효하지 않은 파라미터"
            )
    })
    @GetMapping("/getSetting/{memberId}")
    public ResponseEntity<Object> getSetting(@PathVariable("memberId") String memberId) {
        try {
            return new ResponseEntity<>(this.settingService.findSettingOfMember(memberId), HttpStatus.OK);
        } catch (IllegalServiceCallException e) {
            return new ResponseEntity<>(e.getProblems(), HttpStatus.BAD_REQUEST);
        }
    }
}
```

### 설명
1. ```@Tag```
특정 서브시스템의 이름과 전반적인 설명을 기술할 수 있다.

2. ```@Operation```
특정 operation에 대한 요약과 설명을 기술할 수 있다.

3. ```@ApiResponse```
특정 operation이 리턴하는 response에 대해 HTTP Status Code와 설명을 기술할 수 있다.

4. ```@ApiResponses```
특정 operation이 리턴할 수 있는 response가 둘 이상일 경우, ```@ApiResponse```를 묶어줄 수 있다.

