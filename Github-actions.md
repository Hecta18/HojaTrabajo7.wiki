# Tips given by ChatGPT:

## **"Java with Maven" by GitHub Actions**  
The **"Java with Maven"** action automates the process of **building, testing, and packaging** a Java project using **Apache Maven** in a GitHub Actions workflow.

---

### **🔹 What Does It Do?**
This action typically performs the following steps:  
1. **Checkout the repository** – Clones your repository into the runner.  
2. **Set up JDK** – Installs the specified Java version.  
3. **Set up Maven** – Ensures that Maven is installed and configured.  
4. **Build the project** – Runs `mvn clean package` to compile the code and create a JAR/WAR.  
5. **Run unit tests** – Executes `mvn test` to validate the code.  
6. **Upload test results** (if applicable) – Can integrate with GitHub’s test reporting.  
7. **(Optional) Deploy artifacts** – Can be extended to publish packages.  

---

### **📜 Sample Workflow for Java with Maven**
```yaml
name: Java CI with Maven

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'  # Can be 'zulu', 'adopt', etc.
          java-version: '17'
          cache: 'maven'  # Speeds up builds by caching dependencies

      - name: Build with Maven
        run: mvn clean package

      - name: Run tests
        run: mvn test
```

---

### **🔹 Why Use "Java with Maven" in GitHub Actions?**
✅ **Automates builds & tests** in a CI/CD pipeline.  
✅ **Ensures code quality** by running tests on every push & pull request.  
✅ **Speeds up development** with dependency caching.  
✅ **Supports publishing artifacts** (e.g., JARs, reports).

## **"CodeQL Analysis" by GitHub**  
The **"CodeQL Analysis"** action is a **GitHub security feature** that automatically scans your code for **security vulnerabilities and coding errors**. It is widely used to identify **SQL injections, buffer overflows, command injections, and other security flaws** in repositories.

---

### **🔹 What Does It Do?**  
This action performs **static code analysis** using **CodeQL**, a powerful query language developed by GitHub.  

1. **Initialize CodeQL** – Sets up the CodeQL environment.  
2. **Autodetect Languages** – Identifies supported programming languages in the repository.  
3. **Build the Codebase** – Ensures all files are analyzed (especially in compiled languages like Java or C++).  
4. **Run CodeQL Queries** – Executes predefined security and quality queries.  
5. **Upload Results to GitHub Security Dashboard** – Findings are reported under **Security → Code scanning alerts** in the GitHub repository.  

---

### **📜 Sample Workflow for CodeQL Analysis**
```yaml
name: "CodeQL Analysis"

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 12 * * 1'  # Runs every Monday at 12:00 UTC

jobs:
  analyze:
    name: Analyze Code with CodeQL
    runs-on: ubuntu-latest

    permissions:
      security-events: write  # Required to upload security scan results

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: 'java,javascript'  # Specify your project's languages

      - name: Build the project
        run: mvn clean install  # Adjust if using Gradle, npm, etc.

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

---

### **🔹 Why Use CodeQL Analysis?**
✅ **Identifies security vulnerabilities** early in development.  
✅ **Works with multiple languages** (Java, JavaScript, Python, C++, etc.).  
✅ **Automates security scanning** on every push or PR.  
✅ **Integrates with GitHub Security Dashboard** for easy monitoring.  