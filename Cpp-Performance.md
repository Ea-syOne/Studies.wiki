### cin/cout
#### C function, &#92;n
C++에서 제공하는 cin/cout과 endl은 C에서의 printf, scanf와 &#92;n보다 느리다(컴파일 속도가 느리기 때문). 따라서 C++ 코딩에서도 이들을 사용한다.<br>
#### cin.tie, sync_with_stdio
위에 제시된 방법 외에 C++에서 제공하는 성능 향상 방식으로, `cin.tie(NULL)`, `std::ios::sync_with_stdio(false)`와 같이 사용한다.<br>
*  `cin.tie(NULL)`은 cout과 cin의 tie를 끊는 함수이다. cout은 기본적으로 출력 명령이 내려지거나, 버퍼가 가득 찼을 경우에만 버퍼를 비우고 출력하는데, cin과 cout이 묶여 있다면(디폴트 값) 경우 한 스트림이 다른 스트림에서 IO 작업을 진행하기 전에 자동으로 버퍼를 비워준다. 따라서 `cout << "Name: "; cin >> name;`에서 버퍼가 다 차지 않았더라도 "Name: "이 출력되고, name을 입력받는 순서로 동작한다. 하지만 untie를 하게 되면 입력을 받을 때 앞선 cout이 강제로 출력되지 않아도 된다. 따라서 좀 더 빠르게 입력을 받는 것이 가능해진다.<br>
*  `sync_with_stdio(false)`의 경우 c의 stdio와 c++의 iostream의 동기화를 비활성화시키는 함수이다. 이 둘은 디폴트로 동기화되어 있는데, 양 버퍼를 모두 사용하다보니 속도가 느려지게 된다. 그 대신 thread-safe하게 동작하여 모든 IO의 순서가 예상한 것과 정확히 일치하는 것이 보장된다. 반면 동기화를 비활성화시킬 경우 사용하는 버퍼가 줄어들어 더 빠르게 작업이 가능하지만, stdio와 iostream의 동기화가 끊겨 getchar와 같은 stdio function과 cin/cout을 혼용하여 사용 시 순서에 따른 예상치 못한 오작동이 발생할 수 있다.<br>  
*  같은 느낌으로 endl 역시 '\n'과 flush()의 결합이기 때문에, 속도 향상을 위해서는 '\n'을 쓰는 것이 더 바람직하다.
