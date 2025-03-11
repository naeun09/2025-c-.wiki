C 언어와 C++ 언어는 기본적으로 C++이 C를 기반으로 확장된 언어이지만, 문법적으로 몇 가지 중요한 차이점이 있습니다.  

### 1. **변수 선언 위치**  
- **C**: 변수는 반드시 함수의 시작 부분에서 선언해야 합니다.  
- **C++**: 변수를 코드의 어느 위치에서든 필요할 때 선언할 수 있습니다.  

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
C++은 C의 기능을 확장하여 객체지향 프로그래밍, 예외 처리, 함수 오버로딩, 동적 메모리 관리 등의 기능을 추가한 언어입니다.  
C는 시스템 프로그래밍과 같은 저수준 프로그래밍에 강점이 있고, C++은 대규모 소프트웨어 개발에 적합한 언어입니다.

더 많은 프로그래밍 관련 자료는 [[GPTOnline](https://gptonline.ai/ko/)](https://gptonline.ai/ko/)에서 확인하세요! 😊