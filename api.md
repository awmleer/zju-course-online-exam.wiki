# Online Exam Api

## Note

### Permission

权限分为以下三种：

- `none` 无需权限

- `login` 只要是登录用户就可以访问
- `teacher` 需要登录为教师
- `student` 需要登录为学生

如果接口未注明权限，则默认是`login`。

### Error Handling

出现excepted error会返回http状态码为444、body为文字报错信息的响应。

出现unexcepted error会返回http状态码为500的响应。

## Account

### /account/profile/ `GET`

```
User
```

### /account/fake-login/ `POST`

data:

```
{
    id,
    name,
    type
}
```

## Question

### /question/list/ `GET`

permission: teacher

response:

```typescript
QuestionEntry[]
```

### /question/{question-id}/ `GET`

permission: teacher

response:

```
QuestionDetail
```

### /question/create/ `POST`

permission: teacher

data:

```typescript
{
    type: string;
    description: string;
    options: QuestionOption[];
    solution: string;
    keypoints: string[];
}
```

### /question/{question-id}/update/ `POST`

permission: teacher

data:

```typescript
{
    type: string;
    description: string;
    options: QuestionOption[];
    solution: string;
    keypoints: string[];
}
```

### /question/{question-id}/delete/ `GET`

permission: teacher

### /question/group/list/ `GET`

permission: teacher

response:

```
QuestionGroupEntry[]
```

### /question/group/{question-group-id}/ `GET`

permission: teacher

response:

```
QuestionGroupDetail
```

### /question/group/create/ `POST`

permission: teacher

data:

```typescript
{
	name: string;
    questionIds: number[];
}
```

### /question/group/{question-group-id}/update/ `POST`

permission: teacher

data:

```typescript
{
	name: string;
    questionIds: number[];
}
```

### /question/group/{question-group-id}/delete/ `GET`

permission: teacher

## Exam

### /exam/list/ `GET`

response:

```
ExamEntry[]
```

note:

如果用户是教师，返回的是所有的考试；如果用户是学生，返回的是该学生相关的考试。

### /exam/{exam-id}/ `GET`

permission: teacher

response:

```
ExamDetail
```

### /exam/create/ `POST`

permission: teacher

data:

```
{
    name: string;
    description: string;
    displayStartTime: time;
    displayEndTime: time;
    availableStartTime: time;
    availableEndTime: time;
    course: Course;
    questions: QuestionDetail[];
}
```

### /exam/{exam-id}/update/ `POST`

permission: teacher

data:

```
{
    name: string;
    description: string;
    displayStartTime: time;
    displayEndTime: time;
    availableStartTime: time;
    availableEndTime: time;
    course: Course;
    questions: QuestionDetail[];
}
```

### /exam/{exam-id}/delete/ `GET`

permission: teacher

### /exam/{exam-id}/participate/ `GET`

response:

```
ExamPaper
```

### /exam/{exam-id}/submit/ `POST`

data:

```
string[]
```

