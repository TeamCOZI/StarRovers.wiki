# 개요
<img width="426" height="200" alt="image" src="https://github.com/user-attachments/assets/0ec046f6-9a70-4c67-a56c-e82282418597" />

천체는 항성계 내에서 랜덤 생성되는 모든 오브젝트를 의미한다.

<br><br><br>

# 항성계(Star System)
항성계는 하나의 런(Run)의 Scene이 되는 공간이다.

<br><br><br>

## 항성계 랜덤 생성 시스템(Star System Random Generator)
항성계 랜덤 생성 시스템(이하 항랜생)은 항성계 내 모든 천체를 랜덤하게 생성하는 시스템이다.

<br><br>

### 항랜생 변수
<img width="978" height="160" alt="image" src="https://github.com/user-attachments/assets/d72dfbc5-c0b0-4f97-afd1-6932825c42aa" />

- 행성 관련 변수
  - PlanetInitalOrbit : 항성 표면으로부터 첫번째 행성 중력장까지의 거리(Default : 500)
  - PlanetOrbitIncrease : 첫번째 행성 중력장부터 두번째 행성 중력장 표면까지의 거리(Default : 1500)
  - PlanetOrbitMultiply : 두번째 행성 이후부터 PlanetOrbitIncrease 값에 곱해지는 계수(Default : 1.1)
  - PlanetNumber : 생성되는 Planet의 갯수(Default : 6)
- 위성 관련 변수
  - SatelliteEnable : 위성 생성 여부(Default : 1)
  - SatelliteInitalOrbit : 행성 표면으로부터 첫번째 위성 중력장까지의 거리(Default : 50)
- 항성 관련 변수
  - StarGravityRadiusDetermine : 마지막 행성 중력장 표면으로부터 항성 중력장까지의 거리(Default : 1000)
- 소행성대 변수
  - AsteroidBeltEnable : 소행성대 생성 여부(Default : 1)
  - AsteroidBeltWidth : 소행성대의 너비(Default : 100)

<br>

### 항랜생 기능
- 항성 생성
  - Scene의 중앙에 항성을 생성한다.
- 행성, 소행성대 생성
  - Planet 1의 환경 부여 알고리즘에 따라 Planet 1의 환경 속성을 정한다.
  - PlanetInitalOrbit과 Planet 1의 GravityRadius를 더한 거리에 Planet 1을 생성한다.
  - Planet 2의 환경 부여 알고리즘에 따라 Planet 2의 환경 속성을 정한다.
  - Planet 1의 위치로부터 Planet 1의 GravityRadius, PlanetOrbitIncrease, Planet 2의 PlanetGravityRadius를 더한 거리에 Planet 2를 생성한다.
  - Planet 3의 환경 부여 알고리즘에 따라 Planet 3의 환경 속성을 정한다.
  - Planet 2의 위치로부터 Planet 2의 GravityRadius, PlanetOrbitIncrease * PlanetOrbitMultiply, Planet 3의 PlanetGravityRadius를 더한 거리에 Planet 3를 생성한다.
  - Planet 4 이후부터는 이 과정을 PlanetNumber 값이 충족될 때까지 반복하여 생성한다.
  - Planet 5의 위치에는 행성 대신 소행성대를 생성한다. 생성 위치 계산 시 행성의 중력장은 AsteroidBeltWidth로 대체한다.
  - 마지막 행성이 생성된 이후, 해당 행성의 GravityRadius + StarGravityRadiusDetermine만큼의 값을 StarGravityRadius로 정한다.
- 위성 생성
  - 각 행성별 환경 속성과 SatelliteEnable 값에 기반하여 위성 생성 여부를 결정한다.
  - 모행성의 환경 속성에 기반하여 위성의 환경 속성을 결정한다.
  - 행성 표면으로부터 SatelliteInitalOrbit + Satellite의 GravityRadius값만큼 더하여 위성의 생성 위치를 결정한다.



