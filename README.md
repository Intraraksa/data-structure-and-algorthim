# Data Structures and Algorithms - Learning Guide

A comprehensive collection of Jupyter notebooks for learning Data Structures and Algorithms from scratch. Perfect for beginners and those preparing for technical interviews.

## 📚 What's Included

This repository contains **9 interactive Jupyter notebooks** covering essential data structures and sorting algorithms:

### Data Structures (6 Notebooks)

1. **01_Linked_List.ipynb** - Singly Linked Lists
   - Insert, delete, search operations
   - Reversing a linked list
   - Detecting cycles
   - Time/Space complexity analysis

2. **02_Double_Linked_List.ipynb** - Doubly Linked Lists
   - Bidirectional traversal
   - Insert before/after operations
   - Comparison with singly linked lists
   - Palindrome checking

3. **03_Stack_and_Queues.ipynb** - LIFO & FIFO Structures
   - Stack implementation (LIFO)
   - Queue implementation (FIFO)
   - Applications: balanced parentheses, hot potato game
   - Using Python's collections.deque

4. **04_Tree.ipynb** - Tree Data Structures
   - Binary Trees
   - Binary Search Trees (BST)
   - Tree traversals (inorder, preorder, postorder, level-order)
   - BST operations: insert, delete, search
   - Finding LCA, checking symmetry

5. **05_Hash_Table.ipynb** - Hash Maps
   - Hash function design
   - Collision resolution (chaining)
   - Load factor and resizing
   - Applications: frequency counting, two-sum problem
   - Python's built-in dict

6. **06_Heaps.ipynb** - Priority Queues
   - Min Heap and Max Heap
   - Heapify operations
   - Heap sort algorithm
   - Applications: kth largest element, merge k sorted lists
   - Python's heapq module

### Sorting Algorithms (3 Notebooks)

7. **07_Basic_Sorting_Algorithms.ipynb** - O(n²) Sorts
   - Bubble Sort
   - Selection Sort
   - Insertion Sort
   - Visual step-by-step explanations
   - Performance comparisons

8. **08_Merge_Sort.ipynb** - Divide & Conquer
   - Merge sort algorithm (O(n log n))
   - Recursive approach
   - In-place version
   - Applications: counting inversions, external sorting
   - Merging k sorted arrays

9. **09_Quick_Sort.ipynb** - Partition-Based Sorting
   - Quick sort algorithm (O(n log n) average)
   - Lomuto and Hoare partition schemes
   - Pivot selection strategies
   - Quick Select for kth element
   - Dutch National Flag problem

## 🎯 Learning Objectives

By completing these notebooks, you will:

- ✅ Understand fundamental data structures and their trade-offs
- ✅ Master essential sorting algorithms
- ✅ Analyze time and space complexity (Big O notation)
- ✅ Solve common coding interview problems
- ✅ Implement algorithms from scratch in Python
- ✅ Learn when to use each data structure/algorithm

## 📋 Prerequisites

- **Python 3.x** installed on your system
- **Jupyter Notebook** or **JupyterLab**
- Basic Python knowledge (variables, loops, functions, classes)
- Understanding of basic programming concepts

### Installing Jupyter

```bash
# Using pip
pip install jupyter

# Or using conda
conda install jupyter

# Or using JupyterLab
pip install jupyterlab
```

## 🚀 Getting Started

1. **Clone or download** this repository to your computer

2. **Navigate** to the directory:
   ```bash
   cd "data structure and algorithm"
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```
   Or JupyterLab:
   ```bash
   jupyter lab
   ```

4. **Open the first notebook** (`01_Linked_List.ipynb`) and start learning!

## 📖 Recommended Learning Path

Follow this order for the best learning experience:

### Week 1-2: Linear Data Structures
1. Start with **01_Linked_List.ipynb**
2. Progress to **02_Double_Linked_List.ipynb**
3. Learn **03_Stack_and_Queues.ipynb**

### Week 3: Non-Linear Data Structures
4. Study **04_Tree.ipynb** (Binary Trees & BST)
5. Explore **05_Hash_Table.ipynb**

### Week 4: Advanced Structures & Basic Sorting
6. Master **06_Heaps.ipynb**
7. Review **07_Basic_Sorting_Algorithms.ipynb**

### Week 5: Advanced Sorting
8. Learn **08_Merge_Sort.ipynb**
9. Complete **09_Quick_Sort.ipynb**

## 💡 How to Use These Notebooks

Each notebook follows a consistent structure:

1. **Introduction** - What is this data structure/algorithm?
2. **Visual Diagrams** - ASCII art and explanations
3. **Implementation** - Complete Python code with comments
4. **Examples** - Practical demonstrations
5. **Applications** - Real-world use cases
6. **Practice Problems** - Exercises with solutions
7. **Time/Space Complexity** - Performance analysis
8. **Key Takeaways** - Summary and when to use

### Tips for Maximum Learning:

- 📝 **Run every code cell** - Don't just read, execute!
- 🔄 **Modify the examples** - Change values and see what happens
- 💻 **Solve practice problems** - Apply what you've learned
- 📊 **Draw diagrams** - Visualize the data structures on paper
- 🔁 **Review regularly** - Reinforce your understanding
- 🤔 **Ask "why?"** - Understand the reasoning, not just memorize

## 🎓 Key Features

- ✨ **Beginner-friendly** - Clear explanations for newcomers
- 🔍 **Detailed visualizations** - Step-by-step execution traces
- 💼 **Interview-focused** - Common coding interview problems
- ⚡ **Performance analysis** - Big O complexity for every operation
- 🐍 **Pure Python** - No external dependencies (except standard library)
- 🧪 **Interactive** - Run and modify code in real-time
- 📚 **Comprehensive** - From basics to advanced concepts

## 📊 Complexity Cheat Sheet

### Data Structures

| Structure | Access | Search | Insert | Delete | Space |
|-----------|--------|--------|--------|--------|-------|
| Array | O(1) | O(n) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| Stack | O(n) | O(n) | O(1) | O(1) | O(n) |
| Queue | O(n) | O(n) | O(1) | O(1) | O(n) |
| Hash Table | O(1)* | O(1)* | O(1)* | O(1)* | O(n) |
| BST | O(log n)* | O(log n)* | O(log n)* | O(log n)* | O(n) |
| Heap | O(log n) | O(n) | O(log n) | O(log n) | O(n) |

*Average case

### Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |

## 🛠️ Common Operations Examples

```python
# Linked List
ll = LinkedList()
ll.insert_at_end(10)
ll.insert_at_end(20)
ll.display()

# Stack
stack = Stack()
stack.push(5)
stack.push(10)
print(stack.pop())

# Hash Table
ht = HashTable()
ht.insert("name", "Alice")
print(ht.get("name"))

# BST
bst = BinarySearchTree()
bst.insert(50)
bst.insert(30)
bst.insert(70)

# Heap
import heapq
heap = []
heapq.heappush(heap, 5)
heapq.heappush(heap, 2)
print(heapq.heappop(heap))

# Sorting
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr = merge_sort(arr)
```

## 🔗 Additional Resources

### Books
- "Introduction to Algorithms" by Cormen, Leiserson, Rivest, and Stein (CLRS)
- "Grokking Algorithms" by Aditya Bhargava
- "Data Structures and Algorithms in Python" by Goodrich, Tamassia, and Goldwasser

### Online Platforms
- [LeetCode](https://leetcode.com/) - Practice coding problems
- [HackerRank](https://www.hackerrank.com/) - Algorithm challenges
- [VisuAlgo](https://visualgo.net/) - Algorithm visualizations
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) - Complexity reference

### Video Courses
- [CS50's Introduction to Computer Science](https://cs50.harvard.edu/x/)
- [MIT OpenCourseWare - Introduction to Algorithms](https://ocw.mit.edu/)
- [Abdul Bari's Algorithm Playlist](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O)

## 🤝 Contributing

Found a bug or have a suggestion? Feel free to:
- Open an issue
- Submit a pull request
- Share your feedback

## 📝 License

This educational material is provided as-is for learning purposes. Feel free to use, modify, and share for educational purposes.

## 🎉 Acknowledgments

These notebooks were created to help beginners learn Data Structures and Algorithms in an interactive, hands-on way. Happy learning!

---

## 🗺️ Quick Navigation

| Notebook | Topic | Difficulty |
|----------|-------|------------|
| [01](01_Linked_List.ipynb) | Linked List | ⭐ Beginner |
| [02](02_Double_Linked_List.ipynb) | Double Linked List | ⭐⭐ Intermediate |
| [03](03_Stack_and_Queues.ipynb) | Stack & Queues | ⭐ Beginner |
| [04](04_Tree.ipynb) | Trees & BST | ⭐⭐ Intermediate |
| [05](05_Hash_Table.ipynb) | Hash Tables | ⭐⭐ Intermediate |
| [06](06_Heaps.ipynb) | Heaps | ⭐⭐⭐ Advanced |
| [07](07_Basic_Sorting_Algorithms.ipynb) | Basic Sorts | ⭐ Beginner |
| [08](08_Merge_Sort.ipynb) | Merge Sort | ⭐⭐ Intermediate |
| [09](09_Quick_Sort.ipynb) | Quick Sort | ⭐⭐⭐ Advanced |

---

**Good luck with your learning journey!** 🚀

Remember: Understanding > Memorization. Take your time, practice regularly, and don't hesitate to revisit topics.
