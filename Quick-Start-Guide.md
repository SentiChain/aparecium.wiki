# Quick Start Guide

This guide will help you get started with Aparecium quickly. We'll cover the basic usage patterns and common use cases.

## Basic Usage

### 1. Text to Vector Conversion

Convert text into embedding vectors using the Vectorizer:

```python
from aparecium import Vectorizer

# Initialize the vectorizer with a pre-trained model
vectorizer = Vectorizer(model_name="sentence-transformers/all-mpnet-base-v2")

# Convert text to vector representation
text = "This is sample text to be vectorized."
embedding_vectors = vectorizer.encode(text)

# embedding_vectors shape: (sequence_length, embedding_dimension)
```

### 2. Vector to Text Reconstruction

Reconstruct text from embedding vectors using the Seq2SeqReverser:

```python
from aparecium import Seq2SeqReverser

# Initialize the reverser
reverser = Seq2SeqReverser()

# Load a pre-trained model (if available)
# reverser.load_model("path/to/model_directory")

# Reconstruct text from embedding vectors
recovered_text = reverser.generate_text(source_rep)
print(recovered_text)
```

## Common Use Cases

### 1. Batch Processing

Process multiple texts at once:

```python
# Convert multiple texts to vectors
texts = ["First text.", "Second text.", "Third text."]
batch_vectors = vectorizer.batch_encode(texts)

# Reconstruct multiple texts
recovered_texts = reverser.batch_generate_text(batch_vectors)
```

### 2. Custom Model Integration

Use your own pre-trained model:

```python
# Initialize with custom model
vectorizer = Vectorizer(
    model_name="your-custom-model",
    device="cuda" if torch.cuda.is_available() else "cpu"
)
```

### 3. Error Handling

Handle potential errors gracefully:

```python
from aparecium.exceptions import ApareciumError

try:
    recovered_text = reverser.generate_text(source_rep)
except ApareciumError as e:
    print(f"Error during text reconstruction: {e}")
```

## Best Practices

1. **Model Selection**
   - Choose the appropriate model for your use case
   - Consider model size vs. performance trade-offs
   - Use GPU acceleration when available

2. **Memory Management**
   - Process large texts in batches
   - Clear GPU memory when needed
   - Use appropriate batch sizes

3. **Performance Optimization**
   - Enable caching for repeated operations
   - Use appropriate precision (float32/float16)
   - Leverage parallel processing when possible

## Next Steps

1. Explore the [API Reference](API-Reference) for detailed documentation
2. Check out [Advanced Examples](Advanced-Examples) for more complex use cases
3. Learn about [Performance Optimization](Performance-Optimization) techniques
4. Read about [Error Handling](Error-Handling) best practices

## Getting Help

If you encounter any issues:

1. Check the [Common Issues](Common-Issues) page
2. Search existing [GitHub Issues](https://github.com/SentiChain/aparecium/issues)
3. Create a new issue with:
   - A minimal code example
   - Expected vs. actual behavior
   - Error messages and stack traces 