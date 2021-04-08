# Rule

## Commit Rule

### **Feat**

- 기능 추가
- 기능 수정 (버그 외)

### **Add**

- 파일 추가
- 기능 추가와 함께 사용 시 [Add]가 상위

**예시**

```
[Add] todo.js 작성

   - [Feat] render()
   - [Feat] createTodo()
   - [Feat] foo()
```

### **Chore**

- 환경 설정

### **Fix**

- 디버그

### **Docs**

- README

### **Style**

- CSS

### **Refactor**

- 리팩토링
- 기능이 변경되지만 리팩토링 목적일 경우 Refactor, 하부 변경사항은 Feat

**예시**

```
[Refactor] todo.js 리팩토링

   - [Feat] render()
   - [Feat] createTodo()
   - [Feat] foo()
```

___

## Branch Rule

### main

- 배포가 가능한 브랜치

### develop

- 개발단계에서 main이 되는 브랜치

### feature

- 기능별로 분기가 되는 브랜치  

> feature-frame / feature-head / feature-todo-list / feature-todo-item / feature-management

### 스텝

1. develop에서 feature 브랜치를 생성 
2. feature에 대한 개발을 진행, 수시로 커밋을 작성.
3. feature 작업 중 develop의 변동이 생기면 rebase 후 개발 진행
4. feature가 완료되면 develop으로 pr 요청 및 merge
5. develop에 반영된 feature 브랜치 삭제
6. 1번부터 다시 진행

___

## Naming Rule

## File & Directory Name

### 파일

- 컴포넌트
    - 카멜케이스 ex) <code>ToDoItem</code> 
- 컴포넌트 외
    - 케밥케이스 ex) <code>package-lock.json</code> 

### 디렉토리

- 케밥케이스 ex) <code> package-lock.json </code>

___

## Variable Name

### 생성

- 접두사 create ex) <code> createTodo </code> 

### 수정

- 접두사 update ex) <code> updateTitle, updateContent </code> 

### 삭제

- 접두사 remove ex) <code> removeItem </code> 

### 조회 

- 접두사 get ex) <code> getTodos </code> 

### 이벤트

- 접두사 on ex) <code> onToggle </code>

### API 요청 관련 

> 생성 - 접두사 save ex) <code> saveTodo </code>  
> 수정 - 접두사 update ex) <code> getTodos </code>   
> 삭제 - 접두사 delete ex) <code> delete </code> 

___

## Work Rule

Work Rule

1. main에서 develop 브랜치를 생성
2. develop에서 feature 브랜치를 만들고, 각자 분담하여 기능 개발
3. 기능 개발 중 하루 1커밋 이상
4. 기능 개발이 완료되면 feature에서 develop으로 PR 후 이슈에 등록
5. merge 후 완료된 feature 삭제, 진행 중인 feature는 develop에서 pull 진행
6. 일주일에 1~3회 develop을 upstream json-team으로 PR
7. upstream에 merge 대기 중에는 문서 정리 진행
8. PR이 완료된 후 main으로 rebase 후 develop에 반영
9. 진행 중인 feature는 develop에서 pull 진행
10. 작업 재개

