# Tensor Basics in TensorFlow – Hands-on Exploration

## 1. Project Title

**Tensor Creation, Manipulation, and Operations in TensorFlow**

---

## 2. Problem Statement and Goal of Project

The goal of this notebook is to **demonstrate a clear, practical understanding** of how to work with tensors in TensorFlow — from creation to transformation and mathematical operations — using both beginner-friendly and advanced features.
It is designed as a step-by-step educational reference for learning TensorFlow fundamentals.

---

## 3. Solution Approach

The notebook uses a **progressive, example-driven approach**:

1. **Import and setup** – Load TensorFlow, NumPy, and configure the environment.
2. **Creating tensors** – Using `tf.constant`, `tf.Variable`, and TensorFlow initializers (`tf.zeros`, `tf.ones`, `tf.fill`, `tf.range`, `tf.random`).
3. **Inspecting tensors** – View rank, shape, and data type.
4. **Data type management** – Casting with `tf.cast`.
5. **Basic math operations** – Element-wise ops (`add`, `subtract`, `multiply`), reductions (`reduce_sum`, `reduce_mean`), and matrix multiplication (`tf.matmul`).
6. **Reshaping and dimension operations** – `reshape`, `expand_dims`, `squeeze`, `transpose`.
7. **Combining and splitting tensors** – `tf.concat`, `tf.stack`, `tf.split`, `tf.tile`, `tf.broadcast_to`.
8. **Indexing and slicing** – Python slicing, `tf.gather`, `tf.slice`.
9. **Random tensor generation** – `tf.random.uniform`, `tf.random.normal`.
10. **Practical examples** – Integrating these operations in small workflows.

---

## 4. Technologies & Libraries

From the code:

* **TensorFlow** – Tensor creation, transformation, and math ops.
* **NumPy** – Array creation and conversion for interoperability.

---

## 5. Description about Dataset

**Not provided** – All examples use synthetic or random tensors created in the notebook.

---

## 6. Installation & Execution Guide

**Requirements:**

```bash
pip install tensorflow numpy
```

**Run the notebook:**

```bash
jupyter notebook "tensor in tensorflow.ipynb"
```

or in JupyterLab:

```bash
jupyter lab "tensor in tensorflow.ipynb"
```

Execute cells sequentially to follow the learning progression.

---

## 7. Key Results / Performance

* Demonstrated **full range of tensor operations** from creation to complex transformations.
* Highlighted **differences between immutable (`tf.constant`) and mutable (`tf.Variable`) tensors**.
* Showed **efficient indexing/slicing** with TensorFlow ops (instead of Python loops).
* Verified **broadcasting behavior** for various shapes.
* Illustrated **random initialization** for reproducible experiments.

Example output snippets:

```
<tf.Tensor: shape=(2, 3), dtype=int32, numpy=
array([[1, 2, 3],
       [4, 5, 6]], dtype=int32)>
```

```
Tensor shape: (3, 2)
Tensor dtype: float32
Tensor rank: 2
```

---

## 8. Screenshots / Sample Out

(Extracted from actual notebook outputs)

**Creating a tensor:**

```
<tf.Tensor: shape=(3,), dtype=int32, numpy=array([1, 2, 3], dtype=int32)>
```

**Reshaping:**

```
Original shape: (6,)
Reshaped to: (2, 3)
```

**Concatenation:**

```
<tf.Tensor: shape=(3, 3), dtype=int32, numpy=
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]], dtype=int32)>
```

---

## 9. Additional Learnings / Reflections

* Understanding **tensor ranks and shapes** is essential for debugging model pipelines.
* TensorFlow’s **broadcasting rules** mirror NumPy’s, enabling concise math expressions.
* **Graph-friendly ops** (e.g., `tf.gather`, `tf.slice`) are preferable to native Python indexing for performance in compiled graphs.
* Using **random initializers** with seeds ensures reproducibility in experiments.
* This notebook serves as a **foundational reference** for any deeper TensorFlow modeling work.

> 💡 *Some interactive outputs (e.g., plots, widgets) may not display correctly on GitHub. If so, please view this notebook via [nbviewer.org](https://nbviewer.org) for full rendering.*

---

## 👤 Author

**Mehran Asgari**
**Email:** [imehranasgari@gmail.com](mailto:imehranasgari@gmail.com)
**GitHub:** [https://github.com/imehranasgari](https://github.com/imehranasgari)

---

## 📄 License

This project is licensed under the Apache 2.0 License – see the `LICENSE` file for details.

---
