## 천체
<img width="426" height="200" alt="image" src="https://github.com/user-attachments/assets/0ec046f6-9a70-4c67-a56c-e82282418597" />

천체는 항성계 내에서 랜덤 생성되는 모든 오브젝트를 의미한다.

|[항성](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%95%AD%EC%84%B1(Star))|[행성](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1(Planet))|위성|기타|
|:---:|:---:|:---:|:---:|

<br>

### 천체 변수
- Scale : 천체의 반지름(Default : 100)
- Mass : 천체의 중력(Default : 100)
- GravityRadius : 천체의 중력장의 반지름, 항랜성에 기반하여 결정된다.
- RotationPeriod : 천체의 자전 주기(Default : 1)
- OrbitPeriod : 천체의 공전 주기(Default : 2)
- CapturedBody : 해당 천체가 포획할 수 있는 하위 천체의 갯수(Default : 1)

<br>

### 천체 기능
- 중력작용
  - 천체의 중력장 내 위치한 오브젝트는 Mass값에 비례하여 천체로 끌어당겨진다.
  - Mass값이 클 수록 더 강하게 끌어당긴다.
  - Mass값은 Scale값과 무관하다.
- 공전
  - OrbitPeriod의 값이 해당 천체의 공전 주기가 된다.
  - OrbitPeriod마다 1번씩 공전한다.
  - ex) OrbitPeriod가 3일 경우 3주기마다 1번 공전한다.
- 자전
  - RotationPeriod의 값이 해당 천체의 자전 주기가 된다.
  - RotationPeriod마다 1번씩 자전한다.
  - ex) RotationPeriod가 2일 경우 2주기마다 1번 자전한다.

<br><br>

## 항성계(Star System)
항성계는 하나의 런(Run)의 Scene이 되는 공간이다.

<br><br>

## 항성계 랜덤 생성 시스템(Star System Random Generator)
항성계 랜덤 생성 시스템(이하 항랜생)은 항성계 내 모든 천체를 랜덤하게 생성하는 시스템이다.
생성되는 모든 천체들은 후술할 방법과 규칙을 준수하여 생성되어야 한다.

<br><br>

### 항성계 생성 방법
- 항성
  - 항성은 중앙에 위치한다.
  - 항성의 GravityRadius는 행성의 갯수에 따라 결정된다.
  - 행성의 갯수는 항성의 CapturedBody 값으로 결정된다.
- 행성
  - 행성은 항성을 중심으로 공전한다.
  - 행성의 환경 속성은 '행성 레벨'에 따라 결정된다.
    - 행성 레벨은 항성과 행성 사이의 거리 순으로 결정된다.
    - 항성과 가장 가까운 행성은 1, 그 다음 행성은 2인 형식이다.
  - 행성의 환경 속성은 행성의 Scale, Mass 등의 천체 변수를 결정한다.
  - 행성의 공전 반지름은 후술할 규칙을 준수하여 결정된다.
  - 행성의 공전 반지름은 Planet이 항성으로부터 멀어질수록 지수적으로 증가한다.
  - 행성의 GravityRadius는 위성의 갯수에 따라 결정된다.
  - 위성의 갯수는 행성의 CapturedBody 값으로 결정된다.
- 위성
  - 위성은 행성을 중심으로 공전한다.
  - 위성의 GravityRadius는 위성의 환경 속성에 따라 결정된다.
  - 위성의 환경 속성은 행성의 환경 속성에 따라 결정된다.
- 소행성대
  - 소행성대는 행성의 자리에 대신하여 들어가는 특수 천체이다.
  - 대체될 행성의 레벨은 5 이상이어야 한다.
  - 소행성대의 AsteroidBeltNumber 값만큼 소행성대가 생성된다.
  - 계산 과정에서 행성의 GravityRadius는 소행성대의 AsteroidBeltWidth로 대체된다.

<br>

### 규칙 1. 중력장 상호 간섭 금지
<img width="593" height="324" alt="image" src="https://github.com/user-attachments/assets/de32e205-6493-4941-8ddc-12c455bb6375" />

동일한 분류를 지닌 두 천체의 중력장은 서로 겹칠 수 없다.
- 예시 : 행성과 행성의 중력장은 서로 겹칠 수 없다.
- 예시 : 행성과 위성의 중력장은 서로 겹칠 수 있다.

<br>

### 규칙 2. 중력장 천체 간섭 금지
<img width="430" height="276" alt="image" src="https://github.com/user-attachments/assets/a706ae7d-9a41-4c57-91ad-a47ac776f757" />

중력장은 자신보다 큰 계열의 천체와 겹칠 수 없다.

<br>

### 규칙 3. 중력장 이탈 금지
<img width="430" height="276" alt="image" src="https://github.com/user-attachments/assets/9326880e-3da3-4a3c-a9e0-0ac4f689b574" />

중력장은 자신보다 큰 계열의 중력장 밖으로 벗어날 수 없다.

<br>

### 규칙 4. 궤도 간섭 금지
<img width="506" height="276" alt="image" src="https://github.com/user-attachments/assets/61fd7187-aacd-4b36-afd7-806268020ee1" />

동일한 분류를 지닌 두 천체의 공전 궤도는 겹칠 수 없다.