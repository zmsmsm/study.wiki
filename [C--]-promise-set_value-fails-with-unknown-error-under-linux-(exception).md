https://stackoverflow.com/questions/58489617/c-promise-set-value-fails-with-unknown-error-under-linux

원인 : -pthread 플래그가 빠져서!!

promise&future/condition_variable 등은 std::thread를 이용하며
std::thread는 pthread의 추상화계층이다. 따라서 pthread의 사용 요건인 -pthread를 사용해야 한다.
