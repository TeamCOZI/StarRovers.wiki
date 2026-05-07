## 행성
행성은 플레이어가 설비를 직접 설치할 수 있는 오브젝트이다.

<br><br>

### 행성 변수
- 천체 변수
  - Scale : 천체의 반지름(Default : 200)
  - Mass : 천체의 중력(Default : 450)
  - GravityRadius : 천체의 중력장의 반지름, 항랜성에 기반하여 결정된다.
  - RotationPeriod : 천체의 자전 주기(Default : 1)
  - OrbitPeriod : 천체의 공전 주기(Default : 3)
  - CapturedBody : 해당 천체가 포획할 수 있는 하위 천체의 갯수(Default : 1)

- 행성 환경 속성 변수
  - PlanetLevel : 항성과의 거리 순으로 결정되는 순번. 항랜성에 기반하여 가까울수록 1이 된다.
  - PlanetBiom : 행성의 환경 속성. PlanetLevel에 따라 나올 수 있는 환경 속성의 종류가 나뉜다.
  - PlanetBiomColor : 바이옴의 상징색
  - OceanEnable : 바다 생성여부. 0 또는 1로 정한다.
  - GravityLevel : 행성의 중력 속성 분류. 1~5단계로 분류된다.
  - HeatLevel : 행성의 열 속성 분류. 1~5단계로 분류된다.
  - ATMLevel : 행성의 기압 속성 분류. 1~5단계로 분류된다.
  - GeothermalLevel : 행성의 지열 속성 분류. 1~5단계로 분류된다.
  - WindSpeedLevel : 행성의 풍속 속성 분류. 1~5단계로 분류된다.
  - SolarLight : 행성의 항성광 속성 분류. 1~5단계로 분류된다.

- 자원 분포 변수
  - OceanResource : 바다에서 채취할 수 있는 자원 형태
  - Territe_C : 테라이트가 생성되는 비율.
  - Territe_L : 테라이트 액상이 생성되는 비율.
  - Territe_G : 테라이트 가스가 생성되는 비율.
  - Aquid_C : 아퀴드 결정이 생성되는 비율.
  - Aquid_L : 아퀴드가 생성되는 비율.
  - Aquid_G : 아퀴드 가스가 생성되는 비율.
  - Nitain_C : 니테인 결정이 생성되는 비율.
  - Nitain_L : 니테인 액상이 생성되는 비율.
  - Nitain_G : 니테인이 생성되는 비율.

<br><br>

### 행성 환경 속성 일람

