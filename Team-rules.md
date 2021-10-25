# 의사소통 규칙

- 수면 및 예고된 휴식시간 외에 디스코드 항시 접속
- 소통 전에 merge 금지 (merge 모두 같이 진행

# 휴식 규칙

- 최대한 각자 재량 껏
- 장시간 휴식 시 미리 알려주기 (시간 단위)

# Branch Name

- hyphen-case
- 브랜치 이름으로 무엇을 구현했는지 직관적으로 알 수 있는 작명
- 이름 형식

# Commit Message

```
1. 영문 기준 50자 이내로 적어주세요.
2. 첫글자를 대문자로 적어주세요.
3. `.` 는 금지합니다.
4. 명령어로 작성합니다.
```

# Pull Request

**PR 제목**

```
[Client] add / edit / rm : 기능 키워드 (ex. 로그인 구현)

```

PR 본문**

```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feature/login -> dev

### 변경 사항
ex)

### 테스트 결과
ex)

```

# Lint

1. 탭 사이즈 : 2
- **Use 2 spaces** for indentation.
    
    eslint: `[indent](<http://eslint.org/docs/rules/indent>)`
    
    ```
    function hello (name) {
      console.log('hi', name)
    }
    
    ```
    
1. 따옴표 : ' ' (홀따옴표 사용)
- **Use single quotes for strings** except to avoid escaping.
    
    eslint: `[quotes](<http://eslint.org/docs/rules/quotes>)`
    
    ```
    console.log('hello there')    // ✓ ok
    console.log("hello there")    // ✗ avoid
    console.log(`hello there`)    // ✗ avoid
    
    $("<div class='box'>")        // ✓ ok
    console.log(`hello ${name}`)  // ✓ ok
    
    ```
    
1. var 선언 사용 금지

```
function myFunction () {
  var result = something()   // ✗ avoid
}

```

1. 키워드 뒤 한칸 띄어쓰기
- **Add a space after keywords.**
    
    eslint: `[keyword-spacing](<http://eslint.org/docs/rules/keyword-spacing>)`
    

```
if (condition) { ... }   // ✓ ok

```

1. 비교연산자 `===` 사용
- **Always use** instead of `==`.Exception: `obj == null` is allowed to check for `null || undefined`.
    
    eslint: `[eqeqeq](<http://eslint.org/docs/rules/eqeqeq>)`
    

```
if (name === 'John')   // ✓ ok
if (name == 'John')    // ✗ avoid

```

```
if (name !== 'John')   // ✓ ok
if (name != 'John')

```

1. else 구분
- **Keep else statements** on the same line as their curly braces.
    
    eslint: `[brace-style](<http://eslint.org/docs/rules/brace-style>)`
    

```
// ✓ ok
if (condition) {
  // ...
} else {
  // ...
}

```

1. 중괄호 사용 유무

For multi-line if statements, use curly braces.

```
// ✓ ok
if (options.quiet !== true) console.log('done')

// ✓ ok
if (options.quiet !== true) {
  console.log('done')
}

```

1. 불필요한 blank line 제거
- **Multiple blank lines not allowed.**

eslint: `[no-multiple-empty-lines](<http://eslint.org/docs/rules/no-multiple-empty-lines>)`

```
// ✓ ok
var value = 'hello world'
console.log(value)

```

1. 삼항 연산자

**For the ternary operator** in a multi-line setting, place `?` and `:` on their own lines.

eslint: `[operator-linebreak](<http://eslint.org/docs/rules/operator-linebreak>)`

```
// ✓ ok
var location = env.development ? 'localhost' : 'www.api.com'

// ✓ ok
var location = env.development
  ? 'localhost'
  : 'www.api.com'

```

1. 안쓰는 변수는 선언, import 하지 않기
2. 선언은 한번씩
- **For var declarations,** write each declaration in its own statement.
    
    eslint: `[one-var](<http://eslint.org/docs/rules/one-var>)`
    

```
// ✓ ok
var silent = true
var verbose = true

```

1. 괄호 사이 공간
- eslint: `[block-spacing](<http://eslint.org/docs/rules/block-spacing>)`

```
  function foo () {return true}    // ✗ avoid
  function foo () { return true }  // ✓ ok

```

1. 변수와 함수엔 `[camelcase](<http://eslint.org/docs/rules/camelcase>)`
- eslint: `[camelcase](<http://eslint.org/docs/rules/camelcase>)`

```
  function my_function () { }    // ✗ avoid
  function myFunction () { }     // ✓ ok

  var my_var = 'hello'           // ✗ avoid
  var myVar = 'hello'            // ✓ ok

```

1. 불필요한 **Commas 제거**
- **Commas must be placed at the end of the current line.**
    
    eslint: `[comma-style](<http://eslint.org/docs/rules/comma-style>)`
    
    ```
      var obj = {
        foo: 'foo'
        ,bar: 'bar'   // ✗ avoid
      }
    
      var obj = {
        foo: 'foo',
        bar: 'bar'   // ✓ ok
      }
    
    ```
    
1. key-spacing
- **Add space between colon and value in key value pairs.**
    
    eslint: `[key-spacing](<http://eslint.org/docs/rules/key-spacing>)`
    
    ```
    var obj = { 'key' : 'value' }    // ✗ avoid
    var obj = { 'key' :'value' }     // ✗ avoid
    var obj = { 'key':'value' }      // ✗ avoid
    var obj = { 'key': 'value' }     // ✓ ok
    
    ```
    
1. dot-loaction
- **Dot should be on the same line as property.**
    
    eslint: `[dot-location](<http://eslint.org/docs/rules/dot-location>)`
    
    ```
      console.
        log('hello')  // ✗ avoid
    
      console
        .log('hello') // ✓ ok
    
    ```
    
1. import 규칙
- **Use a single import statement per module.**
    
    eslint: `[no-duplicate-imports](<http://eslint.org/docs/rules/no-duplicate-imports>)`
    
    ```
    import { myFunc1 } from 'module'
    import { myFunc2 } from 'module'          // ✗ avoid
    
    import { myFunc1, myFunc2 } from 'module' // ✓ ok
    
    ```
    
1. 변수 끝에 세미콜론 사용하지 않기

# Naming Convention

- Camel-case
    
    ㅁ 변수, 함수, 파일 이름
    
- Pascal-case
    
    ㅁ 컴포넌트 이름
    

# Version

- Node v14.18.0
- NPM v7.24.1