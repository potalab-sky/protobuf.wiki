# Protocol Buffer

## 언어별 library 빌드 현황
### Java
자바 프로젝트로 protobuf.jar 빌드 실패 -> maven으로 설치 ( maven repository를 통해 )
### C++
cmake로 프로젝트 빌드 
(가이드 문서: https://potalab.atlassian.net/wiki/spaces/~782727580/pages/14909478/CMake)

## 사용절차
### 1. proto 파일 작성 (proto3 기준)
1.1 proto 문법
  언어별 대응되는 자료형 (이외에도 Python, Go, Ruby, C#, PHP, Dart가 있다.)

|.proto Type	|C++ Type	|Java Type	|
|	-	|	-	|	-	|
|	double	|	double	|	double	|
|	float	|	float	|	float	|
|	int32	|	int32	|	int	|
|	int64	|	int64	|	long	|
|	uint32	|	uint32	|	int[1]	|
|	uint64	|	uint64	|	long[1]	|
|	sint32	|	int32	|	int	|
|	sint64	|	int64	|	long	|
|	fixed32	|	uint32	|	int[1]	|
|	fixed64	|	uint64	|	long[1]	|
|	sfixed32|	int32	|	int	|
|	sfixed64|	int64	|	long	|
|	bool	|	bool	|	boolean	|
|	string	|	string	|	String	|
|	bytes	|	string	|	ByteString|

1.2 작성 가이드
```
syntax = "proto3";
package tutorial;
option java_package = "com.example.tutorial";
option java_outer_classname = "AddressbookProtos";

message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;


  enum PhoneType {
    MOBILE = 0;
    HOME = 1;
    WORK = 2;
  }

  message PhoneNumber {
    string number = 1;
    PhoneType type = 2;
  }

  repeated PhoneNumber phone = 4;
}

message AddressBook {
  repeated Person person = 1;
}
```
첫째 줄은 proto 버전이 명시되어야 한다.(proto2 또는 proto3)  
지정된 package명은 c++에서는 namespace로 java에선 package로 적용된다.  
option java_는 protoc compiler로 java로 변환시 적용되는 옵션이다.(기존의 package 옵션보다 우선시함)  
데이터의 object는 message 단위로 정의가 되고, 열거형(enum)을 정의할 경우 값의 시작은 0으로 설정되어야 한다.(proto2와의 호환으로 인해)  
데이터 타입 앞의 repearted는 해당 데이터가 list로 정의됨을 의미한다.

### 2. protoc compiler로 class파일 생성   
2.1 설치 방법  
  protoc complier 설치는 c++ 프로젝트를 빌드하거나  
  https://github.com/protocolbuffers/protobuf/releases 해당 url로 접속 후 현재 os에 맞는 compiler를 다운받아 설치한다.  
  또는 homebrew로 설치 가능하다.(https://hwiyong.tistory.com/164)  
  2.2 기본 사용법 (protoc -h 를 입력하면 옵션을 확인 할 수 있다.) / protoc [OPTION] PROTO_FILES  
  brew로 설치하지 않은경우 protoc 경로를 지정해 주어야한다.  
  ./protoc --proto_path=/Users/proto/directory/path --java_out=./ protofile.proto  
  c++ 클래스의 결과물을 얻고 싶은경우 --java_out -> --cpp_out으로 변경해주면 된다.  
  
### 3. 프로젝트에서 빌드한 API(library)를 참조해 protoc compiler로 작성된 class파일을 통해 데이터 직렬화
3.1 예제 코드(1.1.2의 .proto 파일양식으로 생성한 java class)
```
public static void main(String[] args) {
        Person person = Person.newBuilder()
                .setId(123)
                .setName("clip")
                .setEmail("sky@pota")
                .addPhone(Person.PhoneNumber.newBuilder()
                          .setNumber("123-321")
                          .setType(PhoneType.HOME))
                .build();
        byte[] bytes = person.toByteArray();
        System.out.println(person.toString());
    }
```

## 직렬화 원리
