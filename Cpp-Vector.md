## Vector
자동으로 메모리를 할당해주는 배열. 메모리 관리를 수행하기 때문에 성능만으로 따지면 기존 array보다 떨어지지만, 메모리 관리를 좀 더 효율적으로 할 수 있어 많이 사용하는 class이다.<br>
사용하기 위해서는 <vector> 헤더파일을 추가해줘야 하며, 선언은 `vector<data_type> 변수이름`으로 가능하다.
### vector 메모리 관리 알고리즘
vector는 size가 커짐에 따라 capacity를 늘리는데, 이는 기존 위치에 메모리를 이어서 할당하는 것이 아닌, 새로 메모리를 할당하여 해당 위치에 vector의 기존 원소들을 복사하는 방식이다. 따라서 capacity를 자주 늘리면 매우 비효율적이기 때문에, 정해진 규칙에 따라 한 번 동적할당 할 때 일정 크기만큼 추가하는 방식을 채택했다. 실제 size 증가에 따른 capacity 증가는 아래와 같다.   
![vector_capacity_test](https://user-images.githubusercontent.com/86412960/123968743-79943080-d9f2-11eb-87c4-61ae7503a6a1.png) <br>
보다시피 1 -> 2 -> 3 -> 4 -> 6 -> 9 -> 13 -> 19 -> 28 -> 42 -> 63 -> 94로 어떠한 규칙에 따라 증가하고 있으며, 반대로 pop을 할 경우 따로 capacity가 줄어들지 않음을 알 수 있다. 
### 생성자
*  vector<data_type> v; - 비어있는 vector를 생성.
*  vector<data_type> v(i); - 0으로 초기화된 i개의 원소를 갖는 vector를 생성.
*  vector<data_type> v(i, n) - n으로 초기화된 i개의 원소를 갖는 vector를 생성.
*  vector<data_type> v(v_copy) - v_copy를 복사한 vector를 생성.
### vector 함수
#### vector data 관리
*  v.assign(i, n) - v를 n의 값을 가진 i개의 원소로 할당하는 함수. 만약 v가 이미 할당되었을 경우, 기존 값에 덮어쓰며, 기존 vector size가 i보다 작으면 error 발생.
*  v.push_back(data) - vector 마지막 원소 다음에 data를 삽입하는 함수.
*  v.pop_back() - vector의 마지막 원소를 제거하는 함수.
*  v.clear() - 모든 원소를 제거하는 함수. 단, 원소만 제거하고 메모리는 유지한다(size는 0으로 초기화되나, capacity는 유지).
*  v.resize(n) - vector의 크기를 n으로 변경하는 함수. 기존 크기보다 커졌을 경우 추가된 원소는 기본 값인 0으로 초기화한다.
*  v.resize(n, data) - resize 시 추가된 원소들을 data로 초기화시킨다.
*  v.insert(iter, n, data) - iter가 가리키는 위치부터 data 값을 갖는 n개의 원소를 집어 넣는 함수. 기존 vector에서 i번째 이후에 담긴 값들은 n만큼 밀려나게 된다. 
*  v.insert(iter, data) - iter가 가리키는 위치에 data를 삽입하고, 삽입한 위치의 iterator를 반환한다. 
*  v.erase(iter) - iter가 가리키는 원소를 제거하는 함수. size는 줄어드나 capacity에 변화를 주지는 않음.
*  v.erase(start, end) - start부터 end 이전까지의 원소를 삭제하는 함수. 
#### vector 메모리 관리
*  v.reserve(n) - n개의 원소를 저장할 메모리를 미리 할당하는 함수.
*  v.swap(v1) - v와 v1의 원소와 capacity를 모두 swap해준다. 이는 단순히 두 벡터의 값을 교환하는 것 외에도 특정 vector의 메모리 할당을 해제할 때 사용하기도 한다(`vector<int>().swap(v1)`과 같이 capacity가 0인 임시 객체와 swap). 
#### vector 참조
*  v.at(idx), v[idx] - v의 idx번째 원소를 참조하는 함수. v.at(idx)는 bound check를 하여 안전하지만 속도가 다소 느리고, v[idx]는 bound check를 하지 않아 주의해야 하지만 그만큼 속도가 빠르다.
*  v.front(), v.back() - v의 첫번째/마지막 원소를 참조하는 함수.
*  v.begin(), v.end() - 벡터의 첫번째 원소 / 마지막 원소의 다음을 가리키는 함수. iterator와 같이 사용한다. 
*  v.rbegin(), v.rend() - 거꾸로 해서 첫번째 원소/거꾸로 해서 마지막의 다음을 가리키는 함수.
*  v.size() - vector의 원소 갯수를 반환한다.
*  v.capacity() - vector에 할당된 공간의 크기를 반환한다.
*  v.empty() - vector가 비어있다면 true, 아니면 false를 반환한다. 이때 비어있다는 것은 size가 0인 것을 의미한다.