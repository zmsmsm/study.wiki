## std::multimap
- multimap은 key 중복을 허용하는 컨테이너다. 따라서 특정 key에 대한 value 값은 두 개 이상일 수 있다.
  이러한 특성으로 원소를 찾는 함수 또한 일반 map과 다르다. (equal_range)

- equal_range : std::pair<iterator,iterator> equal_range( const Key& key );
  - key에 해당하는 element들의 범위를 iterator pair로 리턴한다. iterator는 각각 begin과 end를 뜻한다.

- equal_ragne 사용 예시
```
  - auto range = dict.equal_range(2);
    for (auto i = range.first; i != range.second; ++i)
    {
        std::cout << i->first << ": " << i->second << '\n';
    }
```
- **문제점** equal_range를 통한 iterator 중에 multimap에 새로운 element를 insert 하게 된다면?
  - insert될 때마다 종료 조건인 end interator가 새로 갱신된다. 따라서 iterator가 하나 증가해도 종료조건에 도달하지 못한다
    -> **무한루프발생!!**

- **해결방법** : end iterator의 갱신을 막는다! std::next 를 이용해서 end iterator를 고정된 값으로 바꾼다.
- 해결 코드
```
  - auto range = dict.equal_range(2);
    --range.second;
    for (auto i = range.first; i != std::next(range.second); ++i)
    {
        std::cout << i->first << ": " << i->second << '\n';
    }
```