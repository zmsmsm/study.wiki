## std::multimap
- multimap은 key 중복을 허용하는 컨테이너다. 따라서 특정 key에 대한 value 값은 두 개 이상일 수 있다.
  이러한 특성으로 원소를 찾는 함수 또한 일반 map과 다르다. (equal_range)

- equal_range 함수 : std::pair<iterator,iterator> equal_range( const Key& key );
  - ㄴㅁ