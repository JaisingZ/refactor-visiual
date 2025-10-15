# Refactor Visual

A Spring Boot application for visual code refactoring assistance.

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Build and Run](#build-and-run)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## 🎯 About

Refactor Visual is a Spring Boot application designed to assist with visual code refactoring. This project provides a foundation for building tools that help developers visualize and improve their code structure.

## ✨ Features

- Spring Boot 3.5.5 framework
- Java 21 support
- Gradle build system
- JUnit 5 testing framework
- Ready for extension and customization

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java 21** or higher
- **Gradle 8.x** (or use the included Gradle wrapper)
- **Git** (for version control)

## 🛠 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/JaisingZ/refactor-visiual.git
   cd refactor-visiual
   ```

2. Make the Gradle wrapper executable (on Unix-like systems):
   ```bash
   chmod +x ./gradlew
   ```

3. Build the project:
   ```bash
   ./gradlew build
   ```

## 🚀 Usage

### Running the Application

To start the application:

```bash
./gradlew bootRun
```

Or using Java directly after building:

```bash
java -jar build/libs/refactor-visiual-0.0.1-SNAPSHOT.jar
```

The application will start on the default port (8080). You can access it at:
```
http://localhost:8080
```

### Configuration

The application configuration can be modified in:
- `src/main/resources/application.properties`

Currently, the application uses default Spring Boot settings.

## 📁 Project Structure

```
refactor-visiual/
├── build.gradle                 # Gradle build configuration
├── settings.gradle              # Gradle settings
├── gradlew                      # Gradle wrapper (Unix)
├── gradlew.bat                  # Gradle wrapper (Windows)
├── HELP.md                      # Spring Boot help documentation
├── README.md                    # This file
├── gradle/
│   └── wrapper/                 # Gradle wrapper files
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/test/refactorvisiual/
│   │   │       └── RefactorVisiualApplication.java  # Main application class
│   │   └── resources/
│   │       └── application.properties               # Application configuration
│   └── test/
│       └── java/
│           └── com/test/refactorvisiual/
│               └── RefactorVisiualApplicationTests.java  # Test class
└── .aiassistant/
    └── rules/                   # AI assistant rules
```

## 🔧 Build and Run

### Build Commands

```bash
# Clean and build
./gradlew clean build

# Build without tests
./gradlew build -x test

# Create executable JAR
./gradlew bootJar
```

### Development Commands

```bash
# Run in development mode
./gradlew bootRun

# Run with specific profile
./gradlew bootRun --args='--spring.profiles.active=dev'
```

## 🧪 Testing

Run all tests:
```bash
./gradlew test
```

Run tests with coverage:
```bash
./gradlew test jacocoTestReport
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style

Please follow the project's coding standards defined in `.aiassistant/rules/Project Code Review Guidelines.md`:

- Use clear, descriptive names
- Keep functions focused and concise
- Include comments for complex logic
- Follow consistent formatting
- Write tests for new functionality

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

- GitHub: [@JaisingZ](https://github.com/JaisingZ)
- Project Link: [https://github.com/JaisingZ/refactor-visiual](https://github.com/JaisingZ/refactor-visiual)

## 🙏 Acknowledgments

- Spring Boot team for the excellent framework
- Contributors and the open-source community

---

*This project is under active development. Features and documentation are continuously being improved.*