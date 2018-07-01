# Online Exam Model

## Account

```typescript
class User {
    id: number;
    name: string;
    type: 'teacher'|'student';
}
```

## Common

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

## Question

```typescript
class QuestionOption {
    key:string;
    content:string;
}

class QuestionEntry {
    id: number;
    type: string;
    description: string;
    author: Teacher;
}

class QuestionForExam extends QuestionEntry {
    options: QuestionOption[];
}

class QuestionDetail extends QuestionForExam {
    //groups: QuestionGroup[];
    solution: string;
    //chapter: Chapter;
    keypoints: string[];
}

class QuestionGroupEntry {
    id: number;
    name: string;
}

class QuestionGroupDetail extends QuestionGroupEntry {
    questions: QuestionEntry[];
}

class ExamEntry {
    id: number;
    name: string;
    description: string;
    displayStartTime: time;
    displayEndTime: time;
    availableStartTime: time;
    availableEndTime: time;
    createAt: time;
    course: Course;
}

class ExamDetail extends ExamEntry {
    questions: QuestionDetail[];
    //participation?: ExamParticipation;
}

class ExamParticipation {
    id: number;
    user: User;//maybe student?
    startTime: time;
    endTime: time;//如果是null表示没有交卷
    score: number;
    exame: Exam;
	answer: json;
}

class ExamPaper extends ExamEntry {
    questions: QuestionForExam[];
}
```

