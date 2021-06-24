### 특수문자 출력
#### &#92;(backslash) 출력
&#92;&#92;와 같이 backslash를 두 번 연속 입력 시 출력 가능.
#### &#34;(큰따옴표) 출력
&#92;&#34;와 같이 backslash를 앞에 입력 시 출력 가능.

### &lt;iostream&gt;
####endl 
endl은 iostream에서 제공하는 함수로, &#92;n 입력 이후 flush()를 수행한다.<br>
함수임에도 << 에 오버로딩 되어 << endl; 과 같이 사용 가능하다.

### &lt;iomanip&gt;
Input Output Manipulator라는 뜻으로, 입출력 조정 관련 함수들을 가진다.
#### `cout.width(n)`
cout으로 출력할 문자열에 대해 칸 수를 n만큼으로 조정한다.<br>
`cout << 12;` 시 n-2칸의 공백을 가진 후 12를 출력한다.
#### `cout.fill('c')`
width(n)으로 칸 수가 지정되었을 때, 공백을 인자로 받은 character로 채운다. 
#### oct, dec, hex
`oct(cout)`, `dec(cout)`, `hex(cout)`과 같이 할 경우 출력되는 숫자를 8, 10, 16진법으로 출력한다.
#### showpos
`cout << showpos << 12;` 시 부호(+, -)를 표시해준다. 10진법일 때만 가능하다.
#### `cout.precision(n)`
소수 출력 시 유효 숫자 개수를 설정해준다. 
#### fixed, scientific
`cout << fixed(or scientific) << 3.141592;`를 할 경우 고정 소수점 방식(또는 부동 소수점 방식)으로 표현한다.
#### showbase, uppercase
16진법 출력 시 base 표시(0xb와 같이), 또는 대문자 표기를 하도록 설정할 수 있다.<br>
`cout << showbase(or uppercase) << 19;`와 같이 사용한다.
#### left, right, internal
width로 칸이 지정되었을 경우, `cout << "a" << left/right;` 시 a 출력 전/후에 fill 값을 출력한다.<br>
`internal << -602 << endl;` 시에는 부호와 숫자 사이에 fill을 채워 넣는다. internal은 숫자일 때만 가능하다.
#### boolalpha
`... << boolalpha << true/false` 시 true/false로 출력하게 설정한다(디폴트 값은 1/0). 
#### setf / unsetf
위의 설정들을 일괄로 설정/해제하는 함수이다.<br>
`setf(ios::hex | ios::showpos | ios::uppercase);`와 같이 사용한다.