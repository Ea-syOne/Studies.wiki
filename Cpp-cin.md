### EOF
EOF라는 것은 End Of File을 의미한다. 즉, File에 더 이상 읽을 데이터가 없음을 의미한다. <br>
cin에서 EOF를 판단하기 위해서는 `cin.eof()`를 이용한다.<br>
`cin.eof()`는 input이 eof라면 true를, 그 외엔 false를 반환한다. <br>
### 한 줄 읽기
c++에서 공백이 포함된 문자열을 입력받아야 할 때가 있는데, 단순히 `cin >> str;`을 이용하면 이를 해결할 수 없다.<br>
이러한 경우는 `cin.getline(char_arr, n, delim(생략가능))`을 사용하면 해결할 수 있다. cin.getline은 결과를 저장할 배열을 가리키는 포인터 char_arr, 저장할 문자의 최대 개수('\0' 포함) n, 제한자 delim을 인자로 받는다. <br>제한자는 도달 시 문자열 추출이 중단되는 문자로, 명시하지 않는다면 '\n'이 디폴트 제한자로 사용된다. 이때 제한자에 도달할 경우 제한자는 char_arr에 저장되지 않는다.<br>
이와 유사하게 <string>에서는 getline(cin, str)이라는 함수를 제공하는데, 이는 입력받은 한 줄을 string 변수 str에 저장하는 함수이다.