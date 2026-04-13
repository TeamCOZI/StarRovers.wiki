## 항성
항성은 항성계의 중심에 위치한 천체이다.<br>
Scale과 Mass값이 가장 크며 스스로 빛을 낸다.<br>
항성은 주기적으로 항성 연료를 요구하며, 항성 연료를 공급하지 못할 시 항성은 폭발한다.

<br><br>

### 항성 변수
- 천체 변수
  - Scale : 천체의 반지름(1000)
  - Mass : 천체의 중력(2000)
  - GravityRadius : 천체의 중력장의 반지름, 항랜성에 기반하여 결정된다.
  - RotationPeriod : 천체의 자전 주기(1)
  - OrbitPeriod : 천체의 공전 주기(0, 공전을 안 함)
  - CapturedBody : 해당 천체가 포획할 수 있는 하위 천체의 갯수(6)

- 빛 변수
  - LightIntensity : 항성이 내는 빛의 세기(10)
  - LightRadius : 항성이 내는 빛의 범위 반지름(2500)

- 진화 변수
  - RedEvolutionPeriod : 항성이 주계열성에서 적색거성으로 진화하기까지 걸리는 주기(120)
  - RedEvolutionScaleMultiply : 적색거성으로 진화할 때 커지는 크기 배율(2)
  - NovaEvolutionPeriod : 항성이 적색거성에서 초신성으로 진화하기까지 걸리는 주기(60)
  - EvolutionPeriodMultiply : 진화 주기에 곱해지는 배율(1)

- 항성 연료 변수
  - SupplyPeriod : 항성 연료를 공급하는 주기(3)
  - SupplyInitial : 첫 번째로 공급해야 하는 항성 연료의 에너지량(12)
  - SupplyMultiply : 첫 번째 이후에 SupplyInitial에 곱해지는 배수(1.5)
  - SupplyPenalty : 항성 연료 공급 실패 시 진화를 앞당기는 주기 수(3)
  - SupplyPenaltyMultiply : 첫 번째 이후에 SupplyPenalty에 곱해지는 배수(1.1)

<br><br>

### 항성 기능
- 항성광
  - 항성은 빛을 내뿜는다.
  - 항성이 내는 빛의 범위는 LightRadius를 따른다.
  - 항성이 내는 빛의 세기는 LightIntensity를 따른다.
- 항성 진화
  - RedEvolutionPeriod만큼의 주기가 지나면 '적색거성'으로 진화한다.
    - 적색거성으로 진화 시 Scale * RedEvolutionScaleMultiply로 크기가 증가한다.
    - 크기 증가는 매 주기 점진적으로 진행되며, NovaEvolutionPeriod만큼의 주기 동안 진행된다.
    - NovaEvolutionPeriod만큼의 주기가 지났을 때 항성의 크기는 최대치가 된다.
  - NovaEvolutionPeriod만큼의 주기가 지나면 항성은 초신성으로 진화한다.
    - 초신성 진화 시 플레이어는 패배 처리된다.
- 항성 연료 공급
  - SupplyPeriod마다 플레이어는 항성에 항성 연료를 공급해야 한다.
    - 항성 연료의 공급량은 에너지로 계산하고, 최초 1번은 SupplyInitial만큼의 에너지를 요구한다.
    - 최초 1번 이후 SupplyInitial에 SupplyMultiply만큼의 계수를 곱한다.
    - SupplyMultiply는 항성 연료 공급이 될 때마다 한 번씩 더 곱한다.
  - 항성 연료를 공급하지 못할 경우 SupplyPenalty만큼의 주기를 RedEvolutionPeriod에서 뺀다.
    - 최초 1번 이후 SupplyPenalty에 SupplyPenaltyMultiply만큼의 계수를 곱한다.
    - SupplyPenaltyMultiply는 항성 연료 공급이 될 때마다 한 번씩 더 곱한다.
    - (RedEvolutionPeriod - SupplyPenalty * SupplyPenaltyMultiply^n)가 음수일 경우 적색거성으로 즉시 진화한다.
    - 이미 항성이 적색거성으로 진화했을 경우에는 빼지 않는다.