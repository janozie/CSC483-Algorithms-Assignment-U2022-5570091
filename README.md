# CSC483-Algorithms-Assignment-U2022-5570091
---

## Project Dir Structure

```
src/
  search/               Question 1: search algorithms and hybrid index
    Product.java
    SearchAlgorithms.java
    HybridIndex.java
    SearchBenchmark.java
  sorting/              Question 2C: sorting algorithm comparison
    SortAlgorithms.java
    SortBenchmark.java
data/
  products_sample.csv   Small sample dataset
```

---

## How to compile and run

Open a terminal and navigate to where `src/` is.

**Compile:**
```bash
javac src/search/*.java
javac src/sorting/*.java
```

**Run search performance**
```bash
java -cp src search.SearchBenchmark
```

**Run sorting comparison:**
```bash
java -cp src sorting.SortBenchmark
```


