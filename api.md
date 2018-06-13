# Online Exam Api

## permission

权限分为以下三种：

- `login` 只要是登录用户就可以访问
- `teacher` 需要登录为教师
- `student` 需要登录为学生

## question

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



