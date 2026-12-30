# Python Day 6 학습 내용 정리: 함수

- 다루는 범위
  - 함수 정의와 호출, 매개변수와 인수, `return`
  - 기본값, 키워드 인수, `*args`, `**kwargs`
  - 타입 힌트, docstring, LEGB 규칙, 함수 조합
  - `lambda`, `key` 매개변수, `map()`, `filter()`, 데코레이터

**목차**

- [학습 목표 개념](#학습-목표-개념)
- [헷갈리기 쉬운 개념](#헷갈리기-쉬운-개념)
- [더 알아보기](#더-알아보기)
- [심화 학습 추천](#심화-학습-추천)

---

## 학습 목표 개념

### 함수 정의와 호출

- 함수: 자주 쓰는 코드를 하나로 묶어 이름을 붙인 것
  - 쓰는 이유: 같은 코드를 복사하면 기준이 바뀔 때 모두 찾아 고쳐야 하지만, 함수로 만들면 한 곳만 고치면 됨
- 함수를 이루는 요소
  - `def`: 함수 정의를 시작하는 키워드
  - 함수 이름: 하는 일이 드러나도록 보통 동사로 시작함 (`calculate_bmi`)
  - 매개변수: 함수가 받을 값을 담는 변수
  - `return`: 결과를 호출한 곳으로 돌려주는 명령

  ```python
  def calculate_bmi(weight, height):   # 정의: 함수를 등록함
      return weight / height ** 2

  print(round(calculate_bmi(70, 1.75), 1))   # 호출: 함수를 실행함 → 22.9
  ```

- 함수는 정의만으로는 본문이 실행되지 않으므로, 실행하려면 정의한 뒤에 괄호를 붙여 호출해야 한다.
- `pass`: 아무 일도 하지 않고 블록의 자리를 채우는 명령
  - 쓰는 이유: 함수나 `if`문의 본문을 비워 두면 에러가 남

### 매개변수와 인수

- 매개변수(parameter): 함수를 정의할 때 괄호 안에 쓰는 변수
- 인수(argument): 함수를 호출할 때 넣는 실제 값
- 인수를 전달하는 방법
  - 위치 인수: 매개변수가 적힌 순서대로 전달됨
  - 키워드 인수: 매개변수 이름을 적어 전달하므로 순서를 바꿀 수 있음

  ```python
  def total_water(cups, ml=200):   # ml: 기본값이 있는 매개변수
      return cups * ml

  print(total_water(8))                # → 1600  (ml은 기본값 사용)
  print(total_water(5, 300))           # → 1500  (위치 인수)
  print(total_water(ml=500, cups=3))   # → 1500  (키워드 인수)
  ```

- 기본값: 인수를 생략했을 때 대신 쓰는 값
- 순서에 관한 문법 규칙
  - 정의할 때: 기본값이 있는 매개변수는 기본값이 없는 매개변수 뒤에 써야 함
  - 호출할 때: 키워드 인수는 위치 인수 뒤에 써야 함
  - 어긴 경우: `SyntaxError`가 남

### 개수가 자유로운 인수

- `*args`: 위치 인수를 몇 개든 받아 튜플로 모으는 매개변수
- `**kwargs`: `이름=값` 형태의 인수를 몇 개든 받아 딕셔너리로 모으는 매개변수
  - `args`와 `kwargs`는 관습으로 쓰는 이름이고, 기능을 정하는 것은 별표임

  ```python
  def mean_bp(*args):
      return sum(args) / len(args)

  def show_labs(**kwargs):
      return kwargs

  print(mean_bp(118, 122, 126, 130))    # → 124.0
  print(show_labs(WBC=12.3, Hb=13.0))   # → {'WBC': 12.3, 'Hb': 13.0}
  ```

### return

- `return`: 값을 호출한 곳으로 돌려주고 함수를 끝내는 명령
  - 뒤에 남은 코드는 실행되지 않으므로 `else` 없이도 결과를 나눌 수 있음

  ```python
  def check_temp(temp):
      if temp >= 38:
          return "발열"   # 여기서 함수가 끝남
      return "정상"       # 위의 return을 만나지 않았을 때만 실행

  print(check_temp(39), check_temp(36.5))   # → 발열 정상
  ```

- 값을 쉼표로 나열해 돌려주면 하나의 튜플이 되고, 언패킹으로 나누어 받을 수 있다.

  ```python
  def glucose_summary(values):
      low, high = min(values), max(values)
      return low, high, high - low

  low, high, swing = glucose_summary([132, 68, 185, 97])
  print(low, high, swing)   # → 68 185 117
  ```

### 타입 힌트와 docstring

- 타입 힌트: 매개변수와 반환값의 자료형을 적어 두는 표시
  - 쓰는 이유: 함수의 첫 줄만 읽고 넣을 값과 받을 값을 알 수 있고, 편집기가 자동 완성과 경고에 활용함
- docstring: 함수 본문의 첫 줄에 적는 설명 문자열
  - 확인 방법: `help(함수이름)`
  - 적을 내용: 하는 일, 매개변수의 뜻과 단위, 반환값

  ```python
  def calculate_bmi(weight: float, height: float) -> float:
      """체질량지수(BMI)를 계산한다.

      weight: 체중 (kg)
      height: 키 (m)
      반환: BMI (kg/m²)
      """
      return weight / height ** 2
  ```

- 자주 쓰는 타입 힌트

  | 표기 | 뜻 |
  |---|---|
  | `list[int]` | 정수가 들어 있는 리스트 |
  | `dict[str, float]` | 키는 문자열, 값은 실수인 딕셔너리 |
  | `tuple[int, int]` | 정수 2개짜리 튜플 |
  | `str \| None` | 문자열 또는 `None` |
  | `-> None` | 돌려주는 값이 없음 |

### 변수의 범위와 LEGB 규칙

- LEGB 규칙: 변수 이름을 안쪽 범위부터 바깥쪽 범위로 찾는 순서

  | 순서 | 범위 | 뜻 |
  |---|---|---|
  | 1 | Local (지역) | 지금 실행 중인 함수 안 |
  | 2 | Enclosing (감싸는 함수) | 함수 안에 함수가 있을 때 바깥쪽 함수 안 |
  | 3 | Global (전역) | 파일의 가장 바깥 |
  | 4 | Built-in (내장) | Python이 미리 만들어 둔 이름 |

  ```python
  a = 10
  b = 20

  def outer():
      b = 200
      def inner():
          a = 1
          print("inner:", a, b)   # a는 지역, b는 감싸는 함수에서 찾음
      inner()
      print("outer:", a, b)       # a는 전역, b는 지역에서 찾음

  outer()
  print("global:", a, b)
  # → inner: 1 200
  # → outer: 10 200
  # → global: 10 20
  ```

- 끝까지 찾지 못하면 `NameError`가 난다.
- 함수 안에서 만든 변수는 밖에서 쓸 수 없으므로, 결과를 밖에서 쓰려면 `return`으로 돌려주어야 한다.

### 함수 조합

- 함수 조합: 작은 함수를 만들고 다른 함수 안에서 불러 쓰는 방식
  - 계산 함수: 값을 구함
  - 판정 함수: 값을 등급으로 바꿈
  - 보고 함수: 두 함수를 불러 결과를 문장으로 만듦

  ```python
  def bmi(weight, height):
      return weight / height ** 2

  def classify_bmi(value):
      return "비만" if value >= 25 else "비만 아님"

  def bmi_report(name, weight, height):
      value = bmi(weight, height)
      return f"{name}: BMI {value:.1f} ({classify_bmi(value)})"

  print(bmi_report("김철수", 82, 1.75))   # → 김철수: BMI 26.8 (비만)
  ```

### lambda와 key

- `lambda`: 이름 없이 한 줄로 만드는 함수
  - 형태: `lambda 매개변수: 돌려줄 값`
  - `return`을 쓰지 않아도 콜론 뒤의 값이 반환됨
  - 여러 줄이 필요한 작업에는 `def`가 알맞음
- `key`: `sorted()`, `max()`, `min()`이 요소를 비교할 기준을 정하는 매개변수
  - 요소를 하나씩 `key` 함수에 넣고, 돌려받은 값끼리 비교함
  - 결과로는 비교에 쓴 값이 아니라 원본 요소를 돌려줌

  ```python
  patients = [{"name": "김철수", "age": 72}, {"name": "홍길동", "age": 29}]

  by_age = sorted(patients, key=lambda p: p["age"])
  youngest = min(patients, key=lambda p: p["age"])
  print([p["name"] for p in by_age])   # → ['홍길동', '김철수']
  print(youngest)                      # → {'name': '홍길동', 'age': 29}
  ```

- `map()`: 모든 값에 함수를 적용하는 내장함수
- `filter()`: 함수의 결과가 참인 값만 골라내는 내장함수
- `map()`과 `filter()`로 하는 일은 리스트 컴프리헨션으로도 할 수 있다.

  ```python
  numbers = [1, 2, 3, 4]
  print(list(map(lambda n: n * 2, numbers)))           # → [2, 4, 6, 8]
  print([n * 2 for n in numbers])                      # → [2, 4, 6, 8]
  print(list(filter(lambda n: n % 2 == 0, numbers)))   # → [2, 4]
  print([n for n in numbers if n % 2 == 0])            # → [2, 4]
  ```

### 데코레이터

- 데코레이터: 함수를 받아 앞뒤에 기능을 덧붙인 새 함수를 돌려주는 함수
  - 원래 함수의 코드는 바꾸지 않음
  - 함수도 값처럼 변수에 담거나 인수로 넘길 수 있어서 가능함

  ```python
  def announce(func):       # 꾸밀 함수를 받음
      def wrapper():        # 기능을 덧붙인 새 함수
          print("시작")
          func()            # 원래 함수 실행
          print("끝")
      return wrapper        # 새 함수를 돌려줌

  @announce                 # greet = announce(greet)와 같음
  def greet():
      print("안녕하세요!")

  greet()
  # → 시작
  # → 안녕하세요!
  # → 끝
  ```

---

## 헷갈리기 쉬운 개념

### 한눈에 비교하기

| 개념 | 헷갈리는 지점 | 코드 → 결과 |
|---|---|---|
| 함수와 호출 | 괄호가 없으면 함수 자체를 가리킴 | `len` → `<built-in function len>`, `len("ab")` → `2` |
| `return`이 없는 함수 | 에러가 아니라 `None`을 돌려줌 | `print(print("a"))` → `a`, `None` |
| 타입 힌트 | 자료형을 강제하지 않음 | `def add(a: int, b: int)`에 `add("3", "5")` → `'35'` |
| `map()` 출력 | 그대로 출력하면 값이 보이지 않음 | `print(map(str, [1]))` → `<map object at 0x...>` |
| `max()`와 딕셔너리 | 값이 아니라 키를 비교함 | `max({"a": 9, "b": 1})` → `'b'` |
| `key`에 넘기는 함수 | 호출하지 않고 함수 자체를 넘김 | `sorted(["bb", "a"], key=len)` → `['a', 'bb']` |

### print와 return

- `print()`는 값을 화면에 보여 주기만 하므로, 결과를 변수에 저장하거나 다음 계산에 쓰려면 `return`으로 돌려주어야 한다.

  ```python
  def add_print(a, b):
      print(a + b)

  def add_return(a, b):
      return a + b

  result1 = add_print(1, 1)    # → 2
  result2 = add_return(2, 2)   # 화면에 출력되는 것이 없음
  print(result1, result2)      # → None 4
  ```

### 함수 안에서 전역 변수에 대입할 때

- 함수 안에서 대입한 이름은 지역 변수가 되므로, 전역 변수를 바꾸려면 값을 인수로 받고 결과를 `return`으로 돌려받아 다시 할당해야 한다.
  - 대입만 한 경우: 같은 이름의 지역 변수가 새로 생기고 전역 변수는 그대로임
  - 읽은 뒤 대입한 경우: 지역 변수에 값이 없는 상태에서 읽으려고 해 `UnboundLocalError`가 남
  - `global` 키워드: 전역 변수를 직접 바꿀 수 있지만, 값이 어디서 바뀌었는지 찾기 어려워 권장되지 않음

  ```python
  count = 0

  def add_wrong():
      count = count + 1    # 호출하면 UnboundLocalError
      return count

  def add_right(count):    # 값을 인수로 받음
      return count + 1

  count = add_right(count)
  print(count)   # → 1
  ```

### 내장함수 이름을 변수로 쓰는 실수

- 전역 범위를 내장 범위보다 먼저 찾으므로, 내장함수 이름을 변수 이름으로 쓰면 안 된다.
  - 이미 덮어쓴 경우: `del`로 변수를 지우면 내장함수를 다시 쓸 수 있음

  ```python
  max = 100
  # max([10, 20])         → TypeError: 'int' object is not callable
  del max
  print(max([10, 20]))   # → 20
  ```

### 기본값으로 리스트를 쓰는 실수

- 기본값은 함수를 정의할 때 한 번만 만들어지므로, 호출할 때마다 새 리스트가 필요하면 기본값을 `None`으로 두고 함수 안에서 만들어야 한다.

  ```python
  def add_wrong(name, names=[]):     # 모든 호출이 같은 리스트를 씀
      names.append(name)
      return names

  def add_right(name, names=None):
      if names is None:
          names = []                 # 호출할 때마다 새로 만듦
      names.append(name)
      return names

  add_wrong("민준")
  print(add_wrong("영희"))   # → ['민준', '영희']
  add_right("민준")
  print(add_right("영희"))   # → ['영희']
  ```

### 인수와 반환값이 있는 함수를 꾸밀 때

- `wrapper()`가 인수를 받지 않으면 인수가 있는 함수를 꾸몄을 때 `TypeError`가 나므로, 여러 함수에 쓰려면 `*args`와 `**kwargs`로 받아 그대로 넘겨야 한다.
  - 반환값: `wrapper()`가 돌려주지 않으면 원래 함수의 결과가 사라지고 `None`이 됨

  ```python
  def announce(func):
      def wrapper(*args, **kwargs):          # 어떤 인수든 받음
          print("계산 시작")
          result = func(*args, **kwargs)     # 받은 인수를 그대로 넘김
          return result                      # 원래 결과를 돌려줌
      return wrapper

  @announce
  def add(a, b):
      return a + b

  print(add(3, b=5))
  # → 계산 시작
  # → 8
  ```

---

## 더 알아보기

### 인수를 다루는 문법

- 인수 언패킹: 호출할 때 `*`나 `**`를 붙여 묶인 값을 여러 인수로 풀어 넣는 문법
  - 정의할 때의 별표: 여러 인수를 하나로 모음
  - 호출할 때의 별표: 묶인 값을 여러 인수로 풂

  ```python
  def bmi(weight, height):
      return round(weight / height ** 2, 1)

  print(bmi(*[70, 1.75]))                         # → 22.9
  print(bmi(**{"height": 1.75, "weight": 70}))    # → 22.9
  ```

- 키워드 전용 매개변수: `*` 뒤에 적어 이름으로만 넣을 수 있게 한 매개변수
  - 예: `min(iterable, *, key=None)`에서 `key`는 `key=함수` 형태로만 넣을 수 있음
- `default`: 비어 있는 자료를 넣었을 때 `min()`, `max()`가 대신 돌려줄 값을 정하는 매개변수

  ```python
  print(min([], default="기록 없음"))   # → 기록 없음
  ```

### 함수와 관련된 개념

- 고차 함수: 함수를 인수로 받거나 함수를 돌려주는 함수
  - 예: `sorted()`, `map()`, `filter()`, 데코레이터
- 클로저: 감싸는 함수가 끝난 뒤에도 그 함수의 변수를 기억하는 안쪽 함수
  - 데코레이터와의 관계: `wrapper()`가 `func`를 기억하므로 나중에 원래 함수를 호출할 수 있음

  ```python
  def make_checker(threshold):
      def check(temp):
          return temp >= threshold   # threshold를 기억함
      return check

  is_fever = make_checker(38.0)
  print(is_fever(38.5))   # → True
  ```

- `functools.wraps()`: 꾸민 함수가 원래 함수의 이름과 docstring을 유지하게 하는 데코레이터
  - 쓰지 않은 경우: 꾸민 함수의 이름이 `wrapper`로 보임

### 계산과 선택

- argmax: 값이 가장 큰 항목의 위치나 이름을 찾는 연산
  - 분류 AI: 진단별 확률 중 가장 높은 진단을 최종 예측으로 고름

  ```python
  probs = {"정상": 0.08, "폐렴": 0.71, "결핵": 0.21}
  print(max(probs, key=lambda k: probs[k]))   # → 폐렴
  ```

- 불리언 덧셈: `True`를 1, `False`를 0으로 계산하는 방식
  - 만족한 조건의 개수를 셀 때 쓸 수 있음

  ```python
  rr, gcs, sbp = 26, 15, 92
  print((rr >= 22) + (gcs < 15) + (sbp <= 100))   # → 2
  ```

- 전처리 파이프라인: 데이터를 모델에 넣기 전에 거치는 처리를 순서대로 이은 구조
  - 영상 AI의 예: 불러오기, 자르기, 크기 맞추기, 정규화를 각각 함수로 만들어 차례로 호출함

### 의료 용어

- 평균 동맥압(MAP): 심장이 한 번 뛰는 동안의 평균 혈압
  - 계산식: 이완기 혈압 + (수축기 혈압 - 이완기 혈압) / 3
- 쇼크 지수: 맥박을 수축기 혈압으로 나눈 값
- qSOFA: 감염 환자의 위험도를 호흡수, 의식 수준, 수축기 혈압으로 빠르게 평가하는 점수
- 크레아티닌 청소율: 콩팥이 노폐물을 걸러 내는 능력을 나타내는 값
- 기초대사량: 가만히 있어도 하루에 쓰는 열량

---

## 심화 학습 추천

### 1. 정적 타입 검사

- 정적 타입 검사: 코드를 실행하지 않고 타입 힌트와 실제 사용이 맞는지 확인하는 방법
  - 도구: mypy, Pyright
  - 타입 힌트와의 관계: Python은 실행할 때 타입 힌트를 검사하지 않으므로, 별도의 도구가 대신 확인함
  - 배우는 이유: 문자열을 숫자 자리에 넣는 실수를 실행하기 전에 찾을 수 있음
  - 실제 사례: 2019년 Dropbox는 mypy로 약 400만 줄의 Python 코드에 타입 검사를 적용한 과정을 공개함

  ```python
  def add(a: int, b: int) -> int:
      return a + b

  print(add("3", "5"))   # → 35  (실행은 되지만 mypy는 자료형이 다르다고 알려 줌)
  ```

### 2. 단위 테스트

- 단위 테스트: 함수 하나에 정해진 값을 넣어 예상한 결과가 나오는지 자동으로 확인하는 코드
  - 도구: pytest, 표준 라이브러리 `unittest`
  - `return`과의 관계: 결과를 돌려주는 함수는 예상값과 바로 비교할 수 있어 테스트하기 쉬움
  - 배우는 이유: 함수를 고친 뒤에도 기존 결과가 그대로인지 바로 확인할 수 있음
  - 실제 사례: 1999년 NASA의 화성 기후 궤도선은 지상 소프트웨어가 추진력 자료를 미터법(N·s)이 아닌 야드파운드법(lbf·s) 단위로 내보내 궤도 계산이 틀어지면서 유실되었고, 조사위원회는 이 오류를 검증 과정에서 잡지 못한 점도 지적함

  ```python
  def calculate_map(sbp, dbp):
      return dbp + (sbp - dbp) / 3

  def test_calculate_map():                          # pytest는 test_로 시작하는 함수를 실행함
      assert round(calculate_map(120, 80), 1) == 93.3   # assert: 거짓이면 에러를 냄

  test_calculate_map()   # 결과가 맞으면 아무것도 출력되지 않음
  ```

### 3. 캐싱

- 캐싱: 한 번 구한 결과를 저장해 두고 같은 요청이 오면 다시 쓰는 방식
  - `functools.cache()`: 인수별 결과를 저장하는 데코레이터 (Python 3.9부터)
  - 알맞은 함수: 같은 인수를 넣으면 항상 같은 결과를 돌려주는 함수
  - 주의점: 원본 데이터가 바뀌어도 저장된 옛 결과를 돌려줄 수 있음
  - 배우는 이유: 오래 걸리는 계산이나 모델 불러오기를 반복하지 않아 프로그램이 빨라짐
  - 실제 사례: 2010년 Facebook은 잘못된 설정값을 자동으로 확인해 바로잡는 시스템이 캐시와 관련된 문제를 오히려 키워 약 2시간 30분 동안 접속 장애를 겪음

  ```python
  from functools import cache   # 표준 라이브러리에서 cache를 불러옴

  @cache
  def square(x):
      print("계산함")
      return x ** 2

  print(square(5), square(5))   # 두 번째 호출은 저장된 결과를 씀
  # → 계산함
  # → 25 25
  ```
