# Solutions 

Python practice for data structures and algorithms, organized into 33 Jupyter notebooks. Explore a topic, test yourself, or open a notebook to try the code.

[Browse notebooks](#browse-notebooks) · [Test yourself](#test-yourself) · [Run a notebook](#run-a-notebook)

## Browse notebooks

Expand a topic to find its notebooks. Select a title to preview the notebook on GitHub.

<details>
<summary>Arrays and linked lists (4)</summary>

- [Array operations](./Array%20operations%20.ipynb)
- [Two-dimensional arrays](./2%20Dimential%20Array%20.ipynb)
- [Matrix exercises](./DSA%20Assignment%20.ipynb)
- [Linked lists, including circular lists](./Linked%20list%20.ipynb)

</details>

<details>
<summary>Searching and sorting (5)</summary>

- [Linear search](./Linear%20search%20Algorithm%20.ipynb)
- [Binary search](./Binary%20Search%20.ipynb)
- [Searching techniques in Python](./Searching%20Techniques%20in%20Python.ipynb)
- [Merge sort](./Merge%20Sort%20.ipynb)
- [Quicksort](./Quick%20Sort%20.ipynb)

</details>

<details>
<summary>Stacks (11)</summary>

- [Stack using a list](./Stack%20Using%20List%20.ipynb)
- [Stack using a linked list](./Stack%20using%20Linked%20list%20.ipynb)
- [Stack using two queues](./stack%20using%20two%20queues.ipynb)
- [Check balanced parentheses](./Check%20Paranthesis%20.ipynb)
- [Find the next greater element](./Next%20Greater%20Element%20.ipynb)
- [Remove duplicates from a stack](./Remove%20Duplicates%20from%20a%20Stack.ipynb)
- [Check whether a stack is a palindrome](./check%20if%20a%20stack%20is%20a%20palindrome.ipynb)
- [Get the middle element of a stack](./implement%20a%20stack%20that%20supports%20getting%20the%20middle%20element.ipynb)
- [Reverse a stack using another stack](./reversing%20a%20stack%20using%20stack.ipynb)
- [Sort a stack](./stack%20sort%20algorithm%20.ipynb)
- [Undo and redo using two stacks](./Undo_Redo%20System%20Using%20Two%20Stacks.ipynb)

</details>

<details>
<summary>Queues (8)</summary>

- [Implement a queue using two stacks](./implement%20a%20stack%20for%20que%20operation%20%20use%202%20stacks.ipynb)
- [Reverse a queue using recursion](./2.%20Reverse%20a%20Queue%20Using%20Recursion.ipynb)
- [Reverse a queue using a stack](./reverse%20a%20queue%20using%20a%20stack.ipynb)
- [Reverse words in a sentence using a queue](./Implement%20a%20Queue%20to%20Reverse%20Words%20in%20a%20Sentence.ipynb)
- [Count occurrences of an element in a queue](./Implement%20a%20Queue%20with%20Count%20of%20Specific%20Element.ipynb)
- [Check whether a queue contains an element](./implement%20a%20Queue%20that%20Supports%20contains%28x%29%20Operation.ipynb)
- [Design a queue with a maximum operation](./Design%20a%20Queue%20that%20Supports%20max%28%29%20Operation.ipynb)
- [Merge two queues](./merge2queues.ipynb)

</details>

<details>
<summary>Recursion and mixed practice (5)</summary>

- [Recursive algorithms in Python](./Recursive%20Algorithms%20in%20Python.ipynb)
- [17 practice questions](./Dsa%2017%20Practise%20Questions%20.ipynb)
- [Mixed DSA exercises](./DSA.ipynb)
- [Remove elements below a threshold](./removes%20all%20element%20lee%20than%20x.ipynb) (exercise prompt)
- [Python classes and instance counting](./DSA%202.0%20.ipynb)

</details>

## Test yourself

Try answering each question before expanding it.

<details>
<summary>With binary search, which half do you keep when the middle value is too small?</summary>

Keep the right half of an ascending array. Every value at or to the left of the midpoint is too small. See [Binary search](./Binary%20Search%20.ipynb).

</details>

<details>
<summary>How can a stack help you check whether brackets are balanced?</summary>

Push each opening bracket. Each closing bracket must match the most recent unmatched opener. Reject a mismatch or a closing bracket with an empty stack. At the end, the stack must be empty. See [Check balanced parentheses](./Check%20Paranthesis%20.ipynb).

</details>

<details>
<summary>How do two stacks preserve the order of a queue?</summary>

Push new items onto an input stack. When the output stack is empty, move all items from input to output. The move reverses their order so the oldest item is on top. See [Queue using two stacks](./implement%20a%20stack%20for%20que%20operation%20%20use%202%20stacks.ipynb).

</details>

## Run a notebook

Open an example in Google Colab to run cells and experiment with the inputs.

- [Searching techniques in Python](https://colab.research.google.com/github/5athv1k/Solutions/blob/main/Searching%20Techniques%20in%20Python.ipynb)
- [Recursive algorithms in Python](https://colab.research.google.com/github/5athv1k/Solutions/blob/main/Recursive%20Algorithms%20in%20Python.ipynb)
- [Reverse a queue using recursion](https://colab.research.google.com/github/5athv1k/Solutions/blob/main/2.%20Reverse%20a%20Queue%20Using%20Recursion.ipynb)

To run locally, clone the repository and start JupyterLab from its root folder.

```bash
git clone https://github.com/5athv1k/Solutions.git
cd Solutions
python -m pip install jupyterlab numpy
python -m jupyterlab
```

Open a notebook in JupyterLab and run its cells in order. Some notebooks use NumPy.
