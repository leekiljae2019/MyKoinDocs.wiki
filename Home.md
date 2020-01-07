# 1. Koin이란?
Koin은 Java로 구현된 Dagger과 달리 Kotlin언어로 개발된 DI 라이브러리이다.
순수 Kotlin으로만 작성되어있으며 Proxy, Annotation 프로세싱을 통한 코드 생성, 리플렉션을 사용하지 않기 때문에 가볍다.
Koin은 Kotlin에서 제공하는 DSL(Domain-Specific Language)을 활용하여, 의존성을 주입을 하기위한 똑똑하고 실용적인 
API를 만들어낼 수 있다.

## 1.1. DI(Data Injection)란?
DI는 Data Injection(의존성 주입)의 줄임말로 구성요소간의 의존 관계가 소스코드 내부가 아닌 외부 설정 파일등을 통해 정의되게하는 
디자인 패턴중 하나이다.
예를들면, 카페에서 커피를 만드는데 커피 머신이 어떤 부품으로 구성되어있는지 바리스타는 알필요가 없다는 개념과 비슷하며 이렇게 
분리시켜 놓으면 객체의 생성과 사용을 분리시킬 수 있고, 재사용이 유연해지는 장점이 있다.

## 1.2. Application & Module DSL
Koin은 Koin Application의 요소를 설명할 수 있는 몇개의 키워드를 제공한다.
  * Application DSL: Koin container 구성을 설명
  * Module DSL: 주입해야 할 구성 요소를 설명

## 1.3. Application DSL
KoinApplication 인스턴스는 Koin 컨테이너 인스턴스 구성이다. 
이를 통해 Logging, properties loading 및 modules을 구성 할 수 있다.
새로운 Koin Application을 만들기 위해서는 아래 함수들을 사용해야 한다.
  * KoinApplication { } -> KoinApplication을 생성하는 컨테이너 구성
  * startKoin { } -> KoinApplication 컨테이너를 구성하고 GlobalContext를 사용하여 등록한다.
KoinApplication 인스턴스 속성으로는 아래와 같은 함수들이 있다.
  * logger ( ) -> 사용할 레벨 및 로거 구현를 설명한다.
  * modules ( ) -> 컨테이너에 로드할 Koin 모듈의 리스트 설정 (list or varargs list)
  * properties ( ) -> HashMap 속성을 Koin 컨테이너에 로드
  * fileProperties ( ) -> 주어진 파일에서 Koin 컨테이너로 속성 로드
  * environmentProperties ( ) -> OS 환경에서 Koin 컨테이너로 속성 로드

## 1.4. KoinApplication instance: Global vs Local
위에서 볼 수 있듯이 koin 컨테이너 구성은 koinApplication 또는 startKoin 함수의 두 가지 방법으로 설명 할 수 있다.
  * koinApplication: Koin 컨테이너 인스턴스를 설명한다.
  * startKoin: Koin 컨테이너 인스턴스를 설명하고 Koin GlobalContext에 등록한다.
컨테이너 구성을 GlobalContext에 등록하면 전역 API가 이를 직접 사용할 수 있다. 
모든 KoinComponent는 Koin 인스턴스를 나타낸다. 기본적으로 GlobalContext를 사용한다.

자세한 내용은 Custom Koin 인스턴스에 대한 장을 통해 확인 가능.

## 1.5. Starting Koin
Koin을 시작한다는 것은 KoinApplication 인스턴스를 GlobalContext로 실행한다는 의미이다.
모듈로 Koin 컨테이너를 시작하려면 아래와 같이 startKoin 함수를 사용한다.

// start a KoinApplication in Global context

startKoin {

    // declare used logger

    logger()

    // declare used modules

    modules(coffeeAppModule)

}

## 1.6. Module DSL
Koin을 사용하는 Application을 만들기 위해서는 아래 함수들을 사용한다.
  * module{ // module content } -> join 모듈 생성
모듈의 콘텐트에는 아래 함수들을 사용한다.
  * factory { // definition } -> Injection하는 시점에 인스턴트 생성 (매번 생성)
  * single { // definition } -> 앱이 살아있는 동안 전역적으로 사용가능한 객체를 생성
  * get( ) -> 주입할 각 컴포넌트끼리의 의존성을 해결하기 위해 사용
  * bind( ) -> 생성할 객체를 다른 타입으로 바인딩하고 싶을때 사용
  * binds( ) -> 생성할 객체를 다른 타입들로 바인딩하고 싶을때 사용
  * scope{ // scope group }  -> 주어진 scope들 내에서만 유효한 인스턴스 생성
  * scoped{ // definition } -> 주어진 scope에서만 유효한 인스턴스 생성
