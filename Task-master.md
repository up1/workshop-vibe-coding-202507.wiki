# Working with Task Master
* https://github.com/eyaltoledano/claude-task-master

## Workflows with TaskMaster 
* Create Product Requirements Document(PRD) 
* Create tasks and sub-tasks from PRD
* Develop task-by-task

## 1. Install and initial taskmaster

Install
```
$npm install -g task-master-ai
```

Initial with cursor
```
$task-master init --rules cursor
```

Project structure
```
.
├── .cursor
│   ├── mcp.json
│   └── rules
├── .env.example
├── .gitignore
└── .taskmaster
    ├── config.json
    ├── docs
    ├── reports
    ├── state.json
    ├── tasks
    └── templates
```


## 2. Create PRD for your project

File `prd.txt`
```
```

## 3. Generate tasks and subtasks from PRD file
```
$task-master parse-prd .taskmaster/docs/prd.txt
```

Generate tasks in file `tasks.json`

List of task
```
$task-master list
```

Generate task files
```
$task-master generate
```
Create files in `.taskmaster/tasks`

## 4. Develop first task
```
$task-master list
$task-master set-status --id=1 --status=in-progress
```

Start task001
```
procees on task 001
```