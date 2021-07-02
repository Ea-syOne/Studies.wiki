## String
기존 C에서 문자열을 처리할 때, 길이가 가변적일 경우 직접 메모리를 재할당하거나, 충분히 큰 크기의 배열을 선언해주는 등 신경쓸 부분이 많았다. 이 때문에 C++에서는 String class를 새로 정의하여 문자열 사용을 지원해준다.
### 생성
#### string s - s라는 변수를 선언. 
#### string s("Text"), string s = "Text", string s.assign("Text") - "Text"라는 값으로 s를 초기화.
#### string s(str_copy) - str_copy의 값으로 s를 초기화.
### String Element 접근
#### s.at(idx) - idx번째 문자를 구해옴.
#### s[idx] - idx번째 문자를 구해옴. s.at과의 차이는 s.at(idx)는 범위 검사를 하고, s[idx]는 하지 않는다는 점으로, 확신이 있다면 속도가 더 빠른 s[idx]가 성능에 더 좋음.
#### s.front(), s.back() - s의 첫번째/마지막 원소를 반환함.
#### s.c_str() - string 문자열을 const char* 배열로 접근 가능하게 해준다. 문자열 원소 마지막에 '\0'를 포함해주는 방식이다.
### String Iterator
#### s.begin(), s.rbegin() - string의 시작/마지막 주소를 반환.
#### s.end(), s.rend() - string의 마지막 다음 / 첫번째 이전 주소를 반환.

### String 크기
#### s.empty() - string이 비어있는지를 확인.
#### s.size(), s.length() - 문자열의 길이를 반환.
#### s.capacity() - string에 할당된 실제 크기 반환. 기본적으로는 15로 맞춰진다.
#### s.max_size() - s에 할당될 수 있는 최대 메모리 크기를 반환.
#### s.reserve(new_size) - capacity를 확장하는 함수. 확장 시 new_size보다 약간 큰 size로 늘어난다(항상 설정 크기보다 좀 더 여유있는 공간을 가짐).
#### s.resize(new_size), s.resize(new_size, default) - capacity 크기를 조정하는 함수. 기존 크기보다 작은 크기로 조정할 경우, new_size 이후 값들은 모두 버린다. 더 큰 크기로 조정할 경우 빈 공간들을 default로 초기화시킨다. 
#### s.shrink_to_fit() - 잉여 capacity 공간을 조절한다. 이때도 역시 실제 크기보다 여유있는 공간을 갖도록 한다.

### String 조작
#### s.clear() - s의 모든 값을 지운다. 
#### s.insert(iter, "Text") - iter위치에 "Text"를 삽입한다. 
#### s.erase()
* s.erase(iter1, iter2) - iter1부터 iter2 이전까지의 문자를 지움.
* s.erase(iter) - iter 이후로 모두 지움.
#### s.push_back('c'), s.pop_back() - s의 뒤에 'c'를 추가하고, s의 맨 뒤 문자 하나를 삭제하는 함수.
#### s += "str", s.append("str") - s 뒤에 문자열을 이어 붙이는 함수.
#### s.compare(str_cmp) - str_cmp와 비교하는 함수. ASCII 상으로 앞에 있다면 1, 뒤에 있다면 -1, 같다면 0을 출력함.
#### s.replace(iter, len, str) - s의 iter부터 len만큼의 값을 str로 교체하는 함수.
#### s.substr(start, len) - start부터 len만큼의 str을 반환해준다. len을 입력하지 않거나, len이 s 길이보다 길 경우 s 길이까지만 출력한다.
#### s.copy(char_arr, size) - char array에 s를 복사하는 함수이다. 
*  주의사항 - size가 char_arr의 크기와 동일하거나 커선 안된다. char arr 마지막 '\n'을 포함하기 때문.
#### s.swap(swap_str) - 두 문자열의 내용을 교환한다.

### String 탐색
#### s.find("str", off) - s에 str(또는 char)가 있다면 해당 index를 반환하고, 없다면 -1을 반환. off를 추가로 건네줄 시 off 이후부터 탐색한다.
#### s.rfind("str", off) - find와 동일한 메커니즘이지만 뒤에서부터 찾는다는 차이점이 있다.
#### s.find_first/last_of('c' or "str") - s 내에서 c나 str을 하나라도 찾는다면 해당 index를 반환하고, 없다면 npos를 반환한다. first일 경우에는 index 0부터 탐색하고 last일 경우 마지막 index부터 탐색한다.
*  str "abc"가 들어올 경우 탐색 메커니즘은 s[0]가 a, b, c 중 하나인가 -> s[1]이 a, b, c 중 하나인가 -> ... 임(s에 a가 있는가 -> b가 있는가 -> ... 가 아님).
#### s.find_first/last_not_of('c' or "str") - s를 처음/마지막 index부터 탐색하면서 주어진 c or str에 포함되지 않은 문자의 index를 반환한다. 만약 모두 포함된다면 -1을 반환한다. 