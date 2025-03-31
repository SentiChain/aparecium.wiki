# Installation Guide

This guide will help you install Aparecium and its dependencies.

## Prerequisites

Before installing Aparecium, ensure you have:

- Python 3.7 or higher
- pip (Python package installer)
- Git (for installation from source)

## Installation Methods

### 1. Installation from PyPI (Recommended)

The simplest way to install Aparecium is through pip:

```bash
pip install aparecium
```

### 2. Installation from Source

If you want to install the latest development version or contribute to the project:

```bash
# Clone the repository
git clone https://github.com/SentiChain/aparecium.git
cd aparecium

# Install in editable mode
pip install -e .
```

### 3. Development Installation

For development purposes, you might want to install with additional development dependencies:

```bash
pip install -e ".[dev]"
```

## Dependencies

Aparecium requires the following main dependencies:

- PyTorch 2.5.1
- Transformers 4.47.1
- SentiChain 0.2.0
- NumPy 1.26.4

Additional development dependencies include:
- pytest
- black
- isort
- mypy
- flake8

## Virtual Environment (Recommended)

It's recommended to use a virtual environment to avoid conflicts with other Python packages:

```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On Unix or MacOS:
source venv/bin/activate

# Install Aparecium
pip install aparecium
```

## GPU Support

If you have a CUDA-capable GPU and want to use it:

1. Install CUDA toolkit (version compatible with PyTorch)
2. Install PyTorch with CUDA support:
   ```bash
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
   ```
3. Install Aparecium as usual

## Troubleshooting

### Common Issues

1. **ImportError: No module named 'torch'**
   - Solution: Install PyTorch first
   ```bash
   pip install torch
   ```

2. **Version conflicts**
   - Solution: Create a fresh virtual environment and install dependencies in order:
   ```bash
   pip install torch transformers sentichain numpy
   pip install aparecium
   ```

3. **CUDA errors**
   - Solution: Ensure CUDA toolkit is properly installed and compatible with PyTorch
   - Check CUDA version: `nvidia-smi`
   - Install matching PyTorch version

### Getting Help

If you encounter any issues during installation:

1. Check the [Common Issues](Common-Issues) page
2. Search existing [GitHub Issues](https://github.com/SentiChain/aparecium/issues)
3. Create a new issue with:
   - Your Python version (`python --version`)
   - Your operating system
   - The complete error message
   - Steps to reproduce the issue

## Next Steps

After installation, you can:

1. Follow the [Quick Start Guide](Quick-Start-Guide)
2. Check out the [Basic Usage Examples](Basic-Usage-Examples)
3. Read the [API Reference](API-Reference) 