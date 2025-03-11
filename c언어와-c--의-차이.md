# C언어의 정의
C 언어는 C++ 프로그래밍 언어 보다 오래되고, 널리 사용되고 있으며, 운영 체제나 언어 처리계 등의 시스템 기술에 적합한 프로그래밍 언어이다. 1972년 미국 벨 연구소의 Dennis Ritchie가 새로운 버전의 유닉스(Unix)를 개발하기 위한 목적으로 설계했다.


***

# C++의 정의
C++는 C 언어의 확장판이라고도 한다. 하위 수준인 C 언어를 기반으로 하지만, 속도나 효율성 저하 없이 C 언어를 개선했다. C++는 덴마크의 컴퓨터 과학자인 Bjarne Stroustrup이 개발하여 1985년 출시되었다. 운영체제 개발에서 C 언어와 함께 사용되며, 고수준의 서버 및 PC 소프트웨어에서도 사용한다.


***


C 언어와 C++ 언어는 기본적으로 C++이 C를 기반으로 확장된 언어이지만, 문법적으로 몇 가지 중요한 차이점이 있다.

### 1. **변수 선언 위치**  
- **C**: 변수는 반드시 함수의 시작 부분에서 선언해야 한다.
- **C++**: 변수를 코드의 어느 위치에서든 필요할 때 선언할 수 있다.  

```c
// C 언어
#include <stdio.h>
int main() {
    int x = 10;  // 변수 선언 (함수 시작 부분)
    printf("%d\n", x);
    return 0;
}
```

```cpp
// C++ 언어
#include <iostream>
int main() {
    int x = 10;
    std::cout << x << std::endl;

    int y = 20;  // 필요한 곳에서 변수 선언 가능
    std::cout << y << std::endl;
    return 0;
}
```

---

### 2. **입출력 방식**
- **C**: `printf`와 `scanf`를 사용  
- **C++**: `cout`과 `cin`을 사용  

```c
// C 언어
#include <stdio.h>
int main() {
    int a;
    printf("숫자 입력: ");
    scanf("%d", &a);
    printf("입력한 숫자: %d\n", a);
    return 0;
}
```

```cpp
// C++ 언어
#include <iostream>
int main() {
    int a;
    std::cout << "숫자 입력: ";
    std::cin >> a;
    std::cout << "입력한 숫자: " << a << std::endl;
    return 0;
}
```

---

### 3. **함수 오버로딩 지원 여부**
- **C**: 함수 오버로딩 미지원  
- **C++**: 함수 오버로딩 지원  

```cpp
// C++에서 함수 오버로딩 가능
#include <iostream>
void print(int x) { std::cout << "정수: " << x << std::endl; }
void print(double x) { std::cout << "실수: " << x << std::endl; }
int main() {
    print(10);
    print(3.14);
    return 0;
}
```

---

### 4. **객체지향 프로그래밍 지원**
- **C**: 구조체(struct)만 지원, 클래스(class) 없음  
- **C++**: 객체지향 프로그래밍(OOP) 지원, 클래스 및 생성자/소멸자 지원  

```cpp
// C++ 클래스 예제
#include <iostream>
class Car {
public:
    std::string brand;
    Car(std::string b) { brand = b; }  // 생성자
    void show() { std::cout << "브랜드: " << brand << std::endl; }
};
int main() {
    Car myCar("BMW");
    myCar.show();
    return 0;
}
```

---

### 5. **메모리 할당 방식**
- **C**: `malloc()`, `free()` 사용  
- **C++**: `new`, `delete` 사용  

```c
// C 언어 동적 메모리 할당
#include <stdio.h>
#include <stdlib.h>
int main() {
    int *p = (int*)malloc(sizeof(int));  
    *p = 100;
    printf("%d\n", *p);
    free(p);
    return 0;
}
```

```cpp
// C++ 동적 메모리 할당
#include <iostream>
int main() {
    int* p = new int(100);
    std::cout << *p << std::endl;
    delete p;
    return 0;
}
```

---

### 6. **참조(Reference) 사용 가능 여부**
- **C**: 포인터만 존재  
- **C++**: 참조(Reference) 개념 추가  

```cpp
// C++ 참조 예제
#include <iostream>
int main() {
    int a = 10;
    int &b = a;  // 참조 변수 선언
    b = 20;
    std::cout << a << std::endl;  // 출력: 20
    return 0;
}
```

---

### 7. **예외 처리 (Exception Handling)**
- **C**: 예외 처리 기능 없음  
- **C++**: `try-catch`를 이용한 예외 처리 가능  

```cpp
// C++ 예외 처리
#include <iostream>
int main() {
    try {
        throw "에러 발생!";
    } catch (const char* msg) {
        std::cout << "예외: " << msg << std::endl;
    }
    return 0;
}
```

---

### **결론**
