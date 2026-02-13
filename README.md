# Decision Tree Project

Java project packaged for GitHub with a clean, runnable layout.

## What it does
- Implements core data-structure / algorithm logic for Decision Tree Project.
- Includes a decision-tree implementation used by a simple analyzer program.

## How to run (no IDE required)

### Option A — Compile & Run with `javac` (recommended)
From the repo root:

```bash
# Compile
mkdir -p out
find src/main/java -name "*.java" > sources.txt
javac -d out @sources.txt

# Run
java -cp out BackPainAnalyzer
```

### Option B — Run with VS Code / IntelliJ
Open the repo folder and run the `BackPainAnalyzer` class.

## Project layout
```
src/main/java/   # source code
out/             # compiled .class files (generated)
```
