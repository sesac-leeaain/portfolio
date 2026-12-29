# Python Day 4 학습 내용 정리: 불리언·복사·조건문

- 다루는 범위
  - 불리언, 비교 연산자, 논리 연산자, Truthy와 Falsy
  - 가변 객체의 참조, 얕은 복사, 깊은 복사
  - `if`, `elif`, `else`, 중첩 `if`, `in`, 조건부 표현식
  - Day 5 반복문과 이어지는 내용: `.items()`, `enumerate()`, 언패킹할 때의 괄호

**목차**

- [학습 목표 개념](#학습-목표-개념)
- [헷갈리기 쉬운 개념](#헷갈리기-쉬운-개념)
- [더 알아보기](#더-알아보기)
- [심화 학습 추천](#심화-학습-추천)
- [확인 문제](#확인-문제)
- [나의 기록](#나의-기록)

---

## 학습 목표 개념

### 불리언과 비교 연산자

- 불리언(`bool`): `True`와 `False` 두 값만 가지는 자료형
  - 표기: 첫 글자만 대문자로 씀 (`true`, `TRUE`는 사용 불가)
- 비교 연산자: 두 값을 비교해 `True` 또는 `False`를 돌려주는 연산자
  - 종류: `==`, `!=`, `>`, `<`, `>=`, `<=`

  ```python
  temp = 38.6
  has_fever = temp >= 38.0   # 비교 결과를 변수에 저장
  print(has_fever)           # → True
  print("A+" != "O+")        # → True
  ```

- 범위 비교는 한 줄로 이어 쓸 수 있다.

  ```python
  wbc = 13.5
  print(4.0 <= wbc <= 10.0)   # → False  (정상 범위를 벗어남)
  ```

### 논리 연산자

- 논리 연산자: 참과 거짓을 조합하거나 뒤집는 연산자

  | 연산자 | 참이 되는 경우 | 예시 |
  |---|---|---|
  | `and` | 양쪽이 모두 참 | `True and False` → `False` |
  | `or` | 한쪽이라도 참 | `True or False` → `True` |
  | `not` | 뒤의 값이 거짓 | `not False` → `True` |

- 계산 순서: 비교 연산자, `not`, `and`, `or` 순

  ```python
  a, b, c = True, False, True
  print(not a or b)          # → False  ((not a) or b)
  print(a and b or c)        # → True   ((a and b) or c)
  print(not (a or b) and c)  # → False  ((not (a or b)) and c)
  ```

- `True`는 1, `False`는 0으로 계산되므로, 비교 결과를 더해 만족한 기준의 개수를 셀 수 있다.
  - 비교식의 괄호: `+`가 비교 연산자보다 먼저 계산되므로 각 비교식을 괄호로 감싸야 함

  ```python
  temp, hr, rr = 38.6, 112, 18
  count = (temp > 38.0) + (hr > 90) + (rr > 20)   # 1 + 1 + 0
  print(count)   # → 2
  ```

### Truthy와 Falsy

- Truthy: 조건 자리에서 참으로 취급되는 값
- Falsy: 조건 자리에서 거짓으로 취급되는 값
  - 숫자: `0`, `0.0`
  - 빈 자료형: `""`, `[]`, `()`, `{}`, `set()`
  - 값이 없음: `None`
- 조건 자리에 변수를 그대로 써서 값이 들어 있는지 확인할 수 있다.

  ```python
  allergies = ["페니실린", "조영제"]
  memo = ""

  if allergies:                 # 하나라도 들어 있으면 참
      print("알레르기 주의:", allergies)
  if not memo:                  # 비어 있으면 참
      print("메모 없음")
  # → 알레르기 주의: ['페니실린', '조영제']
  # → 메모 없음
  ```

### 참조와 복사

- 불변 객체: 값을 바꾸면 새 객체가 만들어져 원본이 바뀌지 않는 객체
  - 자료형: `int`, `float`, `str`, `bool`, `tuple`
- 가변 객체: 같은 객체 안의 내용을 바꿀 수 있는 객체
  - 자료형: `list`, `dict`, `set`
- `=`는 가변 객체를 복사하지 않으므로, 원본을 유지하면서 수정하려면 `.copy()`로 복사해야 한다.

  ```python
  original = [100, 150, 200]
  alias = original            # 같은 리스트를 가리킴
  alias[0] = 0
  print(original)             # → [0, 150, 200]  (원본도 바뀜)

  original = [100, 150, 200]
  work = original.copy()      # 새 리스트를 만듦
  work[0] = 0
  print(original)             # → [100, 150, 200]  (원본 유지)
  print(work)                 # → [0, 150, 200]
  ```

### if문

- `if`문: 조건이 참일 때만 블록을 실행하는 문법
- `if`문 작성 규칙
  - 조건: `if` 뒤에 참 또는 거짓으로 판단할 식을 씀
  - 콜론: 조건 끝에 `:`을 붙임
  - 들여쓰기: 실행할 코드를 스페이스 4칸 들여씀
- 들여쓴 줄만 `if`에 속하며, 들여쓰지 않은 줄은 조건과 관계없이 실행된다.

  ```python
  hr = 88
  if hr > 100:
      print("빈맥입니다.")             # 건너뜀
      print("심전도 검사를 권합니다.")   # 건너뜀
  print("맥박 측정 완료")
  # → 맥박 측정 완료
  ```

- 자주 만나는 에러

  | 원인 | 에러 |
  |---|---|
  | 콜론을 빠뜨림 | `SyntaxError: expected ':'` |
  | 블록을 들여쓰지 않음 | `IndentationError: expected an indented block` |
  | 같은 블록인데 더 들여씀 | `IndentationError: unexpected indent` |
  | 비교에 `=`를 씀 | `SyntaxError` |

### if-else와 elif

- `else`: 앞의 조건이 모두 거짓일 때 실행하는 블록
  - 조건을 쓰지 않음
- `elif`: 앞의 조건이 거짓일 때 다음 조건을 확인하는 블록
- `if-elif`는 처음으로 참인 블록 하나만 실행하고 끝난다.

  ```python
  egfr = 42
  if egfr >= 90:
      stage = "G1"
  elif egfr >= 60:
      stage = "G2"
  elif egfr >= 30:     # 처음으로 참이 되는 곳
      stage = "G3"
  elif egfr >= 15:     # 참이지만 확인하지 않음
      stage = "G4"
  else:
      stage = "G5"
  print(stage)   # → G3
  ```

- 두 갈래로 나눌 때는 기본값을 먼저 정하고 `if`만 쓸 수도 있다.

  ```python
  sbp = 145
  message = "정상"             # 기본값
  if sbp >= 140:
      message = "고혈압 의심"   # 조건이 참일 때만 바뀜
  print(message)   # → 고혈압 의심
  ```

### 중첩 if문

- 중첩 `if`문: `if` 블록 안에 다른 `if`문을 넣은 구조
  - 쓰는 상황: 앞의 조건이 참일 때만 추가 조건을 확인해야 할 때

  ```python
  temp, age_months = 38.5, 2
  if temp >= 38.0:
      if age_months < 3:          # 발열일 때만 확인
          action = "응급"
      else:
          action = "해열제 투여 후 관찰"
  else:
      action = "정상 체온"
  print(action)   # → 응급
  ```

- 중첩이 깊으면 읽기 어려우므로, 조건을 `and`로 합쳐 줄일 수 있다.
  - 주의점: `and` 조건 하나만 쓰면 두 조건이 모두 참인 경우만 처리하므로, 나머지 경우는 `elif`와 `else`로 이어 써야 함

  ```python
  temp, age_months = 38.5, 6
  if temp >= 38.0 and age_months < 3:
      action = "응급"
  elif temp >= 38.0:
      action = "해열제 투여 후 관찰"
  else:
      action = "정상 체온"
  print(action)   # → 해열제 투여 후 관찰
  ```

### in과 not in

- `in`: 값이 자료 안에 있는지 확인하는 연산자
- `not in`: 값이 자료 안에 없는지 확인하는 연산자

  ```python
  red_flags = ["흉통", "호흡곤란", "편측마비"]
  print("흉통" in red_flags)       # → True

  meds = ["당뇨약", "고혈압약"]
  if "해열진통제" not in meds:      # 없을 때만 추가
      meds.append("해열진통제")
  print(meds)   # → ['당뇨약', '고혈압약', '해열진통제']
  ```

### 조건부 표현식

- 조건부 표현식: 조건에 따라 두 값 중 하나를 고르는 한 줄 문법
  - 형식: `참일 때 값 if 조건 else 거짓일 때 값`
- 같은 값이라도 기준값에 따라 판정이 달라진다.

  ```python
  prob = 0.42   # AI가 예측한 폐렴 확률
  print("폐렴 의심" if prob >= 0.5 else "정상")   # → 정상
  print("폐렴 의심" if prob >= 0.4 else "정상")   # → 폐렴 의심
  ```

### 여러 조건으로 등급 나누기

- 한 대상이 여러 등급의 조건을 동시에 만족할 수 있으므로, 가장 위급한 등급의 조건부터 써야 한다.
  - 딕셔너리의 역할: 등급마다 정해진 값을 `if`문 없이 바로 꺼냄

  ```python
  patient = {"conscious": True, "spo2": 95, "temp": 39.4, "pain": 7}

  if not patient["conscious"] or patient["spo2"] < 85:
      level = 1
  elif patient["temp"] >= 39.0:    # 여기서 멈춤
      level = 3
  elif patient["pain"] >= 4:       # 통증 조건도 만족하지만 확인하지 않음
      level = 4
  else:
      level = 5

  target = {1: "0분", 3: "30분", 4: "60분", 5: "120분"}
  print(f"{level}등급, {target[level]} 이내")   # → 3등급, 30분 이내
  ```

---

## 헷갈리기 쉬운 개념

### 한눈에 비교하기

| 개념 | 헷갈리는 지점 | 코드 → 결과 |
|---|---|---|
| 이상과 초과 | "이상"은 기준값을 포함함 | `126 >= 126` → `True`, `126 > 126` → `False` |
| `=`와 `==` | `=`는 할당, `==`는 비교임 | `x = 5` → `x`에 5를 저장, `x == 5` → `True` |
| 공백 문자열 | 공백도 글자이므로 비어 있지 않음 | `bool("")` → `False`, `bool(" ")` → `True` |
| 문자열 `"False"` | 단어의 뜻과 관계없이 글자가 있으면 참임 | `bool("False")` → `True` |
| 음수 | 0이 아닌 숫자는 모두 참임 | `bool(-1)` → `True` |
| 딕셔너리 반복 | 기본으로 키만 나옴 | `list({"age": 16})` → `['age']` |

### bool()이 리스트에서 확인하는 것

- `bool()`에 리스트를 넣으면 안에 든 값이 아니라 리스트가 비어 있는지를 확인한다.
  - 같은 기준을 쓰는 자료형: 문자열, 튜플, 딕셔너리, 집합
  - 숫자의 기준: 0이면 거짓, 0이 아니면 참

  ```python
  print(bool([]))       # → False  (요소가 0개)
  print(bool([0]))      # → True   (요소가 1개)
  print(bool([False]))  # → True   (요소가 1개)
  print(bool(0))        # → False  (숫자 0 자체를 확인)
  print(bool([0][0]))   # → False  (리스트에서 꺼낸 숫자 0을 확인)
  ```

### or 뒤에 값만 쓰는 실수

- `or`는 앞의 비교를 뒤의 값에 이어서 적용하지 않으므로, 양쪽에 완성된 조건을 각각 써야 한다.
  - Python이 읽는 방식: `(drug == "aspirin") or ("ibuprofen")`
  - 항상 실행되는 이유: `"ibuprofen"`은 비어 있지 않은 문자열이라 Truthy임

  ```python
  drug = "acetaminophen"

  if drug == "aspirin" or "ibuprofen":              # 잘못된 조건
      print("위장 보호제 함께 처방")
  # → 위장 보호제 함께 처방

  print(drug == "aspirin" or drug == "ibuprofen")   # → False  (비교식을 각각 완성)
  print(drug in ["aspirin", "ibuprofen"])           # → False  (in 사용)
  ```

### elif 조건의 순서

- `if-elif`는 처음으로 참인 곳에서 끝나므로, `>=`로 구간을 나누려면 높은 기준부터 써야 한다.
  - 낮은 기준을 먼저 쓴 경우: 높은 값도 첫 조건에서 걸려 다음 조건에 도달하지 못함

  ```python
  glucose = 230

  if glucose >= 140:       # 230도 여기서 걸림
      wrong = "내당능장애"
  elif glucose >= 200:     # 도달하지 못함
      wrong = "당뇨병 의심"

  if glucose >= 200:       # 높은 기준부터 확인
      right = "당뇨병 의심"
  elif glucose >= 140:     # 이미 200 미만이므로 상한을 쓰지 않아도 됨
      right = "내당능장애"

  print(wrong, "/", right)   # → 내당능장애 / 당뇨병 의심
  ```

### if 여러 개와 if-elif

- 하나만 고르려면 `if-elif`를, 조건마다 따로 확인하려면 `if`를 여러 개 써야 한다.

  ```python
  score = 95

  if score >= 90:
      print("A", end=" ")
  if score >= 80:          # 앞의 결과와 관계없이 확인
      print("B", end=" ")
  # → A B

  if score >= 90:
      print("A")
  elif score >= 80:        # 앞이 참이므로 확인하지 않음
      print("B")
  # → A
  ```

### 얕은 복사와 깊은 복사

- `.copy()`는 바깥 객체만 새로 만들므로, 중첩된 자료의 안쪽까지 원본과 분리하려면 `copy.deepcopy()`를 써야 한다.
  - 얕은 복사로 충분한 경우: 안에 든 값이 모두 숫자나 문자열 같은 불변 객체일 때

  ```python
  import copy

  ward = [["김철수", 45], ["이영희", 32]]
  shallow = ward.copy()        # 안쪽 리스트는 함께 사용
  shallow[0][1] = 46
  print(ward[0])               # → ['김철수', 46]  (원본도 바뀜)

  deep = copy.deepcopy(ward)   # 안쪽 리스트까지 새로 만듦
  deep[1][1] = 33
  print(ward[1])               # → ['이영희', 32]  (원본 유지)
  ```

### 변수 이름으로 dict를 쓰는 실수

- `dict`를 변수 이름으로 쓰면 원래의 `dict()`를 가리므로, 다른 이름을 써야 한다.
  - 같은 문제가 생기는 이름: `list`, `str`, `sum`, `max`

  ```python
  dict = {"name": "정하은"}   # 원래의 dict를 가림
  dict(age=16)
  # → TypeError: 'dict' object is not callable
  ```

- 노트북에서는 코드를 고쳐도 덮어쓴 변수가 남아 있으므로, 원래의 `dict()`를 다시 쓰려면 변수를 지워야 한다.
  - 다른 방법: 커널(런타임)을 다시 시작함

  ```python
  dict = {"name": "정하은"}   # 원래의 dict를 가림
  del dict                    # 덮어쓴 변수만 삭제
  print(dict(age=16))         # → {'age': 16}
  ```

### Day 5 연결: 딕셔너리를 반복할 때 나오는 값

- 딕셔너리는 반복하는 방법에 따라 나오는 값이 다르다.

  | 반복 방법 | 한 번에 나오는 값 | 첫 번째 값 |
  |---|---|---|
  | `for x in patient` | 키 | `'name'` |
  | `for x in patient.values()` | 값 | `'정하은'` |
  | `for x in patient.items()` | 키와 값 | `('name', '정하은')` |
  | `for x in enumerate(patient)` | 번호와 키 | `(0, 'name')` |

- `enumerate()`에 딕셔너리를 넣으면 번호와 키가 나오므로, 키와 값을 꺼내려면 `.items()`를 써야 한다.
  - 값이 나오지 않는 이유: 딕셔너리를 그대로 반복하면 키만 나오고, `enumerate()`는 거기에 번호만 붙임

  ```python
  patient = {"name": "정하은", "age": 16}

  for a, b in enumerate(patient):   # a: 번호, b: 키
      print(a, b)
  # → 0 name
  # → 1 age

  for a, b in patient.items():      # a: 키, b: 값
      print(a, b)
  # → name 정하은
  # → age 16
  ```

- `.items()`는 딕셔너리 메서드이므로, 리스트에서 번호와 값을 함께 꺼내려면 `enumerate()`를 써야 한다.

  ```python
  meds = ["당뇨약", "고혈압약"]

  for i, med in enumerate(meds):    # i: 번호, med: 값
      print(i, med)
  # → 0 당뇨약
  # → 1 고혈압약

  meds.items()
  # → AttributeError: 'list' object has no attribute 'items'
  ```

### Day 5 연결: 언패킹할 때 괄호가 필요한 경우

- `for a, b`와 `for (a, b)`는 똑같이 동작한다.
  - 이유: 쉼표로 이은 변수는 괄호가 없어도 한 묶음으로 처리됨
  - 관습: 보통 괄호 없이 씀

  ```python
  patient = {"name": "정하은", "age": 16}

  for key, value in patient.items():     # 괄호 없음
      print(key, value)
  # → name 정하은
  # → age 16

  for (key, value) in patient.items():   # 괄호 있음, 결과 같음
      print(key, value)
  # → name 정하은
  # → age 16
  ```

- 번호, 키, 값을 모두 꺼내면 묶음 안에 묶음이 든 모양이 나오므로, 변수도 `i, (key, value)`로 모양을 맞춰야 한다.

  ```python
  patient = {"name": "정하은", "age": 16}

  for item in enumerate(patient.items()):               # 나오는 모양 확인
      print(item)
  # → (0, ('name', '정하은'))
  # → (1, ('age', 16))

  for i, (key, value) in enumerate(patient.items()):    # 같은 모양으로 받기
      print(i, key, value)
  # → 0 name 정하은
  # → 1 age 16
  ```

- 괄호를 빼면 변수의 개수와 값의 개수가 달라져 에러가 난다.
  - 나오는 값: 번호, 키와 값의 묶음으로 2개
  - 받는 변수: `i`, `key`, `value`로 3개

  ```python
  patient = {"name": "정하은", "age": 16}

  for i, key, value in enumerate(patient.items()):
      print(i, key, value)
  # → ValueError: not enough values to unpack (expected 3, got 2)
  ```

---

## 더 알아보기

### 조건 계산 방식

- 단축 평가: 앞의 값만으로 결과가 정해지면 뒤를 계산하지 않는 방식
  - `and`: 앞이 거짓이면 뒤를 계산하지 않음
  - `or`: 앞이 참이면 뒤를 계산하지 않음
  - 활용: 에러가 날 수 있는 계산 앞에 안전한지 확인하는 조건을 둠

  ```python
  temps = []
  if temps and temps[0] >= 38.0:   # 빈 리스트이면 temps[0]을 실행하지 않음
      print("발열")
  else:
      print("발열 기록 없음")
  # → 발열 기록 없음
  ```

- `and`와 `or`의 결과값: `True`나 `False`가 아니라 마지막으로 확인한 값

  ```python
  print(False or "ibuprofen")   # → ibuprofen
  print("" or "메모 없음")       # → 메모 없음  (빈 값 대신 쓸 기본값)
  print("ibuprofen" == True)    # → False  (Truthy이지만 True와 같은 값은 아님)
  ```

### 코드 스타일과 검사

- PEP 8: Python 코드 작성 방식을 정리한 공식 스타일 안내서
  - 들여쓰기: 스페이스 4칸
- `assert`: 조건이 거짓이면 에러를 내는 검사 문장

  ```python
  level = 3
  assert level == 3   # 참이면 아무 일 없이 넘어감
  assert level == 4, "등급이 다릅니다"
  # → AssertionError: 등급이 다릅니다
  ```

### 의료 용어

- SIRS: 감염이나 손상 등에 대한 전신 염증 반응을 판단하는 기준
  - 확인 항목: 체온, 맥박, 호흡수, 백혈구 수
- eGFR: 콩팥이 노폐물을 거르는 능력을 추정한 값
  - 해석: 낮을수록 콩팥 기능이 떨어진 상태
- 다약제 복용: 여러 약을 함께 복용하는 상태
  - 흔히 쓰는 기준: 5개 이상
- NSAID: 염증과 통증을 줄이는 비스테로이드성 소염진통제
  - 예: 아스피린, 이부프로펜

---

## 심화 학습 추천

### 1. 임계값과 민감도

- 임계값: 확률이나 점수를 "의심"과 "정상"으로 나누는 기준값
  - 민감도: 실제 환자 중 "의심"으로 찾아낸 비율
  - 임계값을 낮출 때: 놓치는 환자는 줄고, 정상인데 "의심"으로 판정되는 사람은 늘 수 있음
  - 배우는 이유: AI의 판정이 어떤 실수를 하는지 확인하고, 목적에 맞는 기준을 정할 수 있음
  - 실제 사례: 2021년 미시간대 병원의 입원 38,455건으로 Epic의 패혈증 예측 모델을 검증한 결과, 임계값 6에서 전체 입원 환자의 18%에게 경고를 냈지만 패혈증 환자의 67%를 놓침

  ```python
  cases = [(0.90, True), (0.42, True), (0.45, False), (0.10, False)]   # (AI 확률, 실제 환자 여부)

  for threshold in [0.5, 0.4]:
      missed = 0        # 놓친 환자
      false_alarm = 0   # 정상인데 의심으로 판정
      for prob, is_sick in cases:
          if is_sick and prob < threshold:
              missed += 1
          elif not is_sick and prob >= threshold:
              false_alarm += 1
      print(threshold, missed, false_alarm)
  # → 0.5 1 0
  # → 0.4 0 1
  ```

### 2. 가드 절

- 가드 절: 조건에 맞지 않는 경우를 먼저 처리하고 함수를 끝내는 방식
  - 장점: 중첩 `if`가 줄어 주요 코드의 들여쓰기가 얕아짐
  - 쓰는 곳: 입력값 확인, 권한 확인처럼 통과해야 할 조건이 여러 개인 함수
  - 배우는 이유: 확인 단계가 많아져도 각 조건이 막는 상황을 쉽게 읽을 수 있음
  - 실제 사례: 2014년 Apple은 iOS 7.0.6에서 보안 연결 검증 결함을 고쳤는데, 검사에 실패하면 바로 빠져나가는 `if`문을 이어 쓴 코드에 빠져나가는 줄(`goto fail;`)이 한 번 더 들어가 서명 확인을 건너뛴 것이 원인이었음
  - 사례에서 배울 점: 중복된 줄은 `if`에 속하지 않아 항상 실행되었으므로, 가드 절을 쓸 때는 빠져나가는 줄이 조건 안에 있는지 확인해야 함
  - Python과의 차이: 사례의 C 언어는 중괄호가 없으면 바로 다음 한 문장만 `if`에 속하고, Python은 들여쓴 줄이 모두 `if`에 속함

  ```python
  def check_exam(is_pregnant, age):      # def: 함수 정의
      if is_pregnant:
          return "검사 보류"             # return: 결과를 돌려주고 함수를 끝냄
      if age < 19:
          return "보호자 동의 후 검사"
      return "검사 진행"                 # 위 조건에 모두 걸리지 않은 경우

  print(check_exam(True, 32))    # → 검사 보류
  print(check_exam(False, 16))   # → 보호자 동의 후 검사
  print(check_exam(False, 45))   # → 검사 진행
  ```

### 3. 대입 표현식

- 대입 표현식(`:=`): 값을 변수에 저장하면서 그 값을 바로 식에 쓰는 문법
  - 사용 가능 버전: Python 3.8부터
  - `=`와의 차이: `=`는 조건 자리에 쓸 수 없고, `:=`는 쓸 수 있음
  - 배우는 이유: 계산한 값을 조건과 블록에서 함께 쓸 때 같은 계산을 반복하지 않을 수 있음
  - 실제 사례: 2003년 Linux 커널의 CVS 저장소에 사용자 번호를 비교하는 `== 0` 대신 0을 저장하는 `= 0`을 써서 관리자 권한을 주는 코드가 몰래 들어갔으나, 승인 기록이 없는 변경임이 발견되어 막힘
  - Python과의 차이: 사례의 C 언어는 조건 자리에 `=`를 써도 실행되지만, Python은 `SyntaxError`로 막고 저장이 필요할 때만 `:=`를 쓰게 해 두 기호를 헷갈리는 실수를 줄임

  ```python
  meds = ["당뇨약", "고혈압약", "고지혈증약", "아스피린", "위장약"]
  if (count := len(meds)) >= 5:            # 개수를 저장하면서 비교
      print(f"다약제 복용: {count}개")      # → 다약제 복용: 5개
  ```

---

## 확인 문제

- 실행하기 전에 결과와 이유를 먼저 적은 뒤 정답과 비교한다.

### 문제

- 문제 1. Truthy와 Falsy

  ```python
  print(bool([""]), bool(""))
  ```

- 문제 2. 논리 연산자의 계산 순서

  ```python
  print(not False and False or True)
  ```

- 문제 3. 조건의 순서

  ```python
  glucose = 250
  if glucose >= 70:
      print("목표 범위")
  elif glucose > 180:
      print("고혈당")
  ```

- 문제 4. 얕은 복사

  ```python
  a = [[1, 2], [3]]
  b = a.copy()
  b[0].append(9)
  b.append([4])
  print(a)
  ```

- 문제 5. `enumerate()`와 언패킹

  ```python
  lab = {"Na": 138, "K": 4.1}
  for i, (name, value) in enumerate(lab.items(), start=1):
      print(i, name, value)
  ```

### 정답

<details>
<summary>정답 보기</summary>

| 문제 | 결과 | 이유 |
|---|---|---|
| 1 | `True False` | `[""]`는 요소가 1개 있는 리스트이고, `""`는 빈 문자열임 |
| 2 | `True` | `not`, `and`, `or` 순으로 계산해 `(True and False) or True`가 됨 |
| 3 | `목표 범위` | 250은 첫 조건을 만족해 `elif`를 확인하지 않으므로, 180 초과를 먼저 써야 함 |
| 4 | `[[1, 2, 9], [3]]` | 안쪽 리스트는 함께 쓰므로 9가 보이고, 바깥 리스트는 따로라서 `[4]`는 보이지 않음 |
| 5 | `1 Na 138`, `2 K 4.1` | `start=1`이라 번호가 1부터 시작하고, 키와 값은 `(name, value)`로 나뉨 |

</details>

---

## 나의 기록

### 새롭게 알게 된 점

-

### 어려웠던 점

-

### 추가로 공부할 내용

-
