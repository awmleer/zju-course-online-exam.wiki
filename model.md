# Online Exam Model

## common

```typescript
class Teacher {
    id: number;
    name: string;
}

class Chapter { //可能需要其他组做，也可能是我们自己做
    id: number;
    exam: Exam;
    name: string;
}
```

## question

```typescript
class QuestionOption {
    value:string;
    text:string;
}

class QuestionEntry {
    id: number;
    type: string;
    description: string;
    author: Teacher;
}

class QuestionDetail extends QuestionEntry {
    options: QuestionOption[];
    //groups: QuestionGroup[];
    solution: string;
    //chapter: Chapter;
    keypoints: string[];
}
```

