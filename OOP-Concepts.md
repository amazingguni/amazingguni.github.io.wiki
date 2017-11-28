# 면접 대비- OOP Concepts 정리

회사에서 보는 면섭을 대비해서 정리합니다.

## Procedural Programming vs. OOㅖ Programming

특정 작업을 수행하기 위한 프로그램을 작성할 때, “routine”, “procedure”으로 구성되게끔 프로그래밍하는 패러다임. 

절차 지향 프로그래밍은 프로그램의 순서와 흐름을 먼저 세우고 필요한 자료구조와 함수들을 설계하는 방식이고, 객체지향 프로그래밍은 반대로 자료구조와 이를 중심으로 한 모듈을 먼저 설계한 다음에 이들의 실행순서와 흐름을 짜는 방식이다.

## 절차 지향 프로그램의 일반적인 단점

프로시저의 크기가 켜져 분석이 어렵고 유지보수가 어려워 진다.

프로그램을 분석하기에 어렵다

대형 프로젝트에는 부적합

## encapshulation

객체 내부 데이터를 감추고 인터페이스로 제공되는 연산으로만 접근할 수 있도록 하는 것이다.

연산은 객체의 내부 데이터의 상태를 변경하는 유일한 방법이고 이를 잘 지킨 것을 캡슐화된다고 말한다.


## Information Hiding

내부의 data나 method를 외부에서 참조하지 못하게 차단하는 개념이다.

## Visibility

클래스와 클래스에 속한 attribute와 operation에 대한 다른 클래스의 접근 여부를 제어하는 것을 의미한다.

## Inheritance

클래스의 속성과 오퍼레이션을 하위 클래스에 물려주거나, 상위클래스에서 물려받는 것을 지칭한다.

## polymorphism

같은 인터페이스를 상속받은 객체는 서로 대체할 수 있어 다양한 형태로 구현될 수 있다.

> 사용자의 정의를 단순화하고 객체 간의 coupling을 낮춰준다.

## Overloading

method 이름은 같지만 매개변수 등이 다른 method를 여러개 정의하는 것을 의미한다.

## override

부모 클래스의 연산을 서브 클래스가 다시 구현하는 것을 의미한다.

## dynamic binding

어떤 요청과 그 요청을 처리할 객체를 런타임에 연결 짓는 것을 의미한다.

동일한 인터페이스를 구현한 concrete class의 instance를 런타임에 교체할 수 있다. 

dynamic binding 활용해서 override를 활용한 polymorphism을 구현할 수 있다.

## Substitutability

자식 클래스는 부모 클래스가 사용되는 곳에 변경 없이 치환할 수 있어야 한다.

## subclass, parent class

subclass가 parent class를 상속한다.

## Interface

## abstract class

모든 서브 클래스 사이의 공통되는 인터페이스를 정의합니다. abstract class는 정의한 모든 연산이나 일부 연산의 구현을 서브 클래스에게 넘깁니다. 모든 연산이 정의되지 않았기 때문에 인스턴스를 생성할 수 없습니다. 

정의만 하고 구현하지 않은 연산을 abstract operation이라 합니다.

## Concrete class

abstract class가 아닌 클래스입니다.

## class 상속과 interface 상속의 차이

1. 클래스 상속은 객체의 구현을 정의할 때 이미 정의된 객체의 구현을 바탕으로 한다. 즉 내부 구현을 공유하는 목적을 가진다.
2. 이에 반해 인터페이스 상속은 어떤 객체가 다른 객체 대신에 사용될 수 있는 경우를 지정한다.

## 인터페이스를 구현했을 때의 장점

1. 사용자가 원하는 인터페이스를 만족하는 객체라면, 사용자는 그 객체가 어떤 타입인지 알아야 할 필요가 없다.
2. 사용자는 객체를 구현하는 클래스를 알 필요가 없고, 인터페이스만 알면 된다.

그러니 인터페이스에 따라 프로그래밍을 해라

## parameterized type/Generic Class/Template

타입을 정의할 때 타입이 사용하는 다른 모든 타입을 다 지정하지 않은 채 정의하고, 사용할 때에 매개 변수로 제공하는 방식을 의미한다.

객체 지향 시스템에서 행동을 복합할 수 있는 방법 중 하나이다.

- class inheritance
- object composition
- parameterized type
