# DSPy Tutorial Repository

This repository contains comprehensive tutorials and experiments for learning DSPy (Declarative Self-improving Python), a framework for building and optimizing LLM applications through systematic prompt engineering and optimization.

## 📚 Notebooks Overview

This repository contains two main Jupyter notebooks that provide hands-on learning experiences with DSPy:

### 1. `notebook/dspy_tutorial.ipynb` - Complete DSPy Fundamentals

**📖 Description:** A comprehensive tutorial covering all core DSPy concepts from basic signatures to advanced optimization techniques.

**🎯 Learning Objectives:**
- Understand DSPy's core philosophy and workflow
- Master signature definitions and module creation
- Learn about different DSPy modules (Predict, ChainOfThought, ProgramOfThought, ReAct)
- Implement custom modules and multi-step reasoning
- Understand evaluation metrics and optimization strategies
- Apply various optimizers (LabeledFewShot, BootstrapFewShot, MIPROv2, etc.)

**📋 Key Topics Covered:**

#### **Part 1: DSPy Fundamentals**
- **Signatures**: Natural language function definitions (`'input -> output'`)
- **Simple Predictions**: Basic question-answering and document summarization
- **Multiple Inputs/Outputs**: Complex signature patterns
- **Data Type Hints**: Structured outputs with type annotations
- **Class-based Signatures**: Using Pydantic models for complex schemas

#### **Part 2: Core Modules**
- **ChainOfThought**: Step-by-step reasoning with explicit thought processes
- **ProgramOfThought**: Code generation and execution for problem-solving
- **ReAct**: Reasoning + Acting with tool integration (Tavily search)
- **MultiChainComparison**: Synthesizing multiple reasoning attempts
- **Majority**: Voting mechanisms for improved reliability

#### **Part 3: Custom Module Development**
- Creating custom ChainOfThought modules
- Building multi-step reasoning pipelines
- Implementing double chain-of-thought patterns
- Using Pydantic BaseModel for structured outputs

#### **Part 4: Evaluation & Metrics**
- **Simple Metrics**: Exact match validation for classification tasks
- **Intermediate Metrics**: LLM-as-a-judge evaluation approaches
- **Advanced Metrics**: Tracing and compilation mode optimization
- **Example Data Types**: Working with DSPy Example objects

#### **Part 5: Optimization Techniques**
- **Automatic Few-Shot Learning**:
  - `LabeledFewShot`: Random example selection
  - `BootstrapFewShot`: Quality-filtered example generation
  - `BootstrapFewShotWithRandomSearch`: Multiple random program evaluation
  - `KNNFewShot`: Similarity-based example retrieval

- **Instruction Optimization**:
  - `COPRO`: Coordinate prompt optimization with hill-climbing
  - `MIPROv2`: Bayesian optimization for instructions and examples

- **Automatic Finetuning**:
  - `BootstrapFinetune`: Knowledge distillation to smaller models

#### **Part 6: Advanced Topics**
- Optimizing already-optimized programs
- Ensemble methods and program combinations
- Best practices for choosing optimizers
- Performance comparison across different approaches

**💡 Practical Examples:**
- Tweet sentiment classification with multiple optimizers
- Dialogue summarization with LLM-based evaluation
- Mathematical problem-solving with code generation
- Multi-step reasoning for complex questions

### 2. `notebook/context_engineering.ipynb` - Retrieval-Augmented Generation (RAG)

**📖 Description:** A focused tutorial on integrating retrieval models and context engineering with DSPy for building RAG systems.

**🎯 Learning Objectives:**
- Understand the difference between baseline and context-augmented prompting
- Implement custom retrieval models in DSPy
- Build advanced context pipelines with query transformation
- Optimize RAG systems using DSPy optimizers
- Integrate external search APIs (Tavily) for real-time information

**📋 Key Topics Covered:**

#### **Part 1: Context Engineering Fundamentals**
- **Baseline vs Context-Augmented**: Comparing answers with and without context
- **Simple Retrieval**: In-memory corpus search with similarity scoring
- **Custom Retrieval Models**: Building keyword-based retrievers

#### **Part 2: Advanced Context Pipelines**
- **Query Transformation**: Converting user questions to search queries
- **Context Refinement**: Filtering and selecting relevant passages
- **Answer Synthesis**: Generating comprehensive answers from context
- **Multi-step Pipeline**: Complete RAG workflow implementation

#### **Part 3: Optimization & Integration**
- **BootstrapFewShot Optimization**: Improving pipeline performance
- **External API Integration**: Using Tavily for web search
- **Site-restricted Search**: Focused information retrieval
- **Robust Error Handling**: Managing various API response formats

**💡 Practical Examples:**
- DSPy documentation search and summarization
- Real-time web search integration
- Context-aware question answering
- Optimized retrieval pipeline development

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API key (for GPT models)
- Tavily API key (for web search functionality)
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd dspy_tutorial
   ```

2. **Install dependencies using uv :**
   ```bash
   uv sync
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

### Running the Notebooks

1. **Start Jupyter:**
   ```bash
   jupyter notebook
   ```

2. **Choose your learning path:**
   - **Beginner**: Start with `dspy_tutorial.ipynb` for comprehensive DSPy fundamentals
   - **RAG Focus**: Use `context_engineering.ipynb` for retrieval-augmented generation

3. **Follow the notebooks sequentially** - each cell builds upon previous concepts

## 📁 Repository Structure

```
dspy_tutorial/
├── notebook/
│   ├── dspy_tutorial.ipynb          # Complete DSPy fundamentals tutorial
│   └── context_engineering.ipynb    # RAG and context engineering tutorial
├── data/
│   ├── train.csv                    # Training data for dialogue summarization
│   └── train.jsonl                  # Training data for tweet sentiment
├── media/                           # Diagrams and visualizations
├── main.py                          # Simple DSPy setup script
└── README.md                        # This file
```

## 🎓 Learning Path Recommendations

### For Beginners
1. Start with `dspy_tutorial.ipynb`
2. Focus on understanding signatures and basic modules first
3. Practice with simple examples before moving to optimization
4. Experiment with different optimizers on small datasets

### For Advanced Users
1. Review `dspy_tutorial.ipynb` for optimization techniques
2. Dive into `context_engineering.ipynb` for RAG applications
3. Combine concepts from both notebooks for complex applications
4. Experiment with custom modules and evaluation metrics

### For RAG Applications
1. Begin with `context_engineering.ipynb`
2. Understand the context pipeline architecture
3. Implement custom retrieval models for your domain
4. Optimize using DSPy's optimization techniques

## 🔧 Key Features Demonstrated

- **Modular Design**: Building reusable DSPy components
- **Automatic Optimization**: Letting DSPy improve your prompts
- **Evaluation Metrics**: Measuring and improving performance
- **Context Engineering**: Effective RAG system implementation
- **Tool Integration**: Using external APIs and services
- **Custom Modules**: Creating domain-specific solutions

## 📊 Performance Insights

The notebooks include performance comparisons across different optimization strategies:
- Baseline vs optimized models
- Different optimizer effectiveness
- Context augmentation benefits
- Multi-step reasoning improvements

## 🤝 Contributing

Feel free to contribute improvements, additional examples, or new tutorial content. The notebooks are designed to be educational and can be extended with more advanced use cases.

## 📚 Additional Resources

- [DSPy Official Documentation](https://dspy.ai/)
- [DSPy GitHub Repository](https://github.com/stanfordnlp/dspy)
- [DSPy Tutorials](https://dspy.ai/tutorials/)
- [DSPy Learning Guides](https://dspy.ai/learn/)

## 📝 License

This tutorial repository is provided for educational purposes. Please refer to the LICENSE file for details.
