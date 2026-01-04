# Getting Started (bash)

This guide shows how to run **ASSIS CLI** from the command line and generate your first UML diagram from a minimal Java source file.

No IDE is required.

---

## What you will need

- A **terminal**
- **JDK 17 or newer**
- A **text editor** (any: `vi`, `nano`, VS Code, etc.)

<!--
> If you need help installing Java or configuring your environment, see:  
> **Setup and Installation** (separate document).
-->

---

## Step 1: Open a terminal

Open your system terminal.

> [!TIP]
> If you are using PowerShell... please don't! 😄.
>
> (Just kidding — ASSIS works there too, but examples assume a Unix-like shell.)
---

## Step 2: Create a working directory

```bash
mkdir assis-gs
cd assis-gs
```

This directory will hold:
- a Java source file (A.java)
- a PlantUML file (docs/diagrams/src/class-diagram.puml)
- the ASSIS CLI JAR file (assis.jar)
---

## Step 3: Download ASSIS

Download the ASSIS jar file from ASSIS GitHub Releases:

```bash
wget https://github.com/masmangan/assis/releases/download/v0.9.2/assis-cli-0.9.2.jar -O assis.jar
```

If `wget` is not available, you may use:

```bash
curl https://github.com/masmangan/assis/releases/download/v0.9.2/assis-cli-0.9.2.jar -O assis.jar
```

Or download the file manually from the GitHub Releases page and save it as assis.jar.

---

## Step 4: Verify ASSIS is working

Run:

```bash
java -jar assis.jar --version
```

You should see the ASSIS version printed on the terminal.

✔ **Quick check:** if this works, ASSIS is correctly installed.

---

## Step 5: Create a minimal Java file

Create a file named `A.java` with a single class.

Using the command line:

```bash
cat <<EOF > A.java
class A {
}
EOF
```

This creates a simple Java type to analyze.

---

## Step 6: Run ASSIS

Run ASSIS in the current directory:

```bash
java -jar assis.jar
```

ASSIS will:
- Scan Java source files in the current folder.
- Generate UML diagrams in PlantUML format in the `docs/diagrams/src/` folder.

> [!TIP]
> Make your life easier, make an alias to run ASSIS:
> ```bash
> alias assis='java -jar assis.jar'
> ```
> So you can just:
> ```bash
> assis
> ```
> You may add this alias to your ~/.bashrc or ~/.zshrc.
---

## Step 7: Open the generated diagram

Look for the generated `class-diagram.puml` file:

```text
@startuml
class A {
}
@enduml
```

✔ You are done.

You have successfully generated a PlantUML class diagram from Java source code.

> [!TIP]
> If you can't help yourself, check the ASSIS options:
> ```bash
> java -jar assis.jar --help
> ```
> In this guide, we effectively did:
> ```bash
> java -jar assis.jar -sourcepath . -d docs/diagrams/src/
> ```
> But ASSIS does this by default, since this guide has no `src/main/java` or `src/` folders.
>
---

<!--
## What’s next?

From here, you can:

- Run ASSIS on **another Java codebase**
- Try the **VS Code Quick Start**
- Try the **Eclipse Quick Start**
- Use a PlantUML **viewer** to see the diagram
- Use a PlantUML **export tool** to generate an image of the diagram
- Read the **User Manual**
- Learn how to **interpret ASSIS diagrams**

-->

---

## Found a problem?

If something did not work as expected, please report it:

👉 ASSIS GitHub Issues  
https://github.com/masmangan/assis/issues

<!--
When reporting an issue, include:
- Your operating system
- Java version (`java -version`)
- ASSIS version
- The command you ran
- a screenshot of the error message
- Any error message
-->

---

## Final note

ASSIS is a **static analysis tool**.

It does not:
- execute Java code
- require a build
- depend on frameworks
- infer runtime behavior

It simply reads Java source files and exposes their structure.
