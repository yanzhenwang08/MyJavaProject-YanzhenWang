# MyJavaProject

**Student Name:** Yanzhen Wang  
**Assignment:** Setting Up Git for a Java Project Lab  
**Course:** Java Project / PRG500

## Project Description

This is a simple Java project created for practicing Git and GitHub. The project demonstrates how to create a Java file, initialize a Git repository, stage files, commit changes, check repository status, and upload the project to GitHub.

## Project Structure

```text
MyJavaProject-YanzhenWang/
├── bin/
│   └── .gitkeep
├── lib/
│   └── .gitkeep
├── src/
│   └── HelloWorld.java
├── README.md
└── git-commands.txt
```

## How to Compile and Run

From the project root folder, run:

```bash
javac -d bin src/HelloWorld.java
java -cp bin HelloWorld
```

Expected output:

```text
Hello, Git!
```

## Git Commands Used

```bash
git --version
git config --global user.name "Yanzhen Wang"
git config --global user.email "your.email@example.com"
git init
git add .
git commit -m "Initial commit with HelloWorld.java"
git status
```
