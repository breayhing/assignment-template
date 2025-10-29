# {COURSE_CODE}

{COURSE_CODE}课程作业集合

## 📚 课程信息

- **课程代码**: {COURSE_CODE}
- **学生姓名**: {STUDENT_NAME}
- **学生学号**: {STUDENT_ID}

## 📋 作业列表

| 作业编号 | 文件名 | 状态 | 备注 |
|---------|--------|------|------|
| Assignment 1 | [Assignment1/Assignment1.tex](Assignment1/Assignment1.tex) | ⏳ 进行中 | |

## 🛠️ 使用说明

### 编译作业

进入具体作业目录，运行以下命令：

```bash
cd Assignment1
pdflatex Assignment1.tex
```

### 添加新作业

在模板目录中运行：

```bash
./create_assignment.sh {COURSE_CODE} 2
```

## 📁 目录结构

```text
{COURSE_CODE}/
├── README.md                    # 本文件
├── .gitignore                   # Git忽略文件
├── Assignment1/
│   └── Assignment1.tex          # 作业1 LaTeX文件
├── Assignment2/
│   └── Assignment2.tex          # 作业2 LaTeX文件
└── ...
```

## ⚡ 快速操作

- **编译所有作业**: `find . -name "Assignment*.tex" -execdir pdflatex {} \;`
- **清理编译文件**: `find . -name "*.aux" -o -name "*.log" -o -name "*.fls" -o -name "*.fdb_latexmk" | xargs rm -f`
- **查看作业状态**: `git log --oneline`

## 📝 提交记录

每次作业更新都会自动创建Git提交记录，方便追踪进度和版本管理。