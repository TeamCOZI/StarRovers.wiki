## 지형
지형은 행성에 랜덤하게 생성되는 타일맵의 구조를 뜻한다.<br>
환경 속성에 따라 지형 생성 메커니즘이 달라지며 이를 행성 랜덤 생성 시스템이라 부른다.<br>

<br><br>

## 행성 랜덤 생성 시스템

<br>

### 구체 생성
- Scale 값에 비례한 타일맵 구체를 생성한다.
  - 구체의 원형은 사각형에서 부풀린 형태이다.
  - 모든 타일맵의 크기는 Scale값과 무관하게 동일하다.
- [산산조각](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%EC%82%B0%EC%82%B0%EC%A1%B0%EA%B0%81shattered), [원환체](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%9B%90%ED%99%98%EC%B2%B4toroidal)와 같이 일반적인 구체의 형태가 아닌 행성은 다른 매커니즘을 사용한다.
- 산산조각
  - 구체를 생성하고 그 구체를 4개로 랜덤한 크기로 쪼갠다.
  - 쪼개진 조각의 외곽(구체 표면)에만 지형을 생성한다.
  - 쪼개진 조각의 내부는 설비 건설이 불가능한 지역이 된다.
- 원환체
  - 도넛 모양의 원환체를 생성한다.

<br>

### 데드타일 지정
<img width="284" height="299" alt="image" src="https://github.com/user-attachments/assets/149a0dcf-07f2-43ab-ae66-a5016b238fa3" />

- 데드타일
  - 모든 타일은 정사각형이 되어야 한다.
  - 그러나 위의 방식대로 구체를 생성하면 꼭짓점이었던 부분에 왜곡이 발생한다.
  - 이 왜곡은 꼭짓점에 가까워질수록 심해진다.
  - 이러한 타일을 활용할 수 없는 데드타일이라 부른다.
- 데드타일 조치
  - 데드타일은 유저에게 보여지면 안되는 부분이다.
  - 데드타일은 각종 설비 설치 불가 지형(산, 바다 등)으로부터 우선 배정권을 받는다.
- 데드타일 지정
  - 정사각형의 왜곡 임계값에 따라 특정 타일들을 데드타일로 지정할 수 있어야 한다.
  - 이 왜곡 임계값은 임의로 조정이 가능해야 한다.

<br>

### 육지/바다 분리
- 행성 타일의 고저차를 생성한다.
  - 고저차는 크게 고지대와 저지대 2단계로 나뉜다.
  - 고지대와 저지대는 각각 서로 뭉쳐있을 확률이 높도록 한다.
  - 고저차의 편차를 조정할 수 있어야 한다.
  - 고지대와 저지대가 각각 분산되는 정도를 조정할 수 있어야 한다.
- 육지
  - 고지대는 육지로 지정한다.
- 바다
  - 저지대는 바다로 지정한다.
  - 바다는 액체가 없더라도 바다라고 불릴 수 있다.(달의 고요의 바다와 같은 개념)
  - OceanEnable이 1일 경우 해당 영역에 액체가 생성된다.

<br><br>

## 지반 지형
지반 지형은 대륙, 섬, 반도처럼 지반의 형태와 관련된 지형이다.

<br>

### 대륙
<img width="626" height="597" alt="image" src="https://github.com/user-attachments/assets/e70492dc-ad4e-446a-b4c3-3e557c2e8f71" />

- 다른 지형보다 평균 고도가 높은 구간의 지반 지형
- 내륙 지형 생성 가능

<br>

### 섬
<img width="626" height="597" alt="image" src="https://github.com/user-attachments/assets/ca42fd28-6f23-45dd-bae5-60208ec6c06e" />

- 대륙의 변종 지형
- 대륙에 비해 크기가 매우 작음
- 내륙 지형 생성 가능

<br>

### 바다
<img width="626" height="597" alt="image" src="https://github.com/user-attachments/assets/e70492dc-ad4e-446a-b4c3-3e557c2e8f71" />

- 다른 지형보다 평균 고도가 낮은 구간의 지반 지형
- 액체의 종류별로 각기 다른 자원을 채취할 수 있음
- 행성의 OceanEnable 변수가 1일 경우 액체가 찰 수 있음.
- 내륙 지형 생성 가능(액체가 없을 시에만)

<br>

### 극지
<img width="626" height="597" alt="image" src="https://github.com/user-attachments/assets/4a4bfeb7-ad47-4555-a831-016d1be6e8fc" />

- 행성의 양 극점에 위치한 지형
- 행성의 PlanetLevel이 3 이상인 경우에만 생성
- 내륙 지형 중 평야만 생성됨

<br><br>

## 내륙 지형
내륙 지형은 평원, 산처럼 지반 지형 위에 생성 수 있는 지형이다.<br>
지형 간 고저차가 존재하며 다른 내륙 지형들과 연계될 수 있다.

<br>

### 평원(Plain)

<img width="531" height="324" alt="image" src="https://github.com/user-attachments/assets/3bf75345-dbf9-407b-9cfc-ef125452a715" />

- 평탄한 지형
- 설비 건설 가능

<br>

### 산(Mountain)

<img width="531" height="521" alt="image" src="https://github.com/user-attachments/assets/f5a49a1f-6c23-468b-b9fe-4249f02b4eac" />

- 높게 솟은 지형
- 설비 건설 불가

<br>

### 고산(Alpine)

<img width="531" height="521" alt="image" src="https://github.com/user-attachments/assets/619ed24c-baf9-4dd2-8113-d48e8455effc" />

- 산의 변종 지형
- 산보다 범위가 넓음
- 산보다 높게 솟음
- 윗부분에는 눈이 쌓일 수 있음
- 설비 건설 불가

<br>

### 화산(Volcano)

<img width="531" height="521" alt="image" src="https://github.com/user-attachments/assets/b78b95d1-ea5d-448d-959d-23ccc119b41b" />

- 산의 변종 지형
- 위에는 분지가 존재함
- 분지 내에서는 액체 자원 호수가 존재할 수 있음
- 화산의 종류에 따라 액체 자원 호수가 나뉨
  - 활화산 : 테라이트 액상
  - 휴화산 : 액체 자원이 없음 or 아퀴드 액상
- 설비 건설 불가

<br>

### 산맥(Mountain Range)

<img width="651" height="557" alt="image" src="https://github.com/user-attachments/assets/ba1bc610-965d-4752-bbd0-dea2cd15106d" />

- 산의 군집 지형
- 산 또는 산의 변종 지형이 일렬로 늘어서있음
- 설비 건설 불가

<br>

### 분지(Valley)

<img width="585" height="565" alt="image" src="https://github.com/user-attachments/assets/d898dc25-9267-4691-9ee0-429d9bfdafae" />

- 산맥의 변종 지형
- 산맥 선이 원형으로 둘러싸고 있음
- 산맥 선 중 일부는 끊겨서 외부와 연결됨(C <<< 이런 모양)
- 산맥 부분에서는 설비 건설 불가
- 내부에는 설비 건설 가능

<br>

### 절벽(Cliff)

<img width="522" height="433" alt="image" src="https://github.com/user-attachments/assets/c8af02c5-f143-4d06-b119-d2eb4d4c74a7" />

- 급격하게 파인 지형
- 설비 건설 불가

<br>

### 협곡(Canyon)

<img width="551" height="432" alt="image" src="https://github.com/user-attachments/assets/307ac4c2-5447-4a24-a754-a14967bff9ce" />

- 절벽의 변종 지형
- 절벽 2개가 평행하게 붙어 있음
- 내부에 액체가 존재할 수 있음
- 설비 건설 불가

<br>

### 호수
<img width="623" height="461" alt="image" src="https://github.com/user-attachments/assets/42b063d4-eaba-4ecc-862e-f97c8450101f" />

- 액체가 모여있는 지형
- 액체의 종류별로 각기 다른 자원을 채취할 수 있음
- 설비 건설 제한(액체를 활용하는 일부 설비만 건설 가능)

<br>

### 내해
<img width="623" height="461" alt="image" src="https://github.com/user-attachments/assets/c12c28dc-b849-48aa-9fca-8fbf163ce22d" />

- 호수의 변종 지형
- 호수보다 크고 깊음
- 액체의 종류별로 각기 다른 자원을 채취할 수 있음
- 설비 건설 제한(액체를 활용하는 일부 설비만 건설 가능)

<br>

### 강
<img width="498" height="355" alt="image" src="https://github.com/user-attachments/assets/90ae55ce-08bb-448c-8570-6f39ea8a05c9" />

- 액체가 한 방향으로 길게 뻗은 지형
- 액체의 종류별로 각기 다른 자원을 채취할 수 있음
- 협곡과의 차이점
  - 협곡보다 깊이가 얕음
  - 내부에 액체가 차있음
- 강은 갈라질 수 있음
  - 강이 갈라질 때는 기존 크기보다 작아짐
  - 강은 바다를 만날 때 더 많이 갈라짐
- 설비 건설 제한(액체를 활용하는 일부 설비만 건설 가능)

<br>

### 폭포
<img width="498" height="355" alt="image" src="https://github.com/user-attachments/assets/15698c70-a084-43df-b1ff-2353c063e133" />

- 강의 변종 지형
- 강이 단차가 존재하는 지형(절벽 등)을 만났을 때 생성
- 설비 건설 제한(액체를 활용하는 일부 설비만 건설 가능)