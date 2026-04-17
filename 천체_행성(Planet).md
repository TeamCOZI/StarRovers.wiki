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

|[1](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1))|[2](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2))|[3](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3))|[4](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4))|[5~](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-5(Planet-5))|
|:---:|:---:|:---:|:---:|:---:|
|[용암바다](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%EC%9A%A9%EC%95%94-%EB%B0%94%EB%8B%A4lava-ocean)|[온실](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%98%A8%EC%8B%A4greenhouse)|[온난](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%EC%98%A8%EB%82%9Ctemperate)|[영구동토](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4)#%EC%98%81%EA%B5%AC%EB%8F%99%ED%86%A0permafrost)|[거대가스](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-5(Planet-5)#%EA%B1%B0%EB%8C%80-%EA%B0%80%EC%8A%A4gas-giant)|
|[황무지](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%ED%99%A9%EB%AC%B4%EC%A7%80badlands)|[사막](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%82%AC%EB%A7%89desert)|[열대우림](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%EC%97%B4%EB%8C%80%EC%9A%B0%EB%A6%BCrainforest)|[얼음공동](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4)#%EC%96%BC%EC%9D%8C%EA%B3%B5%EB%8F%99ice-cavity)|[거대얼음](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-5(Planet-5)#%EA%B1%B0%EB%8C%80-%EC%96%BC%EC%9D%8Cice-giant)|
|[잿더미사막](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%EC%9E%BF%EB%8D%94%EB%AF%B8-%EC%82%AC%EB%A7%89ash-desert)|[자갈평원](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%9E%90%EA%B0%88-%ED%8F%89%EC%9B%90gravel-field)|[사바나](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%EC%82%AC%EB%B0%94%EB%82%98savanna)|[유빙](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4)#%EC%9C%A0%EB%B9%99drift-ice)|[갈색왜성](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-5(Planet-5)#%EA%B0%88%EC%83%89%EC%99%9C%EC%84%B1brown-dwarf)|
|[산산조각](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%EC%82%B0%EC%82%B0%EC%A1%B0%EA%B0%81shattered)|[수정황야](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%88%98%EC%A0%95-%ED%99%A9%EC%95%BCcrystal-wilderness)|[대양](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%EB%8C%80%EC%96%91pacific)|[니테인바다](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4)#%EB%8B%88%ED%85%8C%EC%9D%B8-%EB%B0%94%EB%8B%A4nitain-ocean)||
|[구멍투성이](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%EA%B5%AC%EB%A9%8D%ED%88%AC%EC%84%B1%EC%9D%B4porous)|[원환체](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-2(Planet-2)#%EC%9B%90%ED%99%98%EC%B2%B4toroidal)|[고산](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%EA%B3%A0%EC%82%B0alpine)|[고리쌍둥이](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-4(Planet-4)#%EA%B3%A0%EB%A6%AC%EC%8C%8D%EB%91%A5%EC%9D%B4ring-twins)||
|[크소니언](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-1(Planet-1)#%ED%81%AC%EC%86%8C%EB%8B%88%EC%96%B8chthonian)||[포자군락](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%ED%8F%AC%EC%9E%90-%EA%B5%B0%EB%9D%BDspore-colony)|||
|||[하늘군도](https://github.com/TeamCOZI/StarRovers/wiki/%EC%B2%9C%EC%B2%B4_%ED%96%89%EC%84%B1_%ED%96%89%EC%84%B1-3(Planet-3)#%ED%95%98%EB%8A%98-%EA%B5%B0%EB%8F%84sky-archipelago)|||