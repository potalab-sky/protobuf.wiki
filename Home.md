# Protocol Buffer

## 언어별 library 빌드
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
  protoc complier 설치는 c++ 프로젝트를 빌드하거나,  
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

## 직렬화
protocol buffer의 직렬화는 proto파일에 정의된 데이터를 기준으로 byte stream으로 변환한다.
다음은 proto 파일에 정의된 Person에 대한 스키마이다.
```
message Person {
    required string user_name        = 1;
    optional int64  favourite_number = 2;
    repeated string interests        = 3;
}
```
Person에 데이터가 다음과 같이 들어간 경우
```
{
  “userName”: “Martin”,
  “favouriteNumber”: 1337,
  “interests”: [“daydreaming”, “hacking”] 
}
```
위와 같이 proto파일이 정의되고 데이터가 들어간경우 위의 데이터의 크기는 82byte이다.  
하지만 protocol buffer의 방식으로 직렬화를 하면 33byte로 줄일 수 있다.  
<img src="https://user-images.githubusercontent.com/58679425/74804819-afb4a100-5324-11ea-9691-410bbf81a344.png" width=787 height=300 />  
https://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html  


아래의 표는 proto에서 정의된 0~5까지 정의된 데이터타입별 지정된 값이다.  
(https://developers.google.com/protocol-buffers/docs/encoding?hl=ko)
|Value|Type|Data type|
|-|-|-|
|	0	|	Varint	|	int32, int64, uint32, uint64, sint32, sint64, bool, enum	|
|	1	|	64-bit	|	fixed64, sfixed64, double	|
|	2	|	Length-delimited	|	string, bytes, embedded messages, packed repeated fields	|
|	3	|	Start group	|	groups (deprecated)	|
|	4	|	End group	|	groups (deprecated)	|
|	5	|	32-bit	|	fixed32, sfixed32, float	|

각 데이터 앞의 1byte의 상위 5bit는 proto파일에 정의된 필드값과 하위 3bit는 데이터 타입에 대한 값이 들어간다.  
그 뒤에 데이터가 문자열이면 2byte는 문자열의 길이가 저장되고 이어서 실제 문자열데이터가 들어간다.  
정수인 경우는 다음과 같은 방식에 의해 처리되고 저장된다.  
1. 기록되는 정수의 값을 2진수로 변환한뒤 7bit로 나눈다.  
2. 상위 byte를 하위 byte로 재배치한다.  
3. 나열된 byte에서 최하위 byte를 제외한 각각의 byte의 최상위 bit(most significant bit, 줄여서 msb)에 1을 기록한다.  
   (나열된 byte의 연속성을 체크하기 위함)  
필드값도 정수이기 때문에 위와같은 방식으로 처리된다.
필드값의 범위는 1 ~ 536,870,911(4byte에서 하위 3bit를 제외한 값)이고,  
19000 ~ 19999의 값은 protocol buffer의 구현을 위해 지정된 값으로 사용 할 수 없다.

참조  
https://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html  
https://developers.google.com/protocol-buffers/docs/encoding?hl=ko  
https://jeong-pro.tistory.com/190?category=793489  
