# Machine Learning from Scratch – Step by Step

[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow?style=flat)](https://github.com/mahdi-rezayi/AI-ML-COURSE)

Clear, from-scratch implementations and explanations of machine learning algorithms — implemented in Python with NumPy (and sometimes scikit-learn for comparison).

**Important: This repository uses one branch per topic/algorithm.**  
The `main` branch only contains this README file.  
Each machine learning concept lives in its own dedicated branch.

## Current Structure (Branches)

```
├── main
├── regression
│   ├── linear-regression          ← Simple + Multiple Linear Regression
│   └── ...
├── classification
│   ├── (planned)
└── ... (more categories coming)
```

## How to Explore

1. **See the list of all branches**  
   Go to the **Branches** tab on GitHub:  
   https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/branches

2. **Switch to a topic**
   ```bash
   git fetch origin
   git checkout regression/linear-regression
   ```

   or simply click the branch name in the GitHub interface.

3. **What you'll find in each branch** (typical content)

    - Jupyter notebooks (`.ipynb`) with explanations + math + code
    - Small datasets
    - Visualizations (matplotlib/seaborn plots)


## Why one branch per topic?

- Keeps `main` clean and minimal
- Easier to read and review one concept at a time
- You can merge good branches into `main` later if you want a single polished version
- Great for teaching / self-study — jump directly to the topic you want

## Planned Topics (roadmap – rough order)

1. Regression
    - Linear Regression (simple & multiple) ✓
    - ...

2. Classification

3. Later: Neural Networks basics, Gradient Descent variants, Ensemble methods, ...

## Contributing

Want to add a new topic, fix something, improve explanations, add visualizations or examples?  
You're very welcome!

1. Create a new branch from `main` (or from the parent category branch)
2. Name it following the pattern: `category/topic-name`  
   Examples: `regression/polynomial-regression`, `classification/knn`
3. Commit your work
4. Open a Pull Request (even if it's just for discussion)

## License

[MIT License](LICENSE)

---

Built for people who want to **understand** how machine learning really works — one algorithm at a time.
