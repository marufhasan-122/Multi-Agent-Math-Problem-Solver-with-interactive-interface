🧮 Multi-Agent Math Problem Solver

A sophisticated multi-agent system designed to solve math problems at different academic levels, with each agent specializing in a specific educational level.
## 🌟 Project Overview

The Multi-Agent Math Problem Solver is an innovative educational tool that automatically routes math problems to specialized agents based on the student's academic level. Each agent is designed to provide solutions in a style appropriate for its target audience:

- **Level 1 Agent (School)**: Focuses on basic arithmetic with simple explanations and relatable examples
- **Level 2 Agent (College)**: Handles intermediate mathematics with detailed steps and mathematical notation
- **Level 3 Agent (University)**: Solves advanced problems with rigorous proofs and formal notation

## ✨ Features

- **Automatic Level Detection**: The system analyzes problems to determine the appropriate academic level
- **Specialized Agents**: Each agent is optimized for its target educational level
- **Interactive Interface**: User-friendly input system with dropdown level selection
- **Adaptive Explanations**: Solutions are presented in a style appropriate for each level
- **Error Handling**: Graceful handling of unparseable problems with helpful suggestions

## 🚀 Installation

### Prerequisites

- Python 3.7 or higher
- Google Colab account (recommended) or Jupyter Notebook environment

# 🚀 How to Use

1. **Run all cells** in the notebook.
2. Go to the **User Input Section**.
3. Type your **level** + **math problem**.
4. The orchestrator will automatically choose the correct agent.

---

# 📦 Requirements

- **Python 3.8+**
- **Jupyter Notebook / Google Colab**
- No external libraries required  
  *(only built-in Python modules)*

---

# 🧪 Test Cases

## **Level 1 Tests (School Level)**
- `12 × 8`
- `15 − 7`
- Solve: `2x + 3 = 9`

## **Level 2 Tests (College Level)**
- Find derivative: `d/dx (3x² + 5x)`
- Solve quadratic: `x² − 5x + 6 = 0`
- Solve linear: `4x + 2 = 10`

## **Level 3 Tests (University Level)**
- Solve differential equation: `dy/dx + y = e^x`
- Solve system:  
  - `2x + 3y = 5`  
  - `x − y = 1`
- Higher-level theory problems

---

# 🛠 Future Improvements

- Add GUI with **Gradio** or **Streamlit**
- Add **ML-based automatic level detection**
- Add more agents  
  *(Statistics, Engineering Math, ML Math, etc.)*
- Add **LaTeX math rendering** for cleaner formatting

---
### Required Packages

```bash
pip install sympy
pip install ipywidgets
pip install graphviz
```

# 🤝 Contribution

Contributions are always welcome!  
Feel free to open an issue or submit a pull request to help improve the project.

---


