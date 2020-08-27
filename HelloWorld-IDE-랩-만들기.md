# Theia IDE 기반 Lab 의 생성

***

![msaez-logo](https://user-images.githubusercontent.com/487999/91138051-d267ae00-e6e9-11ea-918a-bd0390412d4b.png)

## Minio 파일 다운로드
Minio에 접속해서 http://35.200.116.236:9000/minio/labs/YHtest/ 

YHtest폴더를 다운로드 받습니다.

## Class 등록
VS Code로 YHtest 폴더를 열은 다음 Class_Metadata.json 파일을 클릭합니다.

```{
    "teacherId": "",
    "className": "Test Course",
    "description": "Test를 위한 과정",
	"classStartDate": "2020.08.25",
    "classEndDate": "2020.08.25",
    "openClass": true,
    "groupedUsers":[
    ],
    "labsList": [
        "1"
    ]
}
```
teacherId 는 강사 ID 이므로 강사의 gmail 주소를 적고,

className 에는 개설하고자 하는 강좌의 이름, description 에는 강좌의 대한 설명,

classStartDate 에는 강좌의 시작 날짜, classEndDate 에는 강좌의 종료 날짜,

"labsList"에는 랩의 개수 만큼 목록을 작성합니다. 현재는 랩이 한개 밖에 없기 때문에 "1"만 표기합니다.

"1"에 대한 실습 파일은 labs/1 에 작성됩니다.

## Template 만드는 방법
labs/1 에 New File을 생성하고 이름은 HelloWorld.java 로 생성합니다.
```
public class HelloWorld{
    public static void main(String args[]){
     
    }
}
```
HelloWorld.java 내용을 위와 같이 작성합니다. 기본 파일 프로젝트가 없기 때문에 템플릿으로 만드는 것입니다.

작성을 완료한 후에는 HelloWorld.java가 있는 경로에 가서 HelloWorld.zip 파일로 압축 시킵니다.

## test.sh 을 통한 테스트의 자동화와 체크포인트 연동
labs/1 에 test.sh 파일을 만든 후 컴파일을 시키기 위해 test.sh 파일에 아래와 같이 작성합니다.
```
echo "####### test: Hello, world!"
javac HelloWorld.java
java HelloWorld
echo "####### finish"

```

## Lab 등록
labs/quiz에 들어가서 Lab_Metadata.json 파일을 클릭합니다.
```
{
    "labName": "Hello World",
    "tool" : "ide",
    "labTime" : 10,
    "labScenario" : "print Hello World",
    "templateFile": "HelloWorld.zip",
    "checkPoints": [
        {
            "text": "Hello World를 출력하세요",
            "testShell": "test"
        }
    ],
    "hints": [
		{
        "text": "Hello World"
        }
	]
}

```
labName은 실습하려는 실습명을 적고 tool은 개발환경이 필요하기 때문에 ide 라고 적습니다.

labTime은 실습 시간, labScenario는 시나리오에 대해 적어줍니다.

templateFile은 위에서 작성했던 템플릿을 불러오기 위해 "templateFile": "HelloWorld.zip" 을 적어줍니다.

checkPoints 에는 앞서 작성했던 test.sh 파일을 불러오기 위해 "testShell": "test"을 적어줍니다.

## Minio 반영
수정된 파일을 반영하기 위해 저장한 후에 저장된 경로로 디렉토리 이동 후 아래와 같이 리눅스 명령어를 타이핑 합니다.

```
mc cp --recursive . minio/labs/YHtest
```


