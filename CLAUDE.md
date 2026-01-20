# CLAUDE.md - AI Assistant Guide for U-Net Repository

**Last Updated**: 2026-01-20
**Repository**: SkyeC-C/u-net
**Current Branch**: claude/claude-md-mklvcyrsexuf29nb-hBHON

---

## Project Overview

This repository contains a **U-Net** implementation. U-Net is a convolutional neural network architecture originally designed for biomedical image segmentation, introduced in the paper "U-Net: Convolutional Networks for Biomedical Image Segmentation" by Ronneberger et al. (2015).

### Key Characteristics of U-Net:
- **Architecture**: Encoder-decoder structure with skip connections
- **Primary Use Case**: Image segmentation tasks
- **Common Applications**: Medical imaging, satellite imagery, object segmentation

### Current Repository State
- **Status**: Initial setup (as of 2026-01-20)
- **Stage**: Repository initialized with basic structure
- **Next Steps**: Implementation of core U-Net architecture, training pipeline, and utilities

---

## Repository Structure

### Current Structure
```
u-net/
├── .git/
├── README.md           # Project overview
└── CLAUDE.md          # This file - AI assistant guidelines
```

### Expected Structure (As Development Progresses)
```
u-net/
├── .git/
├── .github/
│   └── workflows/     # CI/CD pipelines
├── data/
│   ├── raw/          # Raw datasets (not committed to git)
│   ├── processed/    # Preprocessed data
│   └── README.md     # Data documentation
├── models/
│   ├── unet.py       # Core U-Net architecture
│   ├── layers.py     # Custom layers/blocks
│   └── utils.py      # Model utilities
├── notebooks/
│   ├── exploration/  # Data exploration notebooks
│   └── experiments/  # Training experiments
├── scripts/
│   ├── train.py      # Training script
│   ├── evaluate.py   # Evaluation script
│   ├── predict.py    # Inference script
│   └── preprocess.py # Data preprocessing
├── tests/
│   ├── test_models.py
│   ├── test_utils.py
│   └── test_data.py
├── utils/
│   ├── data_loader.py
│   ├── metrics.py
│   ├── visualization.py
│   └── preprocessing.py
├── configs/
│   └── config.yaml   # Configuration files
├── requirements.txt   # Python dependencies
├── setup.py          # Package setup
├── .gitignore
├── README.md
├── CLAUDE.md
└── LICENSE
```

---

## Development Workflow

### Git Workflow

#### Branch Management
- **Main Branch**: Primary stable branch (typically `main` or `master`)
- **Feature Branches**: All development work happens on feature branches
- **Branch Naming Convention**: `claude/claude-md-<session-id>`
  - Current working branch: `claude/claude-md-mklvcyrsexuf29nb-hBHON`

#### Git Operations Best Practices

**Pushing Changes:**
```bash
# Always use -u flag for new branches
git push -u origin <branch-name>

# Branch name MUST start with 'claude/' and include session ID
# Example: git push -u origin claude/claude-md-mklvcyrsexuf29nb-hBHON
```

**Network Resilience:**
- Retry failed operations up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Applies to: `git push`, `git fetch`, `git pull`

**Fetching Updates:**
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

#### Commit Guidelines
- **Format**: Use clear, descriptive commit messages
- **Style**: Follow conventional commits when possible
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for adding tests
  - `chore:` for maintenance tasks

**Example:**
```bash
git commit -m "feat: implement core U-Net encoder architecture"
git commit -m "docs: add training pipeline documentation"
git commit -m "fix: resolve dimension mismatch in decoder"
```

### Pull Request Workflow

When creating PRs:
1. Ensure all tests pass
2. Include a clear summary of changes
3. Reference related issues if applicable
4. Provide a test plan

---

## Key Conventions

### Python Code Style

#### General Principles
- **PEP 8 Compliance**: Follow Python's official style guide
- **Type Hints**: Use type annotations for function signatures
- **Docstrings**: Use Google or NumPy style docstrings
- **Line Length**: Maximum 100 characters (preferred) or 120 (hard limit)

#### Code Example
```python
import torch
import torch.nn as nn
from typing import Tuple, Optional


class UNetBlock(nn.Module):
    """
    A basic U-Net convolutional block.

    Args:
        in_channels: Number of input channels
        out_channels: Number of output channels
        kernel_size: Size of convolving kernel
        padding: Padding added to input

    Returns:
        Processed tensor after convolution operations
    """

    def __init__(
        self,
        in_channels: int,
        out_channels: int,
        kernel_size: int = 3,
        padding: int = 1
    ) -> None:
        super().__init__()
        self.conv1 = nn.Conv2d(in_channels, out_channels, kernel_size, padding=padding)
        self.conv2 = nn.Conv2d(out_channels, out_channels, kernel_size, padding=padding)
        self.relu = nn.ReLU(inplace=True)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """Forward pass through the U-Net block."""
        x = self.relu(self.conv1(x))
        x = self.relu(self.conv2(x))
        return x
```

### Testing Conventions

- **Framework**: Use `pytest` for testing
- **Coverage**: Aim for >80% code coverage
- **Test Organization**: Mirror source code structure in `tests/` directory
- **Naming**: Test files should start with `test_`
- **Fixtures**: Use pytest fixtures for common setup

```python
import pytest
import torch
from models.unet import UNet


def test_unet_forward_pass():
    """Test U-Net forward pass with standard input."""
    model = UNet(in_channels=3, out_channels=1)
    x = torch.randn(1, 3, 256, 256)
    output = model(x)
    assert output.shape == (1, 1, 256, 256)


def test_unet_output_range():
    """Test U-Net output is in expected range."""
    model = UNet(in_channels=3, out_channels=1)
    x = torch.randn(1, 3, 256, 256)
    output = model(x)
    assert output.min() >= 0.0 and output.max() <= 1.0
```

### Documentation Standards

#### README.md
- Clear project description
- Installation instructions
- Quick start guide
- Usage examples
- Citation (if based on research)

#### Code Documentation
- **Module Level**: Brief description at top of file
- **Class Level**: Purpose, attributes, usage examples
- **Function Level**: Parameters, return values, exceptions
- **Inline Comments**: Only for complex logic that isn't self-evident

#### Configuration Files
- Use YAML or JSON for configuration
- Include comments explaining each parameter
- Provide example configurations

---

## AI Assistant Guidelines

### Core Principles

1. **Read Before Modifying**: Always read files before editing or suggesting changes
2. **Minimal Changes**: Only make requested changes; avoid over-engineering
3. **Security First**: Watch for security vulnerabilities (injection attacks, etc.)
4. **Test Awareness**: Consider testing implications of changes
5. **Documentation**: Update documentation when changing functionality

### Tool Usage Priorities

**File Operations:**
- **Read files**: Use `Read` tool (not `cat`)
- **Edit files**: Use `Edit` tool (not `sed`/`awk`)
- **Write new files**: Use `Write` tool (not `echo` or heredoc)
- **Search files**: Use `Glob` for patterns, `Grep` for content

**Code Exploration:**
- **Broad exploration**: Use `Task` tool with `subagent_type=Explore`
- **Specific searches**: Use `Grep` or `Glob` directly
- **Architecture questions**: Use exploration agent

### Task Management

Use `TodoWrite` tool for:
- Multi-step tasks (3+ steps)
- Complex implementations
- Multiple file changes
- Tracking progress on user-requested features

**Task States:**
- `pending`: Not yet started
- `in_progress`: Currently working (only ONE task at a time)
- `completed`: Successfully finished

**Important:**
- Mark tasks complete immediately upon completion
- Update status in real-time
- Only mark complete when fully accomplished (tests passing, no errors)

### Common Workflows

#### Implementing a New Feature
1. Read relevant existing code
2. Create todo list with implementation steps
3. Ask clarifying questions if needed
4. Implement changes incrementally
5. Add/update tests
6. Update documentation
7. Commit with descriptive message

#### Debugging an Issue
1. Read the problematic code
2. Use `Grep` to find related code
3. Reproduce the issue if possible
4. Identify root cause
5. Implement fix
6. Add regression test
7. Verify fix works
8. Commit with clear message

#### Adding Tests
1. Read the code being tested
2. Identify edge cases and normal cases
3. Write comprehensive test cases
4. Run tests to verify they pass
5. Check coverage if possible
6. Commit tests

### Deep Learning Specific Guidelines

#### Model Implementation
- **Modularity**: Break down architecture into reusable components
- **Flexibility**: Allow configuration of key parameters (channels, layers, etc.)
- **Device Handling**: Support both CPU and GPU
- **Memory Efficiency**: Consider batch processing and gradient checkpointing

#### Training Pipeline
- **Reproducibility**: Set random seeds, log hyperparameters
- **Checkpointing**: Save model checkpoints regularly
- **Logging**: Use proper logging (tensorboard, wandb, etc.)
- **Validation**: Regular validation during training
- **Early Stopping**: Implement to prevent overfitting

#### Data Handling
- **Augmentation**: Implement data augmentation for robustness
- **Preprocessing**: Document all preprocessing steps
- **Batching**: Efficient data loading with DataLoader
- **Memory Management**: Handle large datasets appropriately

### Security Considerations

- **Input Validation**: Validate all user inputs
- **Path Traversal**: Prevent directory traversal attacks in file operations
- **Dependency Safety**: Use known-safe versions of libraries
- **Data Privacy**: Don't commit sensitive data or credentials
- **Model Safety**: Be cautious with pickle files and model loading

---

## Technology Stack

### Expected Core Technologies

**Deep Learning Framework:**
- **Primary**: PyTorch (recommended) or TensorFlow/Keras
- **Version**: Latest stable release

**Data Processing:**
- NumPy, Pandas, PIL/Pillow, OpenCV
- scikit-image for image processing

**Visualization:**
- Matplotlib, Seaborn
- TensorBoard or Weights & Biases for training monitoring

**Development Tools:**
- pytest for testing
- black or autopep8 for formatting
- pylint or flake8 for linting
- mypy for type checking

### File Ignore Patterns (.gitignore)

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
.venv/
*.egg-info/
dist/
build/

# Jupyter
.ipynb_checkpoints/
*.ipynb

# Data files (often too large)
data/raw/
data/processed/
*.h5
*.hdf5
*.npy
*.npz

# Model checkpoints
checkpoints/
*.pth
*.pt
*.ckpt
*.weights

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log
runs/
```

---

## Dependencies Management

### requirements.txt Structure

```txt
# Core Dependencies
torch>=2.0.0
torchvision>=0.15.0
numpy>=1.24.0
pillow>=10.0.0

# Data Processing
pandas>=2.0.0
scikit-image>=0.21.0
opencv-python>=4.8.0

# Visualization
matplotlib>=3.7.0
seaborn>=0.12.0

# Training Utilities
tqdm>=4.65.0
tensorboard>=2.13.0

# Development
pytest>=7.4.0
black>=23.0.0
flake8>=6.0.0
mypy>=1.4.0
```

---

## Common Commands

### Setup
```bash
# Clone repository
git clone <repo-url>
cd u-net

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install in development mode
pip install -e .
```

### Development
```bash
# Run tests
pytest tests/

# Run tests with coverage
pytest --cov=models --cov=utils tests/

# Format code
black .

# Lint code
flake8 .

# Type checking
mypy models/ utils/
```

### Training
```bash
# Train model (example)
python scripts/train.py --config configs/config.yaml

# Evaluate model
python scripts/evaluate.py --checkpoint checkpoints/best_model.pth

# Run inference
python scripts/predict.py --input data/test/image.png --output predictions/
```

---

## Debugging Tips

### Common Issues

1. **Dimension Mismatches**
   - Check input/output dimensions at each layer
   - Verify skip connection dimensions match
   - Use `print(tensor.shape)` liberally during development

2. **Memory Issues**
   - Reduce batch size
   - Use gradient accumulation
   - Enable mixed precision training
   - Clear cache: `torch.cuda.empty_cache()`

3. **Training Not Converging**
   - Check learning rate (try 1e-4 to 1e-3)
   - Verify loss function is appropriate
   - Check data preprocessing/normalization
   - Visualize predictions during training

4. **File I/O Errors**
   - Verify paths are correct (absolute vs relative)
   - Check file permissions
   - Ensure directories exist before writing

---

## Resources

### U-Net Architecture
- **Original Paper**: [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- **Key Concepts**:
  - Contracting path (encoder)
  - Expanding path (decoder)
  - Skip connections between encoder and decoder
  - Final 1x1 convolution for classification

### PyTorch Resources
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [PyTorch Tutorials](https://pytorch.org/tutorials/)
- [PyTorch Discussion Forum](https://discuss.pytorch.org/)

### Image Segmentation
- Common metrics: IoU (Intersection over Union), Dice coefficient
- Loss functions: Cross-entropy, Dice loss, Focal loss

---

## Contact and Contribution

### Getting Help
- Check existing issues on GitHub
- Review this CLAUDE.md file
- Consult PyTorch documentation
- Review U-Net original paper

### Contributing
1. Create feature branch from main
2. Implement changes with tests
3. Update documentation
4. Submit pull request with clear description
5. Respond to review feedback

---

## Version History

- **v1.0.0** (2026-01-20): Initial CLAUDE.md created
  - Repository structure defined
  - Core conventions established
  - AI assistant guidelines documented
  - Development workflow outlined

---

## Notes for Future Development

### Priority Items
1. Implement core U-Net architecture
2. Create data loading pipeline
3. Implement training script with validation
4. Add evaluation metrics (IoU, Dice)
5. Create visualization utilities
6. Write comprehensive tests
7. Add example notebooks
8. Create CI/CD pipeline

### Considerations
- **Scalability**: Design for easy extension to U-Net variants (Attention U-Net, U-Net++, etc.)
- **Flexibility**: Allow easy swapping of encoder backbones
- **Performance**: Optimize for training speed and memory efficiency
- **Usability**: Provide clear examples and documentation

---

**End of CLAUDE.md**
