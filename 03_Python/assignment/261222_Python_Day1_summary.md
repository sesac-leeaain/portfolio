# Python Day 1 학습 내용 정리: 출력·변수·연산

- **원본**: `261222_Python_Day1_실습.ipynb`
- **범위**
  - 출력과 자료형
  - 변수와 할당
  - 산술 연산과 계산식
  - 에러 메시지 읽기
  - 데이터로서의 이미지

목차: [학습 목표 개념](#학습-목표-개념) · [헷갈리기 쉬운 개념](#헷갈리기-쉬운-개념) · [더 알아보기](#더-알아보기) · [심화 학습 추천](#심화-학습-추천)

---

## 학습 목표 개념

### 출력

- `print`: 값을 화면에 출력하는 함수

  ```python
  print("Hello, World!")         # → Hello, World!
  print("환자 체온:", 36.5, "도")  # → 환자 체온: 36.5 도
  print(10 / 4)                  # → 2.5
  ```

### 자료형

- 자료형: 값의 종류

  ```python
  type("김철수")   # → <class 'str'>
  type(45)         # → <class 'int'>
  type(36.8)       # → <class 'float'>
  type(True)       # → <class 'bool'>
  ```

- 예·아니오 같은 참·거짓 정보는 문자열이 아닌 `bool`로 저장한다.
  - 문자열은 비어 있지 않으면 내용과 상관없이 참으로 판별된다

  ```python
  bool("아니오")   # → True
  bool(False)      # → False
  ```

### 변수와 할당

- 변수: 값에 붙이는 이름
  - `=`: 오른쪽을 먼저 계산한 뒤 왼쪽 변수명에 연결한다
  - 재할당: 같은 이름에 새 값을 연결하며, 이전 값은 사라진다

  ```python
  temperature = 36.5
  temperature = 38.2
  temperature          # → 38.2

  age = 45
  age = age + 1
  age                  # → 46
  ```

- 변수 이름에는 규칙이 있다.
  - 사용 가능: 문자, 숫자, 밑줄 (`age`, `patient2`, `_step`)
  - 사용 불가: 숫자로 시작 (`2nd_day`), `-` 포함 (`body-weight`), 예약어 (`for`)
- 한 줄에 여러 변수 할당

  ```python
  name, age = "홍길동", 30   # 다중 할당 → name="홍길동", age=30
  a, b = 3000, 5000
  a, b = b, a                # 값 교환   → a=5000, b=3000
  x = y = 0                  # 연쇄 할당 → x=0, y=0
  ```

### 산술 연산과 계산식

- 공식을 변수와 연산자로 옮기고, 괄호로 계산 순서를 정한다.

  ```python
  weight, height = 64, 1.6
  bmi = weight / (height * height)
  round(bmi, 1)                      # → 25.0

  (5000 + 7000 + 9000) / 3           # → 7000.0
  ```

- 총액을 나눌 때는 한쪽만 비율로 계산하고, 나머지는 총액에서 뺀다.
  - 각각 비율로 계산: 소수점을 버린 오차가 쌓여 합계가 총액과 달라질 수 있다
  - 총액에서 빼서 계산: 합계가 항상 총액과 같다

  ```python
  total = 10001
  patient = int(total * 30 / 100)   # → 3000
  int(total * 70 / 100)             # → 7000  (합계 10000, 1원 부족)
  total - patient                   # → 7001  (합계 10001)
  ```

### 에러 메시지 읽기

- 에러 메시지: 에러의 종류, 원인, 발생 위치를 알려 주는 출력
  - 마지막 줄의 에러 종류와 원인을 먼저 읽고, 표시된 줄 번호에서 고친다
  - `SyntaxError`: 문법이 틀려 실행 전에 발견된 에러
  - `NameError`: 정의되지 않은 이름을 사용한 에러

  ```python
  print("안녕하세요)
  # → SyntaxError: unterminated string literal (detected at line 1)

  Print("안녕하세요")
  # → NameError: name 'Print' is not defined. Did you mean: 'print'?
  ```

### 데이터로서의 이미지

- 흑백 이미지: 픽셀 밝기 숫자로 된 2차원 격자
  - 0: 검정
  - 255: 흰색
  - 그 사이 값: 회색
  - 흉부 X-ray: 약 1024 × 1024 = 100만 개의 숫자

  ```python
  import matplotlib.pyplot as plt

  tiny = [[0, 255, 0],
          [255, 255, 255],
          [0, 255, 0]]          # 3×3 이미지: 흰색 십자 모양
  plt.imshow(tiny, cmap="gray")
  plt.show()
  ```

- 컴퓨터 비전: 이미지 속 숫자 배열을 분석해 사물이나 특징을 찾는 기술
  - 예: 흉부 X-ray에서 폐렴 의심 소견 찾기
- 이미지 분석에 쓰이는 Python 문법
  - 리스트: 이미지의 숫자 격자를 저장한다
  - 반복문: 픽셀 숫자를 하나씩 꺼내 확인한다
  - 함수: 밝기 조절처럼 반복되는 처리를 묶어 재사용한다

---

## 헷갈리기 쉬운 개념

| 개념 | 헷갈리는 지점 | 코드 → 결과 |
|---|---|---|
| `/` 나눗셈 | 나누어떨어지면 정수일 것 같음 | `40000 * 30 / 100` → `12000.0` |
| 연산 순서 | 뒤의 곱 전체로 나눌 것 같음 | `8 / 2 * 2` → `8.0` |
| `round` | 사사오입으로 생각함 | `round(2.5)` → `2`, `round(3.5)` → `4` |
| 실수 정밀도 | 계산이 정확할 것 같음 | `0.1 + 0.2 == 0.3` → `False` |
| 연쇄 할당 | 값이 각각 복사된다고 생각함 | `a = b = []; a.append(1); b` → `[1]` |
| 재할당 | 연결된 변수도 함께 바뀐다고 생각함 | `a = 1; b = a; a = 2; b` → `1` |
| 값 교환 | `a = b; b = a`처럼 차례로 대입된다고 생각함 | `a, b = 1, 2; a, b = b, a; a, b` → `(2, 1)` |
| `bool` | 숫자와 무관하다고 생각함 | `True + True` → `2` |

---

## 더 알아보기

- **`imshow` 자동 정규화**: 데이터의 최솟값부터 최댓값까지를 검정부터 흰색까지로 늘려 표시하는 기본 동작

  ```python
  plt.imshow([[0, 128]], cmap="gray")                     # 128이 흰색으로 표시
  plt.imshow([[0, 128]], cmap="gray", vmin=0, vmax=255)   # 128이 회색으로 표시
  ```

- **`imshow` 기본 색상표**: `viridis`
  - 흑백으로 보려면 `cmap="gray"`를 지정한다
- **거듭제곱 `**`**: 단항 `-`보다 먼저 계산되는 연산자

  ```python
  -2 ** 2      # → -4
  (-2) ** 2    # → 4
  ```

- **`print`의 `sep`·`end`**

  ```python
  print(2026, 12, 22, sep="-")   # → 2026-12-22
  print("A", end="")
  print("B")                     # → AB
  ```

- **이름 검사 함수**

  ```python
  import keyword

  "2nd_day".isidentifier()     # → False
  keyword.iskeyword("for")     # → True
  ```

- **소프트 키워드**: 특정 문맥에서만 키워드로 동작하는 단어
  - 변수 이름으로 쓸 수 있다

  ```python
  match = 1                        # 오류 없음
  keyword.iskeyword("match")       # → False
  keyword.issoftkeyword("match")   # → True
  ```

- **유니코드 변수명**

  ```python
  나이 = 45
  나이 + 1     # → 46
  ```

---

## 심화 학습 추천

### 1. Python 객체 모델과 가변성

- 객체 모델: 모든 값은 객체이고, 변수는 객체를 가리키는 이름이라는 구조
  - 불변 객체(`int`, `str`, `tuple`): 값을 바꾸면 새 객체가 만들어진다
  - 가변 객체(`list`, `dict`): 같은 객체를 직접 수정한다
  - 이 차이가 연쇄 할당, 함수 인자 전달, 복사(`copy`/`deepcopy`)의 동작을 결정한다

  ```python
  a = [1, 2]
  b = a            # 같은 객체를 가리킴
  b.append(3)
  a                # → [1, 2, 3]
  a is b           # → True
  ```

### 2. 부동소수점과 `decimal` 모듈

- 부동소수점: 실수를 IEEE 754 이진 근사값으로 저장하는 방식
  - 금액·비율 계산에서 작은 오차가 생길 수 있다
  - 정확한 십진 계산: `decimal.Decimal`
  - 실수끼리 비교: `math.isclose`

  ```python
  from decimal import Decimal
  import math

  0.1 + 0.2                          # → 0.30000000000000004
  Decimal("0.1") + Decimal("0.2")    # → Decimal('0.3')
  math.isclose(0.1 + 0.2, 0.3)       # → True
  ```

### 3. NumPy 배열과 이미지 데이터

- `ndarray`: 같은 자료형의 숫자를 격자로 저장하는 NumPy 배열
  - 이미지 같은 2차원 숫자 데이터를 실무에서 중첩 리스트 대신 다룬다
  - `shape`: 배열의 크기 (X-ray는 `(1024, 1024)` 수준)
  - `dtype`: 원소의 자료형 (이미지는 보통 `uint8`)
  - 브로드캐스팅: 반복문 없이 모든 원소를 한 번에 연산한다

  ```python
  import numpy as np

  img = np.array([[0, 255], [255, 0]], dtype=np.uint8)
  img.shape        # → (2, 2)
  img // 2         # → 모든 픽셀 밝기 절반: [[0, 127], [127, 0]]
  ```
