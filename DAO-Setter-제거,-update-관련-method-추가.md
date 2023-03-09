### ◎ 기존 작성 방법
- Entity에서 모든 field에 대해 getter, setter를 만듦
  - 생성자는 NoArgsConstructor 이용
- Service Layer에서 setter를 이용해 DAO에 있는 정보를 업데이트 함

### ◎ 기존 작성 방법의 문제점
- DAO의 Setter를 사용하기 때문에 변경이 안되어야 하는 정보도 손쉽게 변경할 수 있다.
- DAO의 내부 field 값이 바뀌게 된다면, setter를 사용한 이외 파일에서도 많은 코드들을 바꿔야 한다.
- 

### ◎ Refactoring 중점 사항

### ◎ Refactoring 효과