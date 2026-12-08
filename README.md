# IMPLEMENTATION-OF-HUFFMAN-CODING

##  Developed By

- **Name:** JANANI
- **Register No:** 212225040142

## Aim

To implement Huffman Coding to compress the data using Python.

---

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code

---

##  Algorithm

Step 1:
Import the required libraries such as heapq and collections.

Step 2:
Read the input data and calculate the frequency of each character.

Step 3:
Create a priority queue (Min Heap) based on the frequency of each character.

Step 4:
Build the Huffman Tree by repeatedly combining the two nodes with the lowest frequencies.

Step 5:
Generate unique binary codes for each character by traversing the Huffman Tree and encode the input data using these codes.
   
---

## PROGRAM

```
# Step 1: Get the input string
input_string = "UDHAYA"  # Example input string

# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```

---

##  Output

<img width="280" height="315" alt="image" src="https://github.com/user-attachments/assets/0651ddab-c0a6-45cd-b982-0cfb40e9bbf4" />


---

##  Result

Thus, Huffman Coding is successfully implemented using Python to compress data using variable-length binary codes.
