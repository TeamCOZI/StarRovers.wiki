# 개요
<img width="426" height="200" alt="image" src="https://github.com/user-attachments/assets/0ec046f6-9a70-4c67-a56c-e82282418597" />

천체는 항성계 내에서 랜덤 생성되는 모든 오브젝트를 의미한다.

<br><br><br>

# 항성계(Star System)
항성계는 하나의 런(Run)의 Scene이 되는 공간이다.

<br><br><br>

## 항성계 랜덤 생성 시스템(Star System Random Generator)
항성계 랜덤 생성 시스템(이하 항랜생)은 항성계 내 모든 천체를 랜덤하게 생성하는 시스템이다.
생성되는 모든 천체들은 이하 규칙을 준수하여 생성되어야 한다.

<br><br>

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