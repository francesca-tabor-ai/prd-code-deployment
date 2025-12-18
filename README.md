# Glow PRD Pipeline - AI-Native Code Generation System

An AI-powered development pipeline that automatically transforms Product Requirements Documents (PRDs) into production-ready code, tests, and specifications for financial services applications.

[![CI/CD Pipeline](https://github.com/francesca-tabor-ai/prd-code-deployment/actions/workflows/ai-native-pipeline.yml/badge.svg)](https://github.com/francesca-tabor-ai/prd-code-deployment/actions)

---

## 🎯 Overview

The Glow PRD Pipeline is an end-to-end automated development system that:

- **Converts business requirements** (PRDs) into structured JSON specifications
- **Generates production code** from specifications (C#, Python, or other languages)
- **Creates comprehensive test suites** with unit, integration, and golden tests
- **Performs AI-powered code reviews** for quality, security, and compliance
- **Validates prompt consistency** to prevent regressions across pipeline changes

**Built for**: Financial services applications with strict compliance, audit, and security requirements.

---

## 📁 Project Structure

```
prd-code-deployment/
├── src/                          # Generated and source code
│   ├── Generated/                # AI-generated C# code
│   │   ├── ClaimsController.cs   # Auto-generated API controllers
│   │   └── Models.cs             # Auto-generated data models
│   ├── app.py                    # Flask API runner
│   └── Program.cs                # C# entry point
│
├── scripts/                      # AI pipeline scripts
│   ├── prd_to_spec.py           # PRD → JSON specification
│   ├── spec_to_code.py          # Specification → code generation
│   ├── generate_tests.py        # Test suite generation
│   ├── ai_code_review.py        # AI code quality review
│   ├── prompt_regression.py     # Prompt consistency validation
│   └── config.py                # Configuration management
│
├── specs/                        # Specification files
│   ├── chatbot.json             # Sample chatbot spec
│   ├── claims-auto-approval.json # Sample claims spec
│   └── generated/               # AI-generated specs
│       └── specification.json
│
├── tests/                        # Test suites
│   ├── Generated/               # AI-generated tests
│   │   ├── ClaimsControllerTests.cs
│   │   └── golden_tests.json    # Golden/snapshot tests
│   └── Glow.Claims.Api.Tests.csproj
│
├── .github/workflows/           # CI/CD automation
│   └── ai-native-pipeline.yml   # GitHub Actions workflow
│
├── docker-compose.yml           # Local testing environment
├── Dockerfile                   # Production container
├── Dockerfile.test              # Test container
├── Makefile                     # Command shortcuts
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- .NET 6.0+ SDK (for C# generation)
- OpenAI API key
- Docker (optional, for containerized testing)

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/francesca-tabor-ai/prd-code-deployment.git
cd prd-code-deployment
```

2. **Install Python dependencies:**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables:**
```bash
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY
```

4. **Run the full setup:**
```bash
make setup
```

---

## 💡 Usage

### Option 1: Using Makefile (Recommended)

```bash
# View all available commands
make help

# Run the complete pipeline
make test

# Test individual stages
make test-spec      # PRD → Specification
make test-code      # Specification → Code
make test-tests     # Test Generation
make test-review    # AI Code Review
make test-regression # Prompt Consistency

# View generated outputs
make view-spec      # View specification.json
make view-code      # View generated code

# Clean up generated files
make clean
```

### Option 2: Manual Pipeline Execution

**Step 1: Convert PRD to Specification**
```bash
python scripts/prd_to_spec.py \
  --input prds/claims-auto-approval.md \
  --output specs/generated/specification.json
```

**Step 2: Generate Code from Specification**
```bash
python scripts/spec_to_code.py \
  --spec specs/generated/specification.json \
  --output src/Generated/ \
  --language csharp
```

**Step 3: Generate Tests**
```bash
python scripts/generate_tests.py \
  --spec specs/generated/specification.json \
  --code src/Generated/ \
  --output tests/Generated/
```

**Step 4: Run AI Code Review**
```bash
python scripts/ai_code_review.py \
  --code src/Generated/ \
  --spec specs/generated/specification.json \
  --output review-report.json
```

**Step 5: Validate Prompt Consistency**
```bash
python scripts/prompt_regression.py \
  --spec specs/generated/specification.json \
  --baseline tests/Generated/golden_tests.json
```

### Option 3: Docker Compose

```bash
# Run the entire pipeline in Docker
docker-compose up

# Run specific stage
docker-compose run spec-generator
docker-compose run code-generator
docker-compose run test-generator
```

### Option 4: Run the Flask API

```bash
# Start the generated API
python src/app.py

# Test the health endpoint
curl http://localhost:5000/health

# Test the claims endpoint
curl -X POST http://localhost:5000/api/v1/claims/screen-damage/approve \
  -H "Content-Type: application/json" \
  -d '{"claim_id": "12345", "damage_type": "screen", "cost": 150}'
```

---

## 🔧 Configuration

### Environment Variables

Create a `.env` file with:

```bash
# Required
OPENAI_API_KEY=sk-...

# Optional
OPENAI_MODEL=gpt-4-turbo-preview
OPENAI_TEMPERATURE=0.2
OUTPUT_DIR=src/Generated
SPEC_DIR=specs/generated
TEST_DIR=tests/Generated
```

### Pipeline Configuration

Edit `scripts/config.py` to customize:

- **AI Models**: Choose GPT-4, GPT-3.5, or other models
- **Temperature**: Control output randomness (0.0-1.0)
- **Output Formats**: C#, Python, TypeScript, etc.
- **Compliance Rules**: FCA, GDPR, PCI-DSS requirements
- **Code Style**: Formatting, naming conventions

---

## 🧪 Testing

### Local Testing

```bash
# Run all tests
make test

# Run specific test suites
dotnet test tests/Glow.Claims.Api.Tests.csproj
pytest tests/ -v

# Run with coverage
make test-coverage
```

### CI/CD Testing

The pipeline automatically runs on:
- Pull requests to `main`
- Pushes to `main` branch
- Manual workflow dispatch

View results at: https://github.com/francesca-tabor-ai/prd-code-deployment/actions

### Docker Testing

```bash
# Build test container
docker build -f Dockerfile.test -t glow-pipeline-test .

# Run tests in container
docker run glow-pipeline-test

# Or use docker-compose
docker-compose run test
```

---

## 📋 Pipeline Stages

### 1. PRD → Specification (`prd_to_spec.py`)

**Input**: Markdown PRD with business requirements  
**Output**: Structured JSON specification  
**Includes**:
- API contracts (methods, endpoints, versions)
- Input/output schemas with validation rules
- Business logic and decision rules
- Compliance requirements (FCA, GDPR, PCI)
- Error handling and edge cases

### 2. Specification → Code (`spec_to_code.py`)

**Input**: JSON specification  
**Output**: Production-ready code (C#, Python, etc.)  
**Features**:
- RESTful API controllers
- Data models with validation
- Business logic implementation
- Error handling and logging
- Security controls (auth, sanitization)
- Compliance checks

### 3. Test Generation (`generate_tests.py`)

**Input**: Specification + generated code  
**Output**: Comprehensive test suite  
**Includes**:
- Unit tests for all business logic
- Integration tests for API endpoints
- Golden/snapshot tests for regression
- Edge case and error scenario tests
- Security and compliance tests

### 4. AI Code Review (`ai_code_review.py`)

**Input**: Generated code + specification  
**Output**: Quality assessment report  
**Reviews**:
- Code quality and maintainability
- Security vulnerabilities
- Compliance with regulations
- Performance considerations
- Best practices adherence

### 5. Prompt Regression (`prompt_regression.py`)

**Input**: Current spec + baseline golden tests  
**Output**: Consistency validation report  
**Validates**:
- Output consistency across prompt changes
- No unintended behavior changes
- Deterministic results
- Backward compatibility

---

## 🔒 Security & Compliance

### Built-in Security Features

- **Input Validation**: All inputs sanitized and validated
- **Output Encoding**: XSS/injection prevention
- **Authentication**: JWT/OAuth support
- **Rate Limiting**: DDoS protection
- **Audit Logging**: All operations logged
- **PII Protection**: GDPR-compliant data handling

### Compliance Support

- **FCA (Financial Conduct Authority)**: UK financial regulations
- **GDPR**: EU data protection requirements
- **PCI-DSS**: Payment card security standards
- **SOC 2**: Security and availability controls
- **Audit Trails**: Complete operation history

### Code Review Checks

- OWASP Top 10 vulnerabilities
- SQL injection prevention
- XSS attack prevention
- Authentication bypass risks
- Insecure deserialization
- Sensitive data exposure

---

## 🛠️ Development

### Adding New Pipeline Stages

1. Create a new script in `scripts/`
2. Follow the existing pattern (config, OpenAI client, prompts)
3. Add validation and error handling
4. Update the Makefile with new targets
5. Add to CI/CD workflow
6. Document in this README

### Customizing Prompts

Edit the `SYSTEM_PROMPT` constants in:
- `scripts/prd_to_spec.py` - Specification generation
- `scripts/spec_to_code.py` - Code generation
- `scripts/generate_tests.py` - Test generation
- `scripts/ai_code_review.py` - Review criteria

### Supporting New Languages

1. Add language-specific templates to `spec_to_code.py`
2. Create corresponding test generation logic
3. Update Docker images if needed
4. Add language-specific linting/formatting

---

## 📊 Monitoring & Observability

### Metrics Tracked

- **Pipeline Success Rate**: % of successful runs
- **Generation Time**: Time per pipeline stage
- **Code Quality Scores**: AI review ratings
- **Test Coverage**: Generated test completeness
- **Prompt Consistency**: Regression test pass rate

### Logging

All stages produce structured JSON logs:
```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "stage": "spec_to_code",
  "status": "success",
  "duration_seconds": 12.5,
  "input_file": "specification.json",
  "output_files": ["ClaimsController.cs", "Models.cs"],
  "metrics": {
    "lines_of_code": 350,
    "functions_generated": 12
  }
}
```

---

## 🐛 Troubleshooting

### Common Issues

**Issue**: `OpenAI API key not found`
```bash
# Solution: Set environment variable
export OPENAI_API_KEY=sk-your-key-here
# Or add to .env file
```

**Issue**: `Module not found: openai`
```bash
# Solution: Install dependencies
pip install -r requirements.txt
```

**Issue**: Generated code doesn't compile
```bash
# Solution: Check specification validity
python scripts/validate_spec.py --spec specs/generated/specification.json

# Review AI code review output
python scripts/ai_code_review.py --code src/Generated/
```

**Issue**: Tests fail after code generation
```bash
# Solution: Regenerate tests
make test-tests

# Check golden test baselines
make test-regression
```

---

## 🚢 Deployment

### Production Deployment

```bash
# Build production container
docker build -t glow-claims-api:latest .

# Run container
docker run -p 5000:5000 \
  -e OPENAI_API_KEY=sk-... \
  glow-claims-api:latest
```

### CI/CD Pipeline

The GitHub Actions workflow automatically:
1. Runs all pipeline stages on push/PR
2. Generates code and tests
3. Runs AI code review
4. Validates prompt consistency
5. Deploys to staging (on main branch)

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: glow-claims-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: glow-claims-api
  template:
    spec:
      containers:
      - name: api
        image: glow-claims-api:latest
        ports:
        - containerPort: 5000
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: openai-secret
              key: api-key
```

---

## 📚 Additional Resources

### Documentation

- [Pipeline Architecture](docs/ARCHITECTURE.md)
- [Specification Schema](docs/SPEC_SCHEMA.md)
- [Prompt Engineering Guide](docs/PROMPTS.md)
- [Security Best Practices](docs/SECURITY.md)

### Examples

- [Sample PRD](prds/claims-auto-approval.md)
- [Sample Specification](specs/claims-auto-approval.json)
- [Generated Code Examples](src/Generated/)

### Related Projects

- [Glow Financial Platform](https://github.com/glow-financial)
- [AI Code Review Tools](https://github.com/ai-code-review)
- [LangChain](https://github.com/langchain-ai/langchain)

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style (Black for Python, .NET conventions for C#)
- Add tests for new features
- Update documentation
- Run `make test` before submitting PR
- Add changelog entry

---

## 📄 License

This project is proprietary software owned by Glow Financial Services.  
All rights reserved. Unauthorized copying or distribution is prohibited.

For licensing inquiries, contact: legal@glowfinancial.com

---

## 🙋 Support

### Getting Help

- **Issues**: [GitHub Issues](https://github.com/francesca-tabor-ai/prd-code-deployment/issues)
- **Discussions**: [GitHub Discussions](https://github.com/francesca-tabor-ai/prd-code-deployment/discussions)
- **Email**: support@glowfinancial.com
- **Slack**: [#glow-prd-pipeline](https://glowfinancial.slack.com)

### Maintainers

- **Francesca Tabor** - [@francesca-tabor-ai](https://github.com/francesca-tabor-ai)
- **Contributors** - [See all contributors](https://github.com/francesca-tabor-ai/prd-code-deployment/graphs/contributors)

---

## 🗺️ Roadmap

### Q1 2025
- [ ] Multi-language support (TypeScript, Go, Rust)
- [ ] Visual PRD editor
- [ ] Real-time collaboration features
- [ ] Enhanced security scanning

### Q2 2025
- [ ] Cloud deployment automation (AWS, Azure, GCP)
- [ ] Performance optimization
- [ ] Cost tracking and optimization
- [ ] Advanced prompt engineering tools

### Q3 2025
- [ ] Self-healing code generation
- [ ] Automated dependency updates
- [ ] Integration with major IDEs
- [ ] Enterprise features (SSO, RBAC)

---

**Built with ❤️ by Glow Financial Services**  
**Powered by OpenAI GPT-4 & LangChain**

*Last Updated: December 18, 2025*
